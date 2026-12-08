---
title: "OpenFeign에서 HTTP Interface로 — 기본값이 숨기고 있던 동작들"
date: 2026-12-08 21:00:00 +0900
categories: [Spring, WebFlux]
tags: [spring, webflux, openfeign, http-interface, httpexchange, webclient, reactor-netty, kotlin-coroutines, connection-pool, keep-alive, retry]
toc: true
---

<style>
.hx-fig{margin:1.6rem 0;padding:18px 20px;border:1px solid var(--hx-line);border-radius:10px;background:var(--hx-paper);display:flex;flex-direction:column;gap:10px}
.hx-figs{overflow-x:auto}
.hx-svg{display:block;width:100%;height:auto;color:var(--hx-fg)}
.hx-cap{font-size:.86rem;color:var(--hx-muted);line-height:1.65}
.hx-fig{--hx-fg:#141413;--hx-muted:#5e5d59;--hx-line:#d1cfc5;--hx-paper:#fbfaf7;--hx-block:#b5452e;--hx-block-soft:#f6e3dc;--hx-free:#2f7a55;--hx-free-soft:#e1f0e7;--hx-loop:#3d64b0;--hx-loop-soft:#e3e9f6}
@media (prefers-color-scheme: dark){html:not([data-mode="light"]):not([data-bs-theme="light"]) .hx-fig{--hx-fg:#e8e6df;--hx-muted:#a8a59b;--hx-line:#3a3936;--hx-paper:#1e1e1c;--hx-block:#f09a82;--hx-block-soft:#3a231c;--hx-free:#7fd1a4;--hx-free-soft:#18301f;--hx-loop:#93b1f0;--hx-loop-soft:#1f2a40}}
html[data-mode="dark"] .hx-fig,html[data-bs-theme="dark"] .hx-fig{--hx-fg:#e8e6df;--hx-muted:#a8a59b;--hx-line:#3a3936;--hx-paper:#1e1e1c;--hx-block:#f09a82;--hx-block-soft:#3a231c;--hx-free:#7fd1a4;--hx-free-soft:#18301f;--hx-loop:#93b1f0;--hx-loop-soft:#1f2a40}
.hx-b{fill:var(--hx-paper);stroke:var(--hx-line);stroke-width:1.5}
.hx-b.hx-old{fill:var(--hx-block-soft);stroke:var(--hx-block)}
.hx-b.hx-new{fill:var(--hx-free-soft);stroke:var(--hx-free)}
.hx-b.hx-loop{fill:var(--hx-loop-soft);stroke:var(--hx-loop)}
.hx-b.hx-q{fill:none;stroke:var(--hx-block);stroke-dasharray:3 2}
.hx-t{fill:currentColor;font-size:13px}
.hx-tb{font-weight:600}.hx-th{font-weight:700}
.hx-ts{fill:var(--hx-muted);font-size:11.5px}
.hx-tm{font-size:12px}
.hx-mono{font-family:ui-monospace,SFMono-Regular,Menlo,Consolas,monospace}
.hx-okt{fill:var(--hx-free);font-weight:600}
.hx-ln{stroke:currentColor;stroke-width:1.4;fill:none}
.hx-dash{stroke-dasharray:4 4}
.hx-grid{stroke:var(--hx-line);stroke-width:1}
.hx-xmark line{stroke:var(--hx-block);stroke-width:2.4;stroke-linecap:round}
</style>

Spring WebFlux + Kotlin 코루틴 서버에서 내부 API 호출에만 Spring Cloud OpenFeign(블로킹 클라이언트)을 쓰고 있었습니다. 이 글은 이 호출을 Spring HTTP Interface(`@HttpExchange` + `suspend`)로 전환하면서 확인한 기존 동작과, 그 동작을 새 클라이언트에 맞춘 방법을 정리합니다.

## TL;DR

- WebFlux에서 블로킹 Feign을 쓰려면 호출을 전용 스레드풀로 위임해야 합니다. 이 구조는 응답 대기 시간만큼 스레드를 점유하고, 초과 호출을 **크기·대기 시간 제한이 없는 큐**에 쌓습니다.
- `@HttpExchange` + `suspend`로 전환하면 호출부 코드는 그대로 두고 대기 중 스레드 점유를 없앨 수 있습니다.
- OpenFeign 4.x(Spring Boot 3)는 `feign.client.config.*`를 바인딩하지 않습니다. 이 키만 있다면 실제 타임아웃은 `Request.Options()` 기본값인 **connect 10s / read 60s**입니다.
- Feign 기본 클라이언트인 JDK `HttpURLConnection`은 유휴 연결을 5초 후 정리하고, 응답 수신 전 I/O 오류가 나면 **POST가 아닌 요청을 1회 재전송**합니다. Reactor Netty 기본값은 둘 다 달라 명시적으로 맞췄습니다.
- Reactor Netty 연결 풀 상한은 진입점마다 다릅니다. `HttpClient.create()`는 500, `ConnectionProvider.builder()`는 `max(코어 수, 8) × 2`입니다.

## 1. 동기·비동기와 블로킹·논블로킹

동기·비동기는 **결과를 받는 방식**, 블로킹·논블로킹은 **대기 중 스레드 점유 여부**의 구분입니다.

| | 블로킹 (대기 중 스레드 점유) | 논블로킹 (대기 중 스레드 반환) |
|---|---|---|
| **동기** (반환값으로 수신) | Feign 호출. `HttpURLConnection`이 응답을 읽을 때까지 호출 스레드가 멈춥니다 | **전환 후** `suspend` 호출. 코드는 순차적이고, 대기 중에는 코루틴만 중단됩니다 |
| **비동기** (완료 신호로 수신) | **전환 전** `withContext(전용 풀)`. 이벤트 루프는 풀리지만 풀 스레드가 블로킹됩니다 | WebClient 내부. 요청을 write한 뒤 반환하고, 응답이 도착하면 이벤트 루프가 처리합니다 |

## 2. 기존 구조의 문제 — 스레드풀에 위임한 블로킹 호출

### 2.1 블로킹 호출을 스레드풀로 넘기던 구조

WebFlux(Reactor Netty)는 소수의 이벤트 루프 스레드로 모든 요청을 처리합니다. 기본 개수는 `max(코어 수, 4)`입니다. 이벤트 루프에서 블로킹 호출을 하면 같은 루프에 할당된 다른 요청도 함께 멈추기 때문에, 기존 코드는 Feign 호출을 전용 스레드풀로 위임했습니다.

```kotlin
// 전환 전: 호출부마다 전용 디스패처로 위임
return withContext(blockingIoDispatcher) {
    itemClient.findItem(itemId)
}
```

Spring 레퍼런스는 이 방식을 블로킹 라이브러리를 위한 escape hatch로 소개하면서, 블로킹 API는 이 동시성 모델에 맞지 않는다고 설명합니다.

### 2.2 스레드풀 위임의 비용

- 동시에 대기 중인 호출 수만큼 풀 스레드가 점유됩니다.
- 풀이 가득 차면 작업은 큐에서 대기합니다. `ThreadPoolTaskExecutor`의 `queueCapacity` 기본값은 `Integer.MAX_VALUE`라 거절도 대기 타임아웃도 없고, 큐 대기 시간은 HTTP 타임아웃에 포함되지 않습니다.

### 2.3 기능 추가가 끝난 OpenFeign

Spring Cloud OpenFeign은 feature-complete 상태이며, 프로젝트 README에서 Spring Framework의 HTTP Service Client로 이전하도록 안내합니다.

## 3. 왜 `@HttpExchange`인가

| 후보 | 판단 |
|---|---|
| Reactive Feign (서드파티) | Feign 모델은 유지되지만 서드파티 의존성이 추가되고, Spring 권장 방향과 다릅니다 |
| WebClient 직접 호출 | 호출부마다 요청 조립 코드가 생기고, 인터페이스 선언 방식을 잃습니다 |
| HTTP Interface | Spring Framework 기본 기능입니다. Feign과 같은 인터페이스 선언 방식이라 변경 범위가 작고, `suspend` 함수를 지원합니다 |

```kotlin
// 전환 후 인터페이스
interface ItemClient {
    @GetExchange("/items/{itemId}")
    suspend fun findItem(@PathVariable itemId: Long): Item?
}

// 전환 후 호출부: 디스패처 위임 제거
return itemClient.findItem(itemId)
```

<figure class="hx-fig"><div class="hx-figs"><svg viewBox="0 0 880 300" role="img" aria-label="전환 전에는 이벤트 루프가 Feign 전용 스레드풀로 호출을 넘기고 그 스레드가 블로킹 소켓으로 응답을 기다린다. 전환 후에는 WebClient 와 연결 풀이 이벤트 루프 위에서 논블로킹으로 호출한다." class="hx-svg" style="min-width:660px"><defs><marker id="a1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="currentColor"/></marker></defs><text x="10" y="18" class="hx-t hx-th">전환 전</text><rect x="10" y="40" width="140" height="64" rx="8" class="hx-b hx-"/><text x="80.0" y="68.0" text-anchor="middle" class="hx-t hx-tb">요청</text><text x="80.0" y="86.0" text-anchor="middle" class="hx-t hx-ts">WebFlux 핸들러</text><rect x="190" y="40" width="140" height="64" rx="8" class="hx-b hx-loop"/><text x="260.0" y="68.0" text-anchor="middle" class="hx-t hx-tb">이벤트 루프</text><text x="260.0" y="86.0" text-anchor="middle" class="hx-t hx-ts">소수의 고정 스레드</text><rect x="370" y="40" width="140" height="64" rx="8" class="hx-b hx-old"/><text x="440.0" y="68.0" text-anchor="middle" class="hx-t hx-tb">Feign 전용 스레드풀</text><text x="440.0" y="86.0" text-anchor="middle" class="hx-t hx-ts">고정 크기 + 무제한 큐</text><rect x="550" y="40" width="140" height="64" rx="8" class="hx-b hx-old"/><text x="620.0" y="68.0" text-anchor="middle" class="hx-t hx-tb">HttpURLConnection</text><text x="620.0" y="86.0" text-anchor="middle" class="hx-t hx-ts">블로킹 소켓 읽기</text><rect x="730" y="40" width="140" height="64" rx="8" class="hx-b hx-"/><text x="800.0" y="68.0" text-anchor="middle" class="hx-t hx-tb">내부 API</text><text x="800.0" y="86.0" text-anchor="middle" class="hx-t hx-ts">다른 서비스</text><line x1="150" y1="72" x2="188" y2="72" class="hx-ln" marker-end="url(#a1)"/><line x1="330" y1="72" x2="368" y2="72" class="hx-ln" marker-end="url(#a1)"/><text x="350" y="32" text-anchor="middle" class="hx-t hx-ts hx-mono">withContext</text><line x1="510" y1="72" x2="548" y2="72" class="hx-ln" marker-end="url(#a1)"/><text x="530" y="32" text-anchor="middle" class="hx-t hx-ts hx-mono">Feign 호출</text><line x1="690" y1="72" x2="728" y2="72" class="hx-ln" marker-end="url(#a1)"/><text x="710" y="32" text-anchor="middle" class="hx-t hx-ts hx-mono">HTTP</text><path d="M440,104 V122 H260 V108" class="hx-ln hx-dash" marker-end="url(#a1)"/><text x="450" y="128" class="hx-t hx-ts">응답이 오면 이벤트 루프로 돌아와 코루틴 재개</text><text x="10" y="166" class="hx-t hx-th">전환 후</text><rect x="10" y="188" width="140" height="64" rx="8" class="hx-b hx-"/><text x="80.0" y="216.0" text-anchor="middle" class="hx-t hx-tb">요청</text><text x="80.0" y="234.0" text-anchor="middle" class="hx-t hx-ts">WebFlux 핸들러</text><rect x="190" y="188" width="140" height="64" rx="8" class="hx-b hx-loop"/><text x="260.0" y="216.0" text-anchor="middle" class="hx-t hx-tb">이벤트 루프</text><text x="260.0" y="234.0" text-anchor="middle" class="hx-t hx-ts">소수의 고정 스레드</text><rect x="370" y="188" width="140" height="64" rx="8" class="hx-b hx-new"/><text x="440.0" y="216.0" text-anchor="middle" class="hx-t hx-tb">WebClient</text><text x="440.0" y="234.0" text-anchor="middle" class="hx-t hx-ts">@HttpExchange 프록시</text><rect x="550" y="188" width="140" height="64" rx="8" class="hx-b hx-new"/><text x="620.0" y="216.0" text-anchor="middle" class="hx-t hx-tb">Reactor Netty 연결 풀</text><text x="620.0" y="234.0" text-anchor="middle" class="hx-t hx-ts">논블로킹 소켓</text><rect x="730" y="188" width="140" height="64" rx="8" class="hx-b hx-"/><text x="800.0" y="216.0" text-anchor="middle" class="hx-t hx-tb">내부 API</text><text x="800.0" y="234.0" text-anchor="middle" class="hx-t hx-ts">다른 서비스</text><line x1="150" y1="220" x2="188" y2="220" class="hx-ln" marker-end="url(#a1)"/><line x1="330" y1="220" x2="368" y2="220" class="hx-ln" marker-end="url(#a1)"/><text x="350" y="180" text-anchor="middle" class="hx-t hx-ts hx-mono">suspend 호출</text><line x1="510" y1="220" x2="548" y2="220" class="hx-ln" marker-end="url(#a1)"/><text x="530" y="180" text-anchor="middle" class="hx-t hx-ts hx-mono">논블로킹 쓰기</text><line x1="690" y1="220" x2="728" y2="220" class="hx-ln" marker-end="url(#a1)"/><text x="710" y="180" text-anchor="middle" class="hx-t hx-ts hx-mono">HTTP</text><path d="M620,252 V272 H260 V256" class="hx-ln hx-dash" marker-end="url(#a1)"/><text x="630" y="290" text-anchor="end" class="hx-t hx-ts">응답 바이트가 오면 이벤트 루프가 읽고 코루틴 재개 (중간 스레드 없음)</text></svg></div><figcaption class="hx-cap">그림 1. 전환 전후 호출 경로. 블로킹 전용 스레드풀과 HttpURLConnection이 빠지고, WebClient와 Reactor Netty 연결 풀이 이벤트 루프 위에서 호출을 처리합니다.</figcaption></figure>

<figure class="hx-fig"><div class="hx-figs"><svg viewBox="0 0 880 275" role="img" aria-label="하위 API 가 응답하는 동안 전환 전에는 Feign 전용 스레드 하나가 처음부터 끝까지 블로킹되고, 전환 후에는 요청을 쓸 때와 응답을 읽을 때만 이벤트 루프를 잠깐 쓴다." class="hx-svg" style="min-width:660px"><text x="10" y="18" class="hx-t hx-th">전환 전</text><text x="10" y="47" class="hx-t">이벤트 루프</text><line x1="200" y1="42" x2="860" y2="42" class="hx-grid"/><rect x="200" y="30" width="34" height="24" rx="4" class="hx-b hx-loop"/><rect x="826" y="30" width="34" height="24" rx="4" class="hx-b hx-loop"/><text x="530.0" y="46" text-anchor="middle" class="hx-t hx-ts">비어 있음 · 다른 요청 처리</text><text x="10" y="81" class="hx-t">Feign 전용 스레드</text><line x1="200" y1="76" x2="860" y2="76" class="hx-grid"/><rect x="234" y="64" width="592" height="24" rx="4" class="hx-b hx-old"/><text x="530.0" y="80" text-anchor="middle" class="hx-t hx-tm">응답을 기다리며 블로킹, 이 스레드는 다른 일을 못 한다</text><text x="10" y="130" class="hx-t hx-th">전환 후</text><text x="10" y="159" class="hx-t">이벤트 루프</text><line x1="200" y1="154" x2="860" y2="154" class="hx-grid"/><rect x="200" y="142" width="34" height="24" rx="4" class="hx-b hx-loop"/><rect x="826" y="142" width="34" height="24" rx="4" class="hx-b hx-loop"/><text x="530.0" y="158" text-anchor="middle" class="hx-t hx-ts">비어 있음 · 다른 요청 처리</text><text x="10" y="193" class="hx-t">추가 스레드</text><line x1="200" y1="188" x2="860" y2="188" class="hx-grid"/><text x="530.0" y="193" text-anchor="middle" class="hx-t hx-tm hx-okt">없음. 기다리는 동안 이 호출에 묶인 스레드가 0개</text><line x1="200" y1="236" x2="860" y2="236" class="hx-ln"/><line x1="200" y1="230" x2="200" y2="242" class="hx-ln"/><line x1="860" y1="230" x2="860" y2="242" class="hx-ln"/><text x="200" y="262" class="hx-t hx-ts">요청 전송</text><text x="860" y="262" text-anchor="end" class="hx-t hx-ts">응답 도착</text><text x="530.0" y="262" text-anchor="middle" class="hx-t hx-ts">하위 API 처리 시간</text></svg></div><figcaption class="hx-cap">그림 2. 호출 1건의 스레드 점유. 전환 전에는 응답 대기 시간 동안 풀 스레드 1개가 블로킹되고, 전환 후에는 요청 write와 응답 read 시점(짧은 파란 막대)에만 이벤트 루프를 사용합니다.</figcaption></figure>

단건 응답 시간은 하위 서비스가 결정하므로 변하지 않습니다. 달라지는 것은 대기 중인 호출이 많을 때의 스레드 사용량입니다.

<figure class="hx-fig"><div class="hx-figs"><svg viewBox="0 0 880 180" role="img" aria-label="전환 전에는 기다리는 호출마다 스레드가 묶이고 넘친 호출은 무제한 큐에서 기다린다. 전환 후에는 기다리는 호출이 연결로만 남고 이벤트 루프 몇 개가 처리한다." class="hx-svg" style="min-width:660px"><text x="10" y="20" class="hx-t hx-th">전환 전, 하위 API 가 느려지면</text><rect x="20" y="44" width="14" height="14" rx="3" class="hx-b hx-old"/><rect x="39" y="44" width="14" height="14" rx="3" class="hx-b hx-old"/><rect x="58" y="44" width="14" height="14" rx="3" class="hx-b hx-old"/><rect x="77" y="44" width="14" height="14" rx="3" class="hx-b hx-old"/><rect x="96" y="44" width="14" height="14" rx="3" class="hx-b hx-old"/><rect x="115" y="44" width="14" height="14" rx="3" class="hx-b hx-old"/><rect x="134" y="44" width="14" height="14" rx="3" class="hx-b hx-old"/><rect x="153" y="44" width="14" height="14" rx="3" class="hx-b hx-old"/><rect x="172" y="44" width="14" height="14" rx="3" class="hx-b hx-old"/><rect x="191" y="44" width="14" height="14" rx="3" class="hx-b hx-old"/><rect x="20" y="63" width="14" height="14" rx="3" class="hx-b hx-old"/><rect x="39" y="63" width="14" height="14" rx="3" class="hx-b hx-old"/><rect x="58" y="63" width="14" height="14" rx="3" class="hx-b hx-old"/><rect x="77" y="63" width="14" height="14" rx="3" class="hx-b hx-old"/><rect x="96" y="63" width="14" height="14" rx="3" class="hx-b hx-old"/><rect x="115" y="63" width="14" height="14" rx="3" class="hx-b hx-old"/><rect x="134" y="63" width="14" height="14" rx="3" class="hx-b hx-old"/><rect x="153" y="63" width="14" height="14" rx="3" class="hx-b hx-old"/><rect x="172" y="63" width="14" height="14" rx="3" class="hx-b hx-old"/><rect x="191" y="63" width="14" height="14" rx="3" class="hx-b hx-old"/><rect x="20" y="82" width="14" height="14" rx="3" class="hx-b hx-old"/><rect x="39" y="82" width="14" height="14" rx="3" class="hx-b hx-old"/><rect x="58" y="82" width="14" height="14" rx="3" class="hx-b hx-old"/><rect x="77" y="82" width="14" height="14" rx="3" class="hx-b hx-old"/><rect x="96" y="82" width="14" height="14" rx="3" class="hx-b hx-old"/><rect x="115" y="82" width="14" height="14" rx="3" class="hx-b hx-old"/><rect x="134" y="82" width="14" height="14" rx="3" class="hx-b hx-old"/><rect x="153" y="82" width="14" height="14" rx="3" class="hx-b hx-old"/><rect x="172" y="82" width="14" height="14" rx="3" class="hx-b hx-old"/><rect x="191" y="82" width="14" height="14" rx="3" class="hx-b hx-old"/><rect x="20" y="101" width="14" height="14" rx="3" class="hx-b hx-q"/><rect x="39" y="101" width="14" height="14" rx="3" class="hx-b hx-q"/><rect x="58" y="101" width="14" height="14" rx="3" class="hx-b hx-q"/><rect x="77" y="101" width="14" height="14" rx="3" class="hx-b hx-q"/><rect x="96" y="101" width="14" height="14" rx="3" class="hx-b hx-q"/><rect x="115" y="101" width="14" height="14" rx="3" class="hx-b hx-q"/><rect x="134" y="101" width="14" height="14" rx="3" class="hx-b hx-q"/><rect x="153" y="101" width="14" height="14" rx="3" class="hx-b hx-q"/><rect x="172" y="101" width="14" height="14" rx="3" class="hx-b hx-q"/><rect x="191" y="101" width="14" height="14" rx="3" class="hx-b hx-q"/><rect x="20" y="120" width="14" height="14" rx="3" class="hx-b hx-q"/><rect x="39" y="120" width="14" height="14" rx="3" class="hx-b hx-q"/><rect x="58" y="120" width="14" height="14" rx="3" class="hx-b hx-q"/><rect x="77" y="120" width="14" height="14" rx="3" class="hx-b hx-q"/><rect x="96" y="120" width="14" height="14" rx="3" class="hx-b hx-q"/><rect x="115" y="120" width="14" height="14" rx="3" class="hx-b hx-q"/><rect x="134" y="120" width="14" height="14" rx="3" class="hx-b hx-q"/><rect x="153" y="120" width="14" height="14" rx="3" class="hx-b hx-q"/><rect x="172" y="120" width="14" height="14" rx="3" class="hx-b hx-q"/><rect x="191" y="120" width="14" height="14" rx="3" class="hx-b hx-q"/><rect x="236" y="48" width="14" height="14" rx="3" class="hx-b hx-old"/><text x="258" y="60" class="hx-t hx-tm">기다리는 호출마다 스레드 1개</text><text x="258" y="78" class="hx-t hx-ts">스레드풀이 가득 찰 때까지 점유</text><rect x="236" y="120" width="14" height="14" rx="3" class="hx-b hx-q"/><text x="258" y="132" class="hx-t hx-tm">넘친 호출은 큐에서 대기</text><text x="258" y="150" class="hx-t hx-ts">큐 크기 무제한, 대기 타임아웃 없음</text><line x1="440" y1="10" x2="440" y2="170" class="hx-grid"/><text x="460" y="20" class="hx-t hx-th">전환 후, 하위 API 가 느려지면</text><rect x="470" y="44" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="489" y="44" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="508" y="44" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="527" y="44" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="546" y="44" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="565" y="44" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="584" y="44" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="603" y="44" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="622" y="44" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="641" y="44" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="470" y="63" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="489" y="63" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="508" y="63" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="527" y="63" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="546" y="63" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="565" y="63" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="584" y="63" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="603" y="63" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="622" y="63" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="641" y="63" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="470" y="82" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="489" y="82" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="508" y="82" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="527" y="82" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="546" y="82" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="565" y="82" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="584" y="82" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="603" y="82" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="622" y="82" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="641" y="82" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="470" y="101" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="489" y="101" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="508" y="101" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="527" y="101" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="546" y="101" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="565" y="101" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="584" y="101" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="603" y="101" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="622" y="101" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="641" y="101" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="470" y="120" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="489" y="120" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="508" y="120" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="527" y="120" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="546" y="120" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="565" y="120" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="584" y="120" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="603" y="120" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="622" y="120" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="641" y="120" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="686" y="48" width="14" height="14" rx="3" class="hx-b hx-new"/><text x="708" y="60" class="hx-t hx-tm">기다리는 호출은 연결로만 존재</text><text x="708" y="78" class="hx-t hx-ts">연결 수·대기 수·대기 시간에 상한</text><rect x="686" y="120" width="14" height="14" rx="3" class="hx-b hx-loop"/><rect x="705" y="120" width="14" height="14" rx="3" class="hx-b hx-loop"/><rect x="724" y="120" width="14" height="14" rx="3" class="hx-b hx-loop"/><rect x="743" y="120" width="14" height="14" rx="3" class="hx-b hx-loop"/><text x="766" y="132" class="hx-t hx-tm">이벤트 루프만</text><text x="708" y="150" class="hx-t hx-ts">응답이 온 연결만 처리</text></svg></div><figcaption class="hx-cap">그림 3. 하위 API 지연 시. 전환 전에는 대기 호출 수만큼 스레드가 점유되고 초과분은 무제한 큐에 쌓입니다. 전환 후에는 대기 호출이 연결로만 유지되고 스레드 수는 고정입니다. 칸 수는 개념도이며 실측값이 아닙니다.</figcaption></figure>

## 4. 기존 동작 맞추기 — 설정과 기본값 확인

전환 범위는 호출 방식으로 한정하고, 타임아웃·연결 재사용·재시도·에러 처리처럼 외부에서 관찰되는 동작은 기존과 같게 유지했습니다. 이를 위해 기존 동작을 설정 파일이 아니라 코드와 라이브러리 소스로 확인했습니다.

### 4.1 설정 파일의 타임아웃이 적용되지 않던 이유

```yaml
feign:
  client:
    config:
      default:
        connectTimeout: 3000
        readTimeout: 3000
```

OpenFeign 4.x(Spring Boot 3)는 `FeignClientProperties`(`@ConfigurationProperties("spring.cloud.openfeign.client")`)로만 설정을 바인딩합니다. 위의 `feign.*` 키는 읽히지 않으므로, 이 키만 있다면 feign-core `Request.Options()` 기본값인 connect 10s / read 60s가 적용됩니다.

<figure class="hx-fig"><div class="hx-figs"><svg viewBox="0 0 880 160" role="img" aria-label="설정 파일의 feign.client.config 키는 OpenFeign 4.x 의 FeignClientProperties 가 읽는 spring.cloud.openfeign.client 접두사와 달라 무시되고, Request.Options 기본값인 연결 10초 읽기 60초가 적용된다." class="hx-svg" style="min-width:660px"><defs><marker id="a3" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="currentColor"/></marker></defs><rect x="10" y="30" width="250" height="92" rx="8" class="hx-b hx-old"/><text x="26" y="56" class="hx-t hx-ts">설정 파일</text><text x="26" y="80" class="hx-t hx-mono hx-tm">feign.client.config</text><text x="26" y="100" class="hx-t hx-mono hx-tm">  .default.connectTimeout</text><rect x="315" y="30" width="250" height="92" rx="8" class="hx-b"/><text x="331" y="56" class="hx-t hx-ts">OpenFeign 4.x 가 읽는 키</text><text x="331" y="80" class="hx-t hx-mono hx-tm">FeignClientProperties</text><text x="331" y="100" class="hx-t hx-mono hx-tm">spring.cloud.openfeign.client</text><rect x="620" y="30" width="250" height="92" rx="8" class="hx-b hx-new"/><text x="636" y="56" class="hx-t hx-ts">실제로 적용된 값</text><text x="636" y="80" class="hx-t hx-tb">Request.Options() 기본값</text><text x="636" y="100" class="hx-t hx-tm">연결 10초, 읽기 60초</text><line x1="262" y1="76" x2="311" y2="76" class="hx-ln hx-dash"/><g class="hx-xmark"><line x1="279" y1="68" x2="295" y2="84"/><line x1="295" y1="68" x2="279" y2="84"/></g><text x="287" y="142" text-anchor="middle" class="hx-t hx-ts">접두사가 달라 읽히지 않음</text><line x1="567" y1="76" x2="616" y2="76" class="hx-ln" marker-end="url(#a3)"/><text x="592" y="142" text-anchor="middle" class="hx-t hx-ts">설정이 없으니 기본값</text></svg></div><figcaption class="hx-cap">그림 4. OpenFeign 4.x의 설정 바인딩. feign.* 접두사는 읽히지 않아 Request.Options() 기본값이 적용됩니다.</figcaption></figure>

이 3초를 새 클라이언트에 옮기면 3~60초 사이에 응답하던 요청이 전환 후 타임아웃으로 실패합니다.

### 4.2 기존 동작과 맞춘 항목

Feign용 HTTP 클라이언트 모듈(feign-okhttp, feign-hc5 등)이 없으면 Feign은 JDK `HttpURLConnection`(`Client.Default`)을 사용합니다. 기준은 Feign 기본값과 JDK 기본 동작입니다.

| 항목 | 기존 (Feign + HttpURLConnection) | 전환 후 |
|---|---|---|
| 타임아웃 | connect 10s, read 60s (`Request.Options()`) | connect 10s, `responseTimeout` 60s |
| 유휴 연결 | 5초 후 정리, 최근 반납 연결부터 재사용 (`KeepAliveCache`) | `maxIdleTime(5s)`, `evictInBackground(5s)`, `lifo()` |
| 재시도 | 응답 수신 전 I/O 오류 시 POST 외 1회 재전송 | 같은 조건의 재시도 필터 |
| API 버전 헤더 | 메서드별 `headers = ["X-Api-Version=1"]` | `defaultHeader` |

**타임아웃.** Reactor Netty `responseTimeout`은 요청 전송 후 읽기 이벤트 사이의 최대 간격으로, `HttpURLConnection`의 read timeout과 의미가 같습니다. `doOnConnected`로 `ReadTimeoutHandler`를 붙이는 방식은 풀에 반납된 연결에도 핸들러가 남기 때문에 사용하지 않았습니다.

**유휴 연결.** JDK `KeepAliveCache`는 서버가 `Keep-Alive: timeout`을 보내지 않으면 유휴 연결을 목적지당 최대 5개 보관하고, 5초 후 정리하며, 가장 최근에 반납된 연결을 먼저 재사용합니다(LIFO). Reactor Netty 기본값은 시간 기반 정리가 없고 FIFO라서 명시적으로 설정했습니다.

```kotlin
private val connectionProvider = ConnectionProvider.builder("internal-api")
    .maxConnections(500)
    .maxIdleTime(Duration.ofSeconds(5))
    .evictInBackground(Duration.ofSeconds(5))
    .lifo()
    .build()
```

**재시도.** JDK `HttpURLConnection`은 응답 헤더를 읽는 중 I/O 오류가 나면(타임아웃 제외) POST가 아닌 요청을 새 연결로 1회 재전송합니다. 서버가 요청을 받은 직후 연결을 닫아도(롤링 배포 중 종료 등) 기존 호출이 성공한 이유입니다. Reactor Netty는 요청 헤더를 보내기 전에 연결이 끊긴 경우만 재시도하므로, 내장 재시도를 끄고(`disableRetry(true)`) 같은 조건의 `ExchangeFilterFunction`을 추가했습니다.

<figure class="hx-fig"><div class="hx-figs"><svg viewBox="0 0 880 196" role="img" aria-label="요청 중 오류가 응답 헤더 전이고, 연결 실패나 타임아웃이 아니고, POST 가 아니고, 아직 재시도하지 않았을 때만 새 연결로 한 번 다시 요청한다. 그 밖에는 처음 예외를 그대로 던진다." class="hx-svg" style="min-width:660px"><defs><marker id="a4" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="currentColor"/></marker></defs><rect x="10" y="30" width="120" height="64" rx="8" class="hx-b hx-loop"/><text x="70.0" y="67.0" text-anchor="middle" class="hx-t hx-tb">요청 중 오류</text><rect x="158" y="30" width="120" height="64" rx="8" class="hx-b hx-"/><text x="218.0" y="58.0" text-anchor="middle" class="hx-t hx-tb">응답 헤더</text><text x="218.0" y="76.0" text-anchor="middle" class="hx-t hx-ts">받기 전인가</text><rect x="306" y="30" width="120" height="64" rx="8" class="hx-b hx-"/><text x="366.0" y="58.0" text-anchor="middle" class="hx-t hx-tb">연결·DNS 실패나</text><text x="366.0" y="76.0" text-anchor="middle" class="hx-t hx-ts">타임아웃이 아닌가</text><rect x="454" y="30" width="120" height="64" rx="8" class="hx-b hx-"/><text x="514.0" y="58.0" text-anchor="middle" class="hx-t hx-tb">POST 가</text><text x="514.0" y="76.0" text-anchor="middle" class="hx-t hx-ts">아닌가</text><rect x="602" y="30" width="120" height="64" rx="8" class="hx-b hx-"/><text x="662.0" y="58.0" text-anchor="middle" class="hx-t hx-tb">아직 재시도</text><text x="662.0" y="76.0" text-anchor="middle" class="hx-t hx-ts">하지 않았나</text><rect x="750" y="30" width="120" height="64" rx="8" class="hx-b hx-new"/><text x="810.0" y="58.0" text-anchor="middle" class="hx-t hx-tb">새 연결로</text><text x="810.0" y="76.0" text-anchor="middle" class="hx-t hx-ts">1회 재요청</text><line x1="130" y1="62" x2="156" y2="62" class="hx-ln" marker-end="url(#a4)"/><line x1="278" y1="62" x2="304" y2="62" class="hx-ln" marker-end="url(#a4)"/><text x="291" y="54" text-anchor="middle" class="hx-t hx-ts">예</text><line x1="426" y1="62" x2="452" y2="62" class="hx-ln" marker-end="url(#a4)"/><text x="439" y="54" text-anchor="middle" class="hx-t hx-ts">예</text><line x1="574" y1="62" x2="600" y2="62" class="hx-ln" marker-end="url(#a4)"/><text x="587" y="54" text-anchor="middle" class="hx-t hx-ts">예</text><line x1="722" y1="62" x2="748" y2="62" class="hx-ln" marker-end="url(#a4)"/><text x="735" y="54" text-anchor="middle" class="hx-t hx-ts">예</text><line x1="218" y1="96" x2="218" y2="140" class="hx-ln" marker-end="url(#a4)"/><text x="224" y="122" class="hx-t hx-ts">아니오</text><line x1="366" y1="96" x2="366" y2="140" class="hx-ln" marker-end="url(#a4)"/><text x="372" y="122" class="hx-t hx-ts">아니오</text><line x1="514" y1="96" x2="514" y2="140" class="hx-ln" marker-end="url(#a4)"/><text x="520" y="122" class="hx-t hx-ts">아니오</text><line x1="662" y1="96" x2="662" y2="140" class="hx-ln" marker-end="url(#a4)"/><text x="668" y="122" class="hx-t hx-ts">아니오</text><rect x="158" y="144" width="564" height="40" rx="8" class="hx-b hx-old"/><text x="440.0" y="169" text-anchor="middle" class="hx-t hx-tb">재시도하지 않고 처음 예외를 그대로 던진다</text></svg></div><figcaption class="hx-cap">그림 5. 재시도 판단 흐름. 응답 헤더 수신 전 I/O 오류이고, 연결 단계 실패·타임아웃이 아니며, POST가 아니고, 첫 실패일 때만 1회 재전송합니다.</figcaption></figure>

```kotlin
private val retryOnceOnIoError = ExchangeFilterFunction { request, next ->
    Mono.defer { next.exchange(request) }
        .retryWhen(
            Retry.max(1)
                .filter { request.method() != HttpMethod.POST && isIoErrorAfterConnect(it) }
                .onRetryExhaustedThrow { _, signal -> signal.failure() },
        )
}
```

`onRetryExhaustedThrow`를 지정하지 않으면 재시도 소진 시 원래 예외 대신 `RetryExhaustedException`이 전파됩니다.

**API 버전 헤더.** `@HttpExchange`의 `headers` 속성은 Spring 6.2에서 추가됐습니다. 6.1에서는 `WebClient.Builder.defaultHeader`로 지정하고, 메서드별로 다른 값이 필요하면 `@RequestHeader` 파라미터로 덮어씁니다. 같은 이름의 요청 헤더가 기본 헤더를 대체하므로 값이 중복 전송되지 않습니다.

### 4.3 맞추지 않은 차이: 동시성

기존에는 전용 스레드풀 크기가 전체 동시 호출의 상한이었고, 초과분은 무제한 큐에서 대기했습니다. 전환 후에는 대상 호스트별로 연결 500, 대기 큐 1000, 연결 획득 대기 45초입니다(`HttpClient.create()` 기본값과 동일).

- 동시 호출 상한은 코루틴 `Semaphore`로 스레드 점유 없이 구현할 수 있습니다. 다만 기존과 같게 하려면 무제한·무기한 대기까지 재현해야 하고, 이는 제거 대상이던 동작입니다.
- 조회 가능한 기간의 운영 지표에서 호출량은 두 상한 어디에도 도달하지 않았습니다.
- 호출부에 동시 fan-out이 없고 대부분 캐시를 거치므로, 아웃바운드 동시 호출 수는 인바운드 동시 요청 수를 넘지 않습니다.

### 4.4 맞출 수 없는 차이

- JDK는 유휴 연결을 목적지당 5개까지만 보관합니다. Reactor Netty에는 해당 옵션이 없어 초과분은 최대 5초 늦게 정리됩니다.
- JDK는 재시도 시 항상 새 소켓을 엽니다. 전환 후에는 풀의 다른 유휴 연결이 재사용될 수 있습니다.

## 5. 검증 방법

- **요청 형태.** `HttpServiceProxyFactory` 프록시에 stub `ExchangeFunction`을 연결해 URL·쿼리·헤더·응답 디코딩을 검증했습니다. 컬렉션 파라미터는 Feign과 같이 키를 반복(`ids=1&ids=2`)하고, null 파라미터는 생략됩니다.
- **재시도.** stub 테스트와 함께, 첫 연결에서 요청을 읽고 소켓을 닫는 로컬 서버를 띄워 실제 Reactor Netty 경로에서 두 번째 연결로 성공하는지 확인했습니다.
- **라이브러리 기본값.** `HttpClient.create()`는 `HttpResources`를 거쳐 `ConnectionProvider.create(name, 500)`을 사용하고, `ConnectionProvider.builder()`의 기본값은 `max(코어 수, 8) × 2`입니다. 리뷰에서도 두 값을 혼동한 사례가 있어, 기본값은 진입점부터 소스로 확인했습니다.

## 6. 마치며

전환 코드 자체는 짧습니다. 작업의 대부분은 바인딩되지 않는 설정 키, 진입점별 기본값, JDK의 암묵적 재시도처럼 코드에 드러나지 않는 기존 동작을 소스로 확인하는 일이었습니다.

## References

- [Spring Framework Reference — WebFlux Concurrency Model](https://docs.spring.io/spring-framework/reference/6.1/web/webflux/new-framework.html#webflux-concurrency-model)
- [Spring Framework Reference — HTTP Interface](https://docs.spring.io/spring-framework/reference/6.1/integration/rest-clients.html#rest-http-interface)
- [Spring Cloud OpenFeign README](https://github.com/spring-cloud/spring-cloud-openfeign)
- [Reactor Netty Reference — HTTP Client](https://projectreactor.io/docs/netty/release/reference/http-client.html)
- JDK 17 소스 `sun.net.www.http.KeepAliveCache`, `sun.net.www.http.HttpClient`
