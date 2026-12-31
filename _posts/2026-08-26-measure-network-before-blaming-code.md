---
title: "느릴 때는 코드보다 네트워크를 먼저 갈라 봐라"
date: 2026-08-26 00:46:46 +0900
categories: [개발, 성능]
tags: [performance, network, ttfb, profiling, pdfjs]
mermaid: true
---

프런트엔드 병목을 두 군데 찾아내 조작 한 번당 200ms씩 멈추던 현상을 0ms로 줄여 놨다. 그런데도 사용자가 가장 답답해하던 문제, 점자 점역 데스크톱 앱([Semojum/FE](https://github.com/Semojum/FE))에서 무거운 PDF 하나를 열 때 걸리는 5~10초 대기는 그대로였다. 제일 마지막에야 요청의 첫 바이트 도달 시간(TTFB)을 계층별로 쪼개 봤고, 그 10초 동안 클라이언트 코드가 쓴 시간은 거의 없었다는 사실을 뒤늦게 확인했다.

코드를 먼저 뜯어고치느라 진단 순서를 거꾸로 밟았고, 중간에는 백그라운드 탭의 측정 노이즈를 걸러내지 못해 엉뚱한 수치를 보고했다가 정정하는 삽질도 겪었다.

## 코드에서 고친 두 가지 병목과 그대로 남은 10초 대기

물론 처음 뜯어본 클라이언트 코드에도 실제 병목은 있었다.

첫 번째는 데스크톱 셸(Tauri)의 파일 업로드 IPC 구간이었다. `@tauri-apps/plugin-http` 플러그인 내부를 열어 보니 바이너리 요청 본문을 Rust 네이티브 레이어로 넘기기 전에 아래처럼 변환하고 있었다.

```js
// @tauri-apps/plugin-http 2.5.9 — dist-js/index.js
const buffer = await req.arrayBuffer();
const data = buffer.byteLength !== 0
  ? Array.from(new Uint8Array(buffer))   // 22MB → 원소 2,200만 개짜리 JS 배열
  : null;
```

22MB짜리 PDF 바이트 버퍼를 원소 2,200만 개짜리 일반 자바스크립트 배열로 복사한 뒤, 그걸 다시 거대한 JSON 문자열로 직렬화해 넘기는 구조였다. 개발자 도구 콘솔에서 이 변환 비용만 따로 찍어 봤다.

```js
const buf = await (await fetch('/sample.pdf')).arrayBuffer();
const t0 = performance.now();
const arr = Array.from(new Uint8Array(buf));   // 1,558ms
const t1 = performance.now();
const json = JSON.stringify({ data: arr });    // 470ms, 7,687만 자
console.log(Math.round(t1 - t0), Math.round(performance.now() - t1), json.length);
```

배열 변환에 1,558ms, 7,687만 자(약 77MB) JSON 직렬화에 470ms가 걸리며 2초 넘게 메인 스레드가 완전히 얼어붙었다. 다행히 API 서버에 웹뷰 오리진 CORS가 열려 있어서, 바이너리 업로드만 Tauri 플러그인 대신 브라우저 표준 `fetch`를 바로 타도록 우회해 배열 변환과 IPC 직렬화를 통째로 덜어냈다.

두 번째는 점자 결과 격자의 재렌더링이었다. 한 판면이 26줄 × 32칸이라 10쪽짜리 문서만 열어도 38면, 셀 31,616개가 그려진다. 메모이제이션도 가상화도 안 걸려 있어서 커서를 옮기거나 마우스를 올릴 때마다 3만 개 셀이 매번 다시 조정되고 있었다. 판면 단위 `React.memo`와 이벤트 핸들러 위임, `content-visibility: auto`를 적용해 조작당 200ms씩 튀던 지연을 0ms로 내렸다.

문제는 이 두 가지를 다 반영한 뒤에도 문서를 처음 열 때의 5~10초 체감 대기가 조금도 줄지 않았다는 점이었다.

## 백그라운드 탭 때문에 '38배 개선'이라고 오보고한 실수

원인을 더 찾다가 중간에 헛다리를 크게 짚었다. 한글 PDF 글자가 깨지는 버그를 고치면서 pdf.js에 CMap 리소스가 빠져 있던 걸 찾아 연결했는데, 전후 렌더링 시간을 재 보니 6,331ms에서 164ms로 줄어 있었다. 38배 빨라졌다며 문서 열기 지연의 주범도 이것이었다고 팀에 공유했다.

곧바로 다시 확인해 보니 완전히 틀린 숫자였다. 6,331ms는 pdf.js가 쓴 시간이 아니라 내 측정 환경이 만든 허수였다.

pdf.js는 캔버스 렌더링을 `requestAnimationFrame` 콜백에 나눠 태우는데, 브라우저는 [백그라운드에 가려진 탭에서 `requestAnimationFrame` 호출을 멈춘다](https://developer.mozilla.org/en-US/docs/Web/API/Window/requestAnimationFrame). 자동화 측정 브라우저 탭이 다른 창 뒤에 가려져 있던 몇 초 동안 타이머만 흘러갔고, 그 대기 시간을 렌더링 소요 시간으로 잘못 읽은 것이었다. 탭을 화면 맨 앞으로 꺼내 놓고 다시 재니 CMap 유무와 상관없이 렌더링은 19ms에 끝났다. 잘못 공유했던 수치를 바로 정정하고, 이후 모든 측정 스크립트 맨 앞에는 탭 가시성과 `rAF` 동작 여부를 확인하는 가드를 넣었다.

```js
// 숨은 탭에서 잰 값은 버린다. rAF가 멈춰 있어 렌더가 몇 초로 보인다.
if (document.visibilityState !== 'visible') {
  throw new Error('탭이 숨겨져 있음, 측정 무효');
}
const rafAlive = await new Promise((resolve) => {
  const timer = setTimeout(() => resolve(false), 1000);
  requestAnimationFrame(() => { clearTimeout(timer); resolve(true); });
});
console.assert(rafAlive, 'rAF가 돌지 않는다. 이 측정은 신뢰할 수 없다.');
```

## TTFB를 쪼개 보니 요청 하나가 태평양을 왕복하고 있었다

클라이언트 렌더링이 19ms인데도 문서 열기가 5~10초씩 걸린다면 남은 곳은 네트워크뿐이었다. 브라우저의 [PerformanceResourceTiming](https://developer.mozilla.org/en-US/docs/Web/API/PerformanceResourceTiming) API로 페이지 데이터 조회 요청(`/pages/`)을 구간별로 갈라 봤다.

```js
// 요청 하나를 DNS / TCP / TLS / 서버 대기 / 내려받기로 나눈다
const split = (e) => ({
  DNS: Math.round(e.domainLookupEnd - e.domainLookupStart),
  TCP: Math.round((e.secureConnectionStart || e.connectEnd) - e.connectStart),
  TLS: e.secureConnectionStart
    ? Math.round(e.connectEnd - e.secureConnectionStart)
    : 0,
  서버대기: Math.round(e.responseStart - e.requestStart), // TTFB
  내려받기: Math.round(e.responseEnd - e.responseStart),
  전체: Math.round(e.duration),
});

performance
  .getEntriesByType('resource')
  .filter((e) => e.name.includes('/pages/'))
  .map(split);
```

요청 10건의 평균치는 아래와 같았다.

| 구간 | 시간 |
| --- | --- |
| 큐 대기 | 1ms |
| DNS / TCP / TLS | 0ms *(개발 서버 프록시 경유)* |
| 서버 대기 (TTFB) | 1,056ms |
| 내려받기 | 193ms |
| 응답 크기 | 17~58KB |

응답 본문은 고작 17~58KB인데 첫 바이트가 떨어지기까지(TTFB) 1초 넘게 걸리고 있었다. 로컬 개발 서버 프록시를 거치느라 0ms로 가려진 실제 연결 수립 비용까지 확인하려고, 213바이트짜리 가장 가벼운 공개 버전 확인 엔드포인트에 `curl`을 직접 날려 봤다.

```bash
# curl은 구간별 시각을 그대로 찍어 준다
FMT='%{time_namelookup} %{time_connect} %{time_appconnect} %{time_starttransfer} %{time_total}\n'
curl -s -o /dev/null -w "$FMT" https://api.example.com/api/public/app-version
```

| 구간 | 새 연결 | 연결 재사용 |
| --- | --- | --- |
| DNS | 2~3ms | 0 |
| TCP 핸드셰이크 | 147~157ms | 0 |
| TLS 핸드셰이크 | 155~181ms | 0 |
| TTFB | 548~746ms | 529~553ms |
| 전체 | 860~1,087ms | 530~553ms |

TCP 핸드셰이크 한 번에만 약 150ms(왕복 RTT 150ms)가 찍혔다. 응답 헤더 두 줄을 더 열어 보니 전체 경로가 그대로 드러났다.

```
cf-ray: …-SJC                          ← 엣지가 산호세
x-envoy-upstream-service-time: 90~276  ← 애플리케이션이 실제로 쓴 시간
TTFB(총): 721~924ms
```

```mermaid
flowchart LR
    A["브라우저<br/>(한국)"] -->|"TCP 150ms<br/>TLS 170ms"| B["Cloudflare 엣지<br/>SJC · 산호세"]
    B -->|"왕복 450~650ms"| C["오리진 서버"]
    C -->|"처리 90~276ms"| C
    C --> B --> A

    style B fill:#ffe6cc,stroke:#f47726
    style C fill:#e6f0ff,stroke:#5b8ce6
```

한국에서 보낸 요청이 미국 산호세(`SJC`)에 있는 Cloudflare 엣지로 들어가며 새 연결 기준 약 300ms를 쓰고, 거기서 다시 오리진 서버까지 다녀오는 데 450~650ms(전체 TTFB 약 900ms에서 실제 서버 처리 시간 90~276ms를 뺀 값)가 더 붙고 있었다. 백엔드 애플리케이션 로직은 90~276ms 안에 정상적으로 응답하고 있었지만, 물리적인 네트워크 경로가 요청당 약 1초의 바닥 비용을 만들고 있었다.

## 프런트에서 당장 줄인 직렬 왕복과 인프라 과제

네트워크 왕복 한 번이 1초라는 사실을 알고 클라이언트 코드를 다시 열어 보니 문서 로딩 루프가 눈에 들어왔다.

```ts
// 10쪽이면 왕복 10번을 줄줄이 기다린다
for (let page = 1; page <= job.totalPages; page += 1) {
  pageData = await getJobPage(token, job.jobId, page);
}
```

10쪽짜리 문서를 열 때 1쪽 응답이 와야 2쪽을 요청하는 직렬 루프라 왕복 지연만 10초가 고스란히 쌓이고 있었다. 각 쪽 조회는 서로 의존성이 없으므로 동시성 상한을 5로 두고 병렬로 가져오게 바꿨다.

```ts
const CONCURRENCY = 5;
let next = 0;
const worker = async () => {
  for (;;) {
    const idx = next++;
    if (idx >= pages.length) return;
    results[idx] = [pages[idx], await getJobPage(token, jobId, pages[idx])];
  }
};
await Promise.all(
  Array.from({ length: Math.min(CONCURRENCY, pages.length) }, worker),
);
```

| | 시간 |
| --- | --- |
| 순차, 12건 합계 | 14,641ms |
| 5개씩 겹침, 실제 벽시계 | 5,607ms |

12쪽 기준 벽시계 대기 시간이 14.6초에서 5.6초로 2.6배 줄었다. 동시 요청 수를 5에서 10으로 더 올려 보기도 했지만 오리진 왕복 자체가 무거운 상태에서 한꺼번에 몰아 보내면 개별 요청의 TTFB가 같이 늘어나 큰 이득이 없었다.

결국 단일 요청의 1초 왕복을 깨려면 오리진 리전을 한국 근처로 옮기거나 Cloudflare [Argo Smart Routing](https://developers.cloudflare.com/argo-smart-routing/) 등으로 엣지-오리진 구간(요청당 0.5초 이상)을 줄여야 하고, API 스펙 차원에서는 쪽마다 따로 부르는 대신 여러 쪽을 한 번에 내려받는 배치 엔드포인트로 합쳐야 한다.

<iframe src="/assets/diagrams/2026-08-26-measure-network-before-blaming-code.html"
        title="느릴 때 확인하는 순서 다이어그램"
        loading="lazy" width="100%" height="620"
        style="border:1px solid var(--main-border-color); border-radius:6px;"></iframe>

> 잘려 보이면 [전체 화면으로 열기](/assets/diagrams/2026-08-26-measure-network-before-blaming-code.html).
{: .prompt-tip }

처음부터 `curl`과 Resource Timing으로 TTFB와 업스트림 처리 시간(`x-envoy-upstream-service-time`)을 먼저 갈라 봤다면 5분 안에 방향이 잡혔을 문제였다. 앞으로 체감 지연 제보를 받으면 프런트 코드 프로파일러를 켜기 전에 네트워크 구간 타이밍과 측정 환경(탭 가시성, 캐시, 프록시 유무)부터 먼저 찍어 볼 생각이다.

## 참고 자료

- [PerformanceResourceTiming](https://developer.mozilla.org/en-US/docs/Web/API/PerformanceResourceTiming) 와 [`responseStart`](https://developer.mozilla.org/en-US/docs/Web/API/PerformanceResourceTiming/responseStart)
- [Resource Timing](https://www.w3.org/TR/resource-timing/)
- [`Timing-Allow-Origin`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Timing-Allow-Origin) : 교차 출처 요청의 구간별 시각을 보려면 필요하다
- [Long animation frame timing](https://developer.mozilla.org/en-US/docs/Web/API/Performance_API/Long_animation_frame_timing) : 긴 프레임의 원인 스크립트까지 알려 준다
- [`requestAnimationFrame`](https://developer.mozilla.org/en-US/docs/Web/API/Window/requestAnimationFrame) : 백그라운드 탭에서의 동작
- [Argo Smart Routing](https://developers.cloudflare.com/argo-smart-routing/)
- [Tauri HTTP 플러그인](https://v2.tauri.app/plugin/http-client/)
