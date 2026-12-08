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

Spring WebFlux와 Kotlin 코루틴으로 만든 서버가 있습니다. 요청을 처리하다가 다른 내부 서비스의 API를 몇 개 부르는데, 이 호출만 Spring Cloud OpenFeign을 쓰고 있었습니다. 서버는 논블로킹인데 이 외부 호출만 블로킹이었던 셈입니다.

이 글은 그 호출을 Spring의 HTTP Interface(`@HttpExchange`)로 바꾼 이유와, 바꾸면서 기존 동작을 하나씩 확인해 맞춘 과정을 정리한 것입니다. 호출 방식 자체보다, 설정 파일과 라이브러리 기본값 뒤에 숨어 있던 동작을 찾아내는 데 시간이 더 들었습니다.

## TL;DR

- WebFlux에서 블로킹 Feign을 쓰려고 호출을 전용 스레드풀로 넘기면, 응답을 기다리는 동안 스레드가 하나씩 묶이고 넘친 호출은 **크기 제한도 타임아웃도 없는 큐**에 쌓입니다.
- `@HttpExchange` + `suspend`로 바꾸면 호출부 코드 모양은 그대로 두고, 기다리는 동안 스레드를 붙잡지 않게 됩니다.
- 설정 파일의 `feign.client.config` 타임아웃은 OpenFeign 4.x(Spring Boot 3)에서 **읽히지 않습니다.** 실제로는 `Request.Options()` 기본값인 연결 10초·읽기 60초가 적용되고 있었습니다.
- 기본 Feign 클라이언트인 JDK `HttpURLConnection`은 쉬는 연결을 5초 뒤 정리하고, 응답 전 I/O 오류가 나면 **GET을 한 번 재시도**합니다. Reactor Netty 기본값은 둘 다 다르기 때문에 명시적으로 맞췄습니다.
- 라이브러리 기본값은 진입점마다 다릅니다. Reactor Netty의 `HttpClient.create()`는 연결 상한이 500이고, `ConnectionProvider.builder()`는 코어 수 × 2(최소 16)입니다.

## 1. 동기·비동기와 블로킹·논블로킹

**동기·비동기**는 호출한 코드가 결과를 어떻게 받는지를, **블로킹·논블로킹**은 결과를 기다리는 동안 스레드가 묶이는지를 묻습니다.

| | 블로킹: 기다리는 동안 스레드를 잡는다 | 논블로킹: 기다리는 동안 스레드를 놓는다 |
|---|---|---|
| **동기**: 반환값으로 받는다 | Feign 호출 자체. `HttpURLConnection`이 응답을 읽을 때까지 스레드를 멈춥니다 | **전환 후** `suspend` 호출. 코드는 순서대로 쓰지만 기다리는 동안 스레드는 다른 요청을 처리합니다 |
| **비동기**: 나중에 통지받는다 | **전환 전** 스레드풀 위임. 호출한 쪽은 풀려나지만 맡은 스레드가 응답이 올 때까지 블로킹됩니다 | WebClient 내부. 요청을 소켓에 쓰고 바로 돌아오며, 응답이 오면 이벤트 루프가 이어서 처리합니다 |

전환 전 구조는 왼쪽 아래 칸, 전환 후는 오른쪽 위 칸입니다. 코드 모양(순서대로 쓰는 `suspend` 함수)은 그대로 두고 기다리는 방식만 바꿉니다.

## 2. 기존 구조의 문제 — 스레드풀에 맡긴 블로킹 호출

### 2.1 블로킹 호출을 스레드풀로 넘기던 구조

WebFlux 서버는 요청을 보통 CPU 코어 수만큼의 이벤트 루프 스레드로 처리합니다. 논블로킹 서버는 애플리케이션이 블로킹하지 않는다고 가정하기 때문입니다. 이벤트 루프에서 Feign을 바로 부르면 그 스레드가 응답을 기다리며 멈추고, 같은 루프의 다른 요청도 함께 멈춥니다. 그래서 기존 코드는 호출을 전용 스레드풀로 넘기고 있었습니다.

```kotlin
// 전환 전: 호출하는 곳마다 이렇게 감쌌다
return withContext(blockingIoDispatcher) {
    itemClient.findItem(itemId)
}
```

Spring 레퍼런스는 이 방식을 비상구(escape hatch)라고 부릅니다. 블로킹 라이브러리를 꼭 써야 하면 다른 스레드로 넘길 수는 있지만, 블로킹 API는 이 동시성 모델에 맞지 않는다는 뜻입니다.

### 2.2 응답을 기다리는 동안 묶이는 스레드

- 동시에 기다리는 호출 수만큼 스레드가 필요합니다.
- 풀이 가득 차면 작업은 큐에서 기다립니다. `ThreadPoolTaskExecutor`의 큐 크기 기본값은 `Integer.MAX_VALUE`라 거절도, 대기 타임아웃도 없습니다. 이 대기 시간은 HTTP 타임아웃에도 포함되지 않습니다.
- 하위 서비스가 느려지면 묶이는 스레드가 늘고, 넘친 호출은 끝없이 쌓입니다.

### 2.3 기능 추가가 끝난 OpenFeign

Spring Cloud OpenFeign은 기능 추가가 종료(feature-complete)됐고, 프로젝트 README에서 Spring Framework의 HTTP Service Client로 옮기라고 안내하고 있습니다.

## 3. 왜 `@HttpExchange`인가

| 후보 | 판단 |
|---|---|
| Reactive Feign (서드파티) | Feign 모델을 유지할 수 있지만 서드파티 의존성이 하나 더 늘고, Spring의 권장 방향과 다릅니다 |
| WebClient 직접 호출 | 가능하지만 호출부마다 요청 조립 코드가 생기고, 인터페이스 선언 방식을 잃습니다 |
| HTTP Interface | Spring Framework 기본 기능입니다. 인터페이스로 선언하는 방식이 Feign과 같아 바꿀 곳이 적고, Kotlin `suspend` 함수를 지원합니다 |

```kotlin
// 전환 후 인터페이스
interface ItemClient {
    @GetExchange("/items/{itemId}")
    suspend fun findItem(@PathVariable itemId: Long): Item?
}

// 전환 후 호출부: 스레드풀 위임이 사라진다
return itemClient.findItem(itemId)
```

<figure class="hx-fig"><div class="hx-figs"><svg viewBox="0 0 880 300" role="img" aria-label="전환 전에는 이벤트 루프가 Feign 전용 스레드풀로 호출을 넘기고 그 스레드가 블로킹 소켓으로 응답을 기다린다. 전환 후에는 WebClient 와 연결 풀이 이벤트 루프 위에서 논블로킹으로 호출한다." class="hx-svg" style="min-width:660px"><defs><marker id="a1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="currentColor"/></marker></defs><text x="10" y="18" class="hx-t hx-th">전환 전</text><rect x="10" y="40" width="140" height="64" rx="8" class="hx-b hx-"/><text x="80.0" y="68.0" text-anchor="middle" class="hx-t hx-tb">요청</text><text x="80.0" y="86.0" text-anchor="middle" class="hx-t hx-ts">WebFlux 핸들러</text><rect x="190" y="40" width="140" height="64" rx="8" class="hx-b hx-loop"/><text x="260.0" y="68.0" text-anchor="middle" class="hx-t hx-tb">이벤트 루프</text><text x="260.0" y="86.0" text-anchor="middle" class="hx-t hx-ts">소수의 고정 스레드</text><rect x="370" y="40" width="140" height="64" rx="8" class="hx-b hx-old"/><text x="440.0" y="68.0" text-anchor="middle" class="hx-t hx-tb">Feign 전용 스레드풀</text><text x="440.0" y="86.0" text-anchor="middle" class="hx-t hx-ts">고정 크기 + 무제한 큐</text><rect x="550" y="40" width="140" height="64" rx="8" class="hx-b hx-old"/><text x="620.0" y="68.0" text-anchor="middle" class="hx-t hx-tb">HttpURLConnection</text><text x="620.0" y="86.0" text-anchor="middle" class="hx-t hx-ts">블로킹 소켓 읽기</text><rect x="730" y="40" width="140" height="64" rx="8" class="hx-b hx-"/><text x="800.0" y="68.0" text-anchor="middle" class="hx-t hx-tb">내부 API</text><text x="800.0" y="86.0" text-anchor="middle" class="hx-t hx-ts">다른 서비스</text><line x1="150" y1="72" x2="188" y2="72" class="hx-ln" marker-end="url(#a1)"/><line x1="330" y1="72" x2="368" y2="72" class="hx-ln" marker-end="url(#a1)"/><text x="350" y="32" text-anchor="middle" class="hx-t hx-ts hx-mono">withContext</text><line x1="510" y1="72" x2="548" y2="72" class="hx-ln" marker-end="url(#a1)"/><text x="530" y="32" text-anchor="middle" class="hx-t hx-ts hx-mono">Feign 호출</text><line x1="690" y1="72" x2="728" y2="72" class="hx-ln" marker-end="url(#a1)"/><text x="710" y="32" text-anchor="middle" class="hx-t hx-ts hx-mono">HTTP</text><path d="M440,104 V122 H260 V108" class="hx-ln hx-dash" marker-end="url(#a1)"/><text x="450" y="128" class="hx-t hx-ts">응답이 오면 이벤트 루프로 돌아와 코루틴 재개</text><text x="10" y="166" class="hx-t hx-th">전환 후</text><rect x="10" y="188" width="140" height="64" rx="8" class="hx-b hx-"/><text x="80.0" y="216.0" text-anchor="middle" class="hx-t hx-tb">요청</text><text x="80.0" y="234.0" text-anchor="middle" class="hx-t hx-ts">WebFlux 핸들러</text><rect x="190" y="188" width="140" height="64" rx="8" class="hx-b hx-loop"/><text x="260.0" y="216.0" text-anchor="middle" class="hx-t hx-tb">이벤트 루프</text><text x="260.0" y="234.0" text-anchor="middle" class="hx-t hx-ts">소수의 고정 스레드</text><rect x="370" y="188" width="140" height="64" rx="8" class="hx-b hx-new"/><text x="440.0" y="216.0" text-anchor="middle" class="hx-t hx-tb">WebClient</text><text x="440.0" y="234.0" text-anchor="middle" class="hx-t hx-ts">@HttpExchange 프록시</text><rect x="550" y="188" width="140" height="64" rx="8" class="hx-b hx-new"/><text x="620.0" y="216.0" text-anchor="middle" class="hx-t hx-tb">Reactor Netty 연결 풀</text><text x="620.0" y="234.0" text-anchor="middle" class="hx-t hx-ts">논블로킹 소켓</text><rect x="730" y="188" width="140" height="64" rx="8" class="hx-b hx-"/><text x="800.0" y="216.0" text-anchor="middle" class="hx-t hx-tb">내부 API</text><text x="800.0" y="234.0" text-anchor="middle" class="hx-t hx-ts">다른 서비스</text><line x1="150" y1="220" x2="188" y2="220" class="hx-ln" marker-end="url(#a1)"/><line x1="330" y1="220" x2="368" y2="220" class="hx-ln" marker-end="url(#a1)"/><text x="350" y="180" text-anchor="middle" class="hx-t hx-ts hx-mono">suspend 호출</text><line x1="510" y1="220" x2="548" y2="220" class="hx-ln" marker-end="url(#a1)"/><text x="530" y="180" text-anchor="middle" class="hx-t hx-ts hx-mono">논블로킹 쓰기</text><line x1="690" y1="220" x2="728" y2="220" class="hx-ln" marker-end="url(#a1)"/><text x="710" y="180" text-anchor="middle" class="hx-t hx-ts hx-mono">HTTP</text><path d="M620,252 V272 H260 V256" class="hx-ln hx-dash" marker-end="url(#a1)"/><text x="630" y="290" text-anchor="end" class="hx-t hx-ts">응답 바이트가 오면 이벤트 루프가 읽고 코루틴 재개 (중간 스레드 없음)</text></svg></div><figcaption class="hx-cap">그림 1. 바뀌는 곳은 가운데 두 칸입니다. 블로킹 전용 스레드풀과 블로킹 소켓이 빠지고, WebClient와 연결 풀이 이벤트 루프 위에서 그 일을 맡습니다. 요청 경로와 하위 API는 그대로입니다.</figcaption></figure>

<figure class="hx-fig"><div class="hx-figs"><svg viewBox="0 0 880 275" role="img" aria-label="하위 API 가 응답하는 동안 전환 전에는 Feign 전용 스레드 하나가 처음부터 끝까지 블로킹되고, 전환 후에는 요청을 쓸 때와 응답을 읽을 때만 이벤트 루프를 잠깐 쓴다." class="hx-svg" style="min-width:660px"><text x="10" y="18" class="hx-t hx-th">전환 전</text><text x="10" y="47" class="hx-t">이벤트 루프</text><line x1="200" y1="42" x2="860" y2="42" class="hx-grid"/><rect x="200" y="30" width="34" height="24" rx="4" class="hx-b hx-loop"/><rect x="826" y="30" width="34" height="24" rx="4" class="hx-b hx-loop"/><text x="530.0" y="46" text-anchor="middle" class="hx-t hx-ts">비어 있음 · 다른 요청 처리</text><text x="10" y="81" class="hx-t">Feign 전용 스레드</text><line x1="200" y1="76" x2="860" y2="76" class="hx-grid"/><rect x="234" y="64" width="592" height="24" rx="4" class="hx-b hx-old"/><text x="530.0" y="80" text-anchor="middle" class="hx-t hx-tm">응답을 기다리며 블로킹, 이 스레드는 다른 일을 못 한다</text><text x="10" y="130" class="hx-t hx-th">전환 후</text><text x="10" y="159" class="hx-t">이벤트 루프</text><line x1="200" y1="154" x2="860" y2="154" class="hx-grid"/><rect x="200" y="142" width="34" height="24" rx="4" class="hx-b hx-loop"/><rect x="826" y="142" width="34" height="24" rx="4" class="hx-b hx-loop"/><text x="530.0" y="158" text-anchor="middle" class="hx-t hx-ts">비어 있음 · 다른 요청 처리</text><text x="10" y="193" class="hx-t">추가 스레드</text><line x1="200" y1="188" x2="860" y2="188" class="hx-grid"/><text x="530.0" y="193" text-anchor="middle" class="hx-t hx-tm hx-okt">없음. 기다리는 동안 이 호출에 묶인 스레드가 0개</text><line x1="200" y1="236" x2="860" y2="236" class="hx-ln"/><line x1="200" y1="230" x2="200" y2="242" class="hx-ln"/><line x1="860" y1="230" x2="860" y2="242" class="hx-ln"/><text x="200" y="262" class="hx-t hx-ts">요청 전송</text><text x="860" y="262" text-anchor="end" class="hx-t hx-ts">응답 도착</text><text x="530.0" y="262" text-anchor="middle" class="hx-t hx-ts">하위 API 처리 시간</text></svg></div><figcaption class="hx-cap">그림 2. 호출 한 번 동안의 스레드 사용입니다. 두 방식 모두 이벤트 루프는 비어 있고, 차이는 아래 줄에 있습니다. 전환 전에는 기다리는 내내 스레드 하나를 붙잡고, 전환 후에는 붙잡는 스레드가 없습니다. 짧은 파란 막대는 요청을 쓰거나 응답을 읽는 순간에만 쓰는 이벤트 루프입니다.</figcaption></figure>

호출 한 번이 빨라지지는 않습니다. 하위 서비스의 응답 시간은 그대로입니다. 달라지는 것은 동시에 기다리는 호출이 많을 때 스레드가 고갈되지 않는다는 점입니다.

<figure class="hx-fig"><div class="hx-figs"><svg viewBox="0 0 880 180" role="img" aria-label="전환 전에는 기다리는 호출마다 스레드가 묶이고 넘친 호출은 무제한 큐에서 기다린다. 전환 후에는 기다리는 호출이 연결로만 남고 이벤트 루프 몇 개가 처리한다." class="hx-svg" style="min-width:660px"><text x="10" y="20" class="hx-t hx-th">전환 전, 하위 API 가 느려지면</text><rect x="20" y="44" width="14" height="14" rx="3" class="hx-b hx-old"/><rect x="39" y="44" width="14" height="14" rx="3" class="hx-b hx-old"/><rect x="58" y="44" width="14" height="14" rx="3" class="hx-b hx-old"/><rect x="77" y="44" width="14" height="14" rx="3" class="hx-b hx-old"/><rect x="96" y="44" width="14" height="14" rx="3" class="hx-b hx-old"/><rect x="115" y="44" width="14" height="14" rx="3" class="hx-b hx-old"/><rect x="134" y="44" width="14" height="14" rx="3" class="hx-b hx-old"/><rect x="153" y="44" width="14" height="14" rx="3" class="hx-b hx-old"/><rect x="172" y="44" width="14" height="14" rx="3" class="hx-b hx-old"/><rect x="191" y="44" width="14" height="14" rx="3" class="hx-b hx-old"/><rect x="20" y="63" width="14" height="14" rx="3" class="hx-b hx-old"/><rect x="39" y="63" width="14" height="14" rx="3" class="hx-b hx-old"/><rect x="58" y="63" width="14" height="14" rx="3" class="hx-b hx-old"/><rect x="77" y="63" width="14" height="14" rx="3" class="hx-b hx-old"/><rect x="96" y="63" width="14" height="14" rx="3" class="hx-b hx-old"/><rect x="115" y="63" width="14" height="14" rx="3" class="hx-b hx-old"/><rect x="134" y="63" width="14" height="14" rx="3" class="hx-b hx-old"/><rect x="153" y="63" width="14" height="14" rx="3" class="hx-b hx-old"/><rect x="172" y="63" width="14" height="14" rx="3" class="hx-b hx-old"/><rect x="191" y="63" width="14" height="14" rx="3" class="hx-b hx-old"/><rect x="20" y="82" width="14" height="14" rx="3" class="hx-b hx-old"/><rect x="39" y="82" width="14" height="14" rx="3" class="hx-b hx-old"/><rect x="58" y="82" width="14" height="14" rx="3" class="hx-b hx-old"/><rect x="77" y="82" width="14" height="14" rx="3" class="hx-b hx-old"/><rect x="96" y="82" width="14" height="14" rx="3" class="hx-b hx-old"/><rect x="115" y="82" width="14" height="14" rx="3" class="hx-b hx-old"/><rect x="134" y="82" width="14" height="14" rx="3" class="hx-b hx-old"/><rect x="153" y="82" width="14" height="14" rx="3" class="hx-b hx-old"/><rect x="172" y="82" width="14" height="14" rx="3" class="hx-b hx-old"/><rect x="191" y="82" width="14" height="14" rx="3" class="hx-b hx-old"/><rect x="20" y="101" width="14" height="14" rx="3" class="hx-b hx-q"/><rect x="39" y="101" width="14" height="14" rx="3" class="hx-b hx-q"/><rect x="58" y="101" width="14" height="14" rx="3" class="hx-b hx-q"/><rect x="77" y="101" width="14" height="14" rx="3" class="hx-b hx-q"/><rect x="96" y="101" width="14" height="14" rx="3" class="hx-b hx-q"/><rect x="115" y="101" width="14" height="14" rx="3" class="hx-b hx-q"/><rect x="134" y="101" width="14" height="14" rx="3" class="hx-b hx-q"/><rect x="153" y="101" width="14" height="14" rx="3" class="hx-b hx-q"/><rect x="172" y="101" width="14" height="14" rx="3" class="hx-b hx-q"/><rect x="191" y="101" width="14" height="14" rx="3" class="hx-b hx-q"/><rect x="20" y="120" width="14" height="14" rx="3" class="hx-b hx-q"/><rect x="39" y="120" width="14" height="14" rx="3" class="hx-b hx-q"/><rect x="58" y="120" width="14" height="14" rx="3" class="hx-b hx-q"/><rect x="77" y="120" width="14" height="14" rx="3" class="hx-b hx-q"/><rect x="96" y="120" width="14" height="14" rx="3" class="hx-b hx-q"/><rect x="115" y="120" width="14" height="14" rx="3" class="hx-b hx-q"/><rect x="134" y="120" width="14" height="14" rx="3" class="hx-b hx-q"/><rect x="153" y="120" width="14" height="14" rx="3" class="hx-b hx-q"/><rect x="172" y="120" width="14" height="14" rx="3" class="hx-b hx-q"/><rect x="191" y="120" width="14" height="14" rx="3" class="hx-b hx-q"/><rect x="236" y="48" width="14" height="14" rx="3" class="hx-b hx-old"/><text x="258" y="60" class="hx-t hx-tm">기다리는 호출마다 스레드 1개</text><text x="258" y="78" class="hx-t hx-ts">스레드풀이 가득 찰 때까지 점유</text><rect x="236" y="120" width="14" height="14" rx="3" class="hx-b hx-q"/><text x="258" y="132" class="hx-t hx-tm">넘친 호출은 큐에서 대기</text><text x="258" y="150" class="hx-t hx-ts">큐 크기 무제한, 대기 타임아웃 없음</text><line x1="440" y1="10" x2="440" y2="170" class="hx-grid"/><text x="460" y="20" class="hx-t hx-th">전환 후, 하위 API 가 느려지면</text><rect x="470" y="44" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="489" y="44" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="508" y="44" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="527" y="44" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="546" y="44" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="565" y="44" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="584" y="44" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="603" y="44" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="622" y="44" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="641" y="44" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="470" y="63" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="489" y="63" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="508" y="63" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="527" y="63" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="546" y="63" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="565" y="63" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="584" y="63" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="603" y="63" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="622" y="63" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="641" y="63" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="470" y="82" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="489" y="82" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="508" y="82" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="527" y="82" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="546" y="82" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="565" y="82" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="584" y="82" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="603" y="82" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="622" y="82" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="641" y="82" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="470" y="101" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="489" y="101" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="508" y="101" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="527" y="101" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="546" y="101" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="565" y="101" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="584" y="101" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="603" y="101" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="622" y="101" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="641" y="101" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="470" y="120" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="489" y="120" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="508" y="120" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="527" y="120" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="546" y="120" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="565" y="120" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="584" y="120" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="603" y="120" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="622" y="120" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="641" y="120" width="14" height="14" rx="3" class="hx-b hx-new"/><rect x="686" y="48" width="14" height="14" rx="3" class="hx-b hx-new"/><text x="708" y="60" class="hx-t hx-tm">기다리는 호출은 연결로만 존재</text><text x="708" y="78" class="hx-t hx-ts">연결 수·대기 수·대기 시간에 상한</text><rect x="686" y="120" width="14" height="14" rx="3" class="hx-b hx-loop"/><rect x="705" y="120" width="14" height="14" rx="3" class="hx-b hx-loop"/><rect x="724" y="120" width="14" height="14" rx="3" class="hx-b hx-loop"/><rect x="743" y="120" width="14" height="14" rx="3" class="hx-b hx-loop"/><text x="766" y="132" class="hx-t hx-tm">이벤트 루프만</text><text x="708" y="150" class="hx-t hx-ts">응답이 온 연결만 처리</text></svg></div><figcaption class="hx-cap">그림 3. 하위 API가 느려져 기다리는 호출이 쌓일 때입니다. 전환 전에는 기다리는 호출 수만큼 스레드가 필요하고, 모자라면 제한도 타임아웃도 없는 큐에 쌓입니다. 전환 후에는 기다리는 호출이 연결로만 남고 스레드는 늘지 않습니다. 칸의 개수는 개념을 나타낼 뿐 실측값이 아닙니다.</figcaption></figure>

## 4. 기존 동작 맞추기 — 설정과 기본값 확인

호출 방식만 바꾸고, 응답·에러·타임아웃처럼 다른 서비스나 사용자가 체감하는 동작은 바꾸지 않기로 했습니다. 그러려면 기존 동작이 실제로 어땠는지부터 확인해야 했습니다.

### 4.1 설정 파일의 타임아웃이 적용되지 않던 이유

예를 들어 설정 파일에 Feign 타임아웃이 아래처럼 적혀 있다고 해 보겠습니다.

```yaml
feign:
  client:
    config:
      default:
        connectTimeout: 3000
        readTimeout: 3000
```

Spring Cloud OpenFeign 4.x(Spring Boot 3)는 이 설정을 `spring.cloud.openfeign.client` 접두사로만 읽습니다(`FeignClientProperties`). 키 이름을 바꾸지 않고 업그레이드했다면 `feign.*` 키는 무시되고, feign-core의 `Request.Options()` 기본값인 **연결 10초, 읽기 60초**가 적용됩니다.

<figure class="hx-fig"><div class="hx-figs"><svg viewBox="0 0 880 160" role="img" aria-label="설정 파일의 feign.client.config 키는 OpenFeign 4.x 의 FeignClientProperties 가 읽는 spring.cloud.openfeign.client 접두사와 달라 무시되고, Request.Options 기본값인 연결 10초 읽기 60초가 적용된다." class="hx-svg" style="min-width:660px"><defs><marker id="a3" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="currentColor"/></marker></defs><rect x="10" y="30" width="250" height="92" rx="8" class="hx-b hx-old"/><text x="26" y="56" class="hx-t hx-ts">설정 파일</text><text x="26" y="80" class="hx-t hx-mono hx-tm">feign.client.config</text><text x="26" y="100" class="hx-t hx-mono hx-tm">  .default.connectTimeout</text><rect x="315" y="30" width="250" height="92" rx="8" class="hx-b"/><text x="331" y="56" class="hx-t hx-ts">OpenFeign 4.x 가 읽는 키</text><text x="331" y="80" class="hx-t hx-mono hx-tm">FeignClientProperties</text><text x="331" y="100" class="hx-t hx-mono hx-tm">spring.cloud.openfeign.client</text><rect x="620" y="30" width="250" height="92" rx="8" class="hx-b hx-new"/><text x="636" y="56" class="hx-t hx-ts">실제로 적용된 값</text><text x="636" y="80" class="hx-t hx-tb">Request.Options() 기본값</text><text x="636" y="100" class="hx-t hx-tm">연결 10초, 읽기 60초</text><line x1="262" y1="76" x2="311" y2="76" class="hx-ln hx-dash"/><g class="hx-xmark"><line x1="279" y1="68" x2="295" y2="84"/><line x1="295" y1="68" x2="279" y2="84"/></g><text x="287" y="142" text-anchor="middle" class="hx-t hx-ts">접두사가 달라 읽히지 않음</text><line x1="567" y1="76" x2="616" y2="76" class="hx-ln" marker-end="url(#a3)"/><text x="592" y="142" text-anchor="middle" class="hx-t hx-ts">설정이 없으니 기본값</text></svg></div><figcaption class="hx-cap">그림 4. 설정 파일에 값이 있어도 그 키를 읽는 코드가 없으면 적용되지 않습니다. Spring Boot 3 / OpenFeign 4.x부터 접두사가 바뀌어, 옛 키는 조용히 무시되고 라이브러리 기본값이 쓰입니다.</figcaption></figure>

설정 파일의 값을 옮겼다면 그 값과 60초 사이에 응답하던 호출이 전환 후 새로 실패합니다. 그래서 기존 값은 설정 파일이 아니라 그 키를 읽는 코드와 라이브러리 기본값으로 확인했습니다.

### 4.2 기존 동작과 맞춘 항목

기존 Feign은 별도 HTTP 클라이언트 모듈 없이 JDK `HttpURLConnection`을 쓰고 있었습니다(의존성 트리로 확인). 그래서 기준은 Feign 기본값과 JDK 기본 동작입니다.

| 항목 | 기존 (Feign + HttpURLConnection) | 전환 후 |
|---|---|---|
| 타임아웃 | 연결 10초, 읽기 60초 (`Request.Options()` 기본값) | 연결 10초, `responseTimeout` 60초 |
| 쉬는 연결 | 5초 뒤 정리, 최근 반납된 연결부터 재사용 (JDK `KeepAliveCache`) | `maxIdleTime(5s)`, `evictInBackground(5s)`, `lifo()` |
| 재시도 | 응답 전 I/O 오류는 POST가 아니면 1회 재시도 | 같은 조건의 1회 재시도 필터 |
| API 버전 헤더 | 메서드마다 `headers = ["X-Api-Version=1"]` | WebClient 기본 헤더 |
| 에러 응답 | 하위 서비스 에러를 처리하는 기존 경로 | 같은 경로로 처리 |

**타임아웃의 의미.** Reactor Netty `responseTimeout`은 요청을 보낸 뒤 네트워크 읽기 사이의 최대 간격입니다. Feign의 읽기 타임아웃(소켓에서 다음 데이터를 기다리는 시간)과 의미가 같습니다. 커넥션에 `ReadTimeoutHandler`를 직접 붙이는 방식은 풀에 반납된 커넥션에 핸들러가 남을 수 있어 쓰지 않았습니다.

**쉬는 연결.** JDK는 서버가 따로 시간을 알려 주지 않으면 쉬는 연결을 목적지당 5개까지 남기고, 5초가 지나면 닫으며, 가장 최근에 반납된 연결부터 다시 씁니다(`addFirst` / `pollFirst`). Reactor Netty의 기본값은 쉬는 연결을 시간으로 정리하지 않고 먼저 반납된 연결부터 쓰기 때문에, 설정을 비워 두면 동작이 달라집니다.

```kotlin
private val connectionProvider = ConnectionProvider.builder("internal-api")
    .maxConnections(500)
    .maxIdleTime(Duration.ofSeconds(5))
    .evictInBackground(Duration.ofSeconds(5))
    .lifo()
    .build()
```

**재시도.** JDK `HttpURLConnection`은 응답 헤더를 읽다가 I/O 오류가 나면 POST가 아닌 요청을 새 연결로 한 번 더 보냅니다. 그래서 서버가 요청을 받은 직후 연결을 끊어도(배포 중 재시작 등) 기존 코드는 재시도로 성공했습니다. Reactor Netty는 요청을 보내기 전에 끊긴 경우만 재시도합니다. 그래서 내장 재시도를 끄고(`disableRetry(true)`), 같은 조건의 필터를 넣었습니다.

<figure class="hx-fig"><div class="hx-figs"><svg viewBox="0 0 880 196" role="img" aria-label="요청 중 오류가 응답 헤더 전이고, 연결 실패나 타임아웃이 아니고, POST 가 아니고, 아직 재시도하지 않았을 때만 새 연결로 한 번 다시 요청한다. 그 밖에는 처음 예외를 그대로 던진다." class="hx-svg" style="min-width:660px"><defs><marker id="a4" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="currentColor"/></marker></defs><rect x="10" y="30" width="120" height="64" rx="8" class="hx-b hx-loop"/><text x="70.0" y="67.0" text-anchor="middle" class="hx-t hx-tb">요청 중 오류</text><rect x="158" y="30" width="120" height="64" rx="8" class="hx-b hx-"/><text x="218.0" y="58.0" text-anchor="middle" class="hx-t hx-tb">응답 헤더</text><text x="218.0" y="76.0" text-anchor="middle" class="hx-t hx-ts">받기 전인가</text><rect x="306" y="30" width="120" height="64" rx="8" class="hx-b hx-"/><text x="366.0" y="58.0" text-anchor="middle" class="hx-t hx-tb">연결·DNS 실패나</text><text x="366.0" y="76.0" text-anchor="middle" class="hx-t hx-ts">타임아웃이 아닌가</text><rect x="454" y="30" width="120" height="64" rx="8" class="hx-b hx-"/><text x="514.0" y="58.0" text-anchor="middle" class="hx-t hx-tb">POST 가</text><text x="514.0" y="76.0" text-anchor="middle" class="hx-t hx-ts">아닌가</text><rect x="602" y="30" width="120" height="64" rx="8" class="hx-b hx-"/><text x="662.0" y="58.0" text-anchor="middle" class="hx-t hx-tb">아직 재시도</text><text x="662.0" y="76.0" text-anchor="middle" class="hx-t hx-ts">하지 않았나</text><rect x="750" y="30" width="120" height="64" rx="8" class="hx-b hx-new"/><text x="810.0" y="58.0" text-anchor="middle" class="hx-t hx-tb">새 연결로</text><text x="810.0" y="76.0" text-anchor="middle" class="hx-t hx-ts">1회 재요청</text><line x1="130" y1="62" x2="156" y2="62" class="hx-ln" marker-end="url(#a4)"/><line x1="278" y1="62" x2="304" y2="62" class="hx-ln" marker-end="url(#a4)"/><text x="291" y="54" text-anchor="middle" class="hx-t hx-ts">예</text><line x1="426" y1="62" x2="452" y2="62" class="hx-ln" marker-end="url(#a4)"/><text x="439" y="54" text-anchor="middle" class="hx-t hx-ts">예</text><line x1="574" y1="62" x2="600" y2="62" class="hx-ln" marker-end="url(#a4)"/><text x="587" y="54" text-anchor="middle" class="hx-t hx-ts">예</text><line x1="722" y1="62" x2="748" y2="62" class="hx-ln" marker-end="url(#a4)"/><text x="735" y="54" text-anchor="middle" class="hx-t hx-ts">예</text><line x1="218" y1="96" x2="218" y2="140" class="hx-ln" marker-end="url(#a4)"/><text x="224" y="122" class="hx-t hx-ts">아니오</text><line x1="366" y1="96" x2="366" y2="140" class="hx-ln" marker-end="url(#a4)"/><text x="372" y="122" class="hx-t hx-ts">아니오</text><line x1="514" y1="96" x2="514" y2="140" class="hx-ln" marker-end="url(#a4)"/><text x="520" y="122" class="hx-t hx-ts">아니오</text><line x1="662" y1="96" x2="662" y2="140" class="hx-ln" marker-end="url(#a4)"/><text x="668" y="122" class="hx-t hx-ts">아니오</text><rect x="158" y="144" width="564" height="40" rx="8" class="hx-b hx-old"/><text x="440.0" y="169" text-anchor="middle" class="hx-t hx-tb">재시도하지 않고 처음 예외를 그대로 던진다</text></svg></div><figcaption class="hx-cap">그림 5. JDK HttpURLConnection의 재시도 조건을 옮긴 필터입니다. 응답 헤더를 받기 전에 생긴 I/O 오류만, POST가 아닐 때, 한 번만 다시 보냅니다. 연결 단계 실패와 타임아웃은 기존과 같이 재시도하지 않습니다.</figcaption></figure>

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

`onRetryExhaustedThrow`를 빼면 재시도가 끝났을 때 예외가 `RetryExhaustedException`으로 감싸져 예외 타입이 바뀝니다.

**API 버전 헤더.** `@HttpExchange`의 `headers` 속성은 Spring 6.2에서 추가됐습니다. 6.1에서는 기본 헤더로 넣고, 다른 버전이 필요한 메서드는 `@RequestHeader` 파라미터로 덮어씁니다. WebClient는 기본 헤더를 먼저 넣고 요청 헤더로 같은 키를 덮어쓰기 때문에 두 값이 함께 나가지 않습니다.

### 4.3 맞추지 않은 차이: 동시성

기존에는 모든 호출을 합쳐 전용 스레드풀 크기가 동시 호출을 묶었고, 넘치면 무제한 큐에서 기다렸습니다. 전환 후에는 대상 서버마다 연결 500개, 대기 1000개, 대기 45초입니다(`HttpClient.create()` 기본값과 같습니다).

- 동시 호출을 묶는 것 자체는 코루틴 `Semaphore`로 스레드를 잡지 않고도 할 수 있습니다. 하지만 정확히 맞추려면 무제한·무기한 대기열까지 복사해야 합니다. 이번에 없애려던 동작입니다.
- 조회할 수 있는 기간의 운영 지표에서 호출량은 어느 상한에도 닿은 적이 없었습니다.
- 호출부에는 여러 건을 동시에 보내는 코드가 없고, 대부분 캐시를 거칩니다. 나가는 동시 호출은 들어오는 동시 요청을 넘을 수 없습니다.

### 4.4 맞출 수 없는 차이

- JDK는 쉬는 연결을 목적지당 5개까지만 남깁니다. Reactor Netty에는 이 옵션이 없어 초과분이 최대 5초 늦게 닫힙니다.
- JDK는 재시도할 때 반드시 새 소켓을 엽니다. 전환 후에는 풀에 쉬고 있는 다른 연결을 받을 수 있습니다.

## 5. 검증 방법

- **요청 형태.** 실제 `HttpServiceProxyFactory` 프록시에 가짜 `ExchangeFunction`을 물려, 나가는 URL·쿼리·헤더와 응답 디코딩을 확인했습니다. 컬렉션 파라미터는 Feign과 같이 같은 이름을 반복하고(`ids=1&ids=2`), null 파라미터는 보내지 않습니다.
- **재시도.** 가짜 응답 테스트에 더해, 실제 소켓 서버를 띄워 첫 연결에서는 요청을 읽고 끊고, 두 번째 연결에서 성공하는지 확인했습니다.
- **기본값.** 리뷰가 단정한 라이브러리 기본값도 진입점부터 소스로 따라가 확인했습니다. 커넥션 풀 기본 상한을 16으로 잘못 짚은 리뷰가 있었는데, `HttpClient.create()`는 `ConnectionProvider.create(name, 500)`을 씁니다. 16은 `ConnectionProvider.builder()`로 직접 만들 때의 기본값(코어 수 × 2, 최소 16)입니다.

## 6. 마치며

- 블로킹 클라이언트를 스레드풀로 넘기는 구조는 동작은 하지만, 기다리는 시간만큼 스레드를 쓰고 넘친 호출을 끝없이 쌓습니다. `@HttpExchange` + `suspend`로 바꾸면 호출부 코드 모양은 그대로 두고 이 문제를 없앨 수 있습니다.
- 설정 파일의 값, 라이브러리 기본값, JDK의 숨은 재시도처럼 코드에 드러나지 않는 동작은 소스로 확인해야 했습니다.
- 기본값은 진입점마다 다를 수 있습니다. 같은 라이브러리 안에서도 `create()`와 `builder()`의 기본 상한이 다릅니다.

## References

- [Spring Framework Reference — WebFlux Concurrency Model](https://docs.spring.io/spring-framework/reference/6.1/web/webflux/new-framework.html#webflux-concurrency-model)
- [Spring Framework Reference — HTTP Interface](https://docs.spring.io/spring-framework/reference/6.1/integration/rest-clients.html#rest-http-interface)
- [Spring Cloud OpenFeign README](https://github.com/spring-cloud/spring-cloud-openfeign)
- [Reactor Netty Reference — HTTP Client](https://projectreactor.io/docs/netty/release/reference/http-client.html)
- JDK 17 소스 `sun.net.www.http.KeepAliveCache`, `sun.net.www.http.HttpClient`
