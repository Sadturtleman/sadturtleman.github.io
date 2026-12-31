---
title: "대용량 파일은 직접 넣어 봐야 안다: 90MB PDF와 125만 셀이 알려준 것"
date: 2026-08-26 17:20:00 +0900
categories: [개발, 성능]
tags: [performance, testing, pdfjs, profiling]
---

고화질 대용량 파일을 넣으면 점자 편집기([Semojum/FE](https://github.com/Semojum/FE)) 기능이 거의 다 깨진다는 제보를 받았다. 평소 테스트용으로 갖고 있던 22MB 파일로는 아무리 돌려도 멀쩡해서 이상 없다고 결론 내릴 뻔했다가, 600dpi로 렌더링한 90MB짜리 스캔본 PDF를 직접 만들어 넣어 봤다.

결과는 예상 밖이었다. 90MB에서도 기능 자체는 깨지지 않았는데, 막연히 '대용량'이라고 한 덩어리로 부르던 문제가 파일 바이트 용량, 쪽당 이미지 해상도, 변환 후 출력 셀 규모라는 전혀 다른 세 가지 병목으로 갈라졌다. 정작 실제 버그는 상한선(95MiB)을 살짝 넘긴 108MB 파일을 넣었을 때 거부 처리 경로에서 튀어나왔다.

## 원하는 용량의 스캔본 PDF부터 직접 만들기

극단적으로 큰 테스트 파일은 구하기부터 애매하다. 실사용자 문서는 보안상 가져올 수 없고, 웹에 돌아다니는 대용량 샘플은 우리 서비스에 들어오는 문제집 스캔본과 내부 구조가 다르다. 그래서 갖고 있던 일반 문서를 600dpi 이미지로 다시 렌더링한 뒤 전면 이미지 PDF로 재조립했다.

```bash
# 실제 문서를 600dpi로 렌더 → A4 한 쪽이 4959×7017 픽셀, 약 1.8MB
pdftoppm -jpeg -jpegopt quality=90 -r 600 원본.pdf hi
```

뽑아낸 JPEG들을 외부 라이브러리 없이 파이썬 스크립트로 직접 PDF 컨테이너에 감쌌다. JPEG 바이트 스트림을 재압축 없이 그대로 넣기 때문에 이미지 용량 합계가 곧 최종 PDF 크기가 되어 목표 용량을 정확히 맞출 수 있었다.

```python
# JPEG를 /DCTDecode 이미지 XObject로 그대로 품는 PDF를 쓴다 (핵심 부분만)
def build(images, out, dpi=200):
    for path in images:
        w, h, comps = jpeg_size(path)        # SOF 마커에서 크기를 읽는다
        raw = open(path, 'rb').read()
        img_id = add(
            b'<< /Type /XObject /Subtype /Image /Width %d /Height %d '
            b'/ColorSpace /DeviceRGB /BitsPerComponent 8 '
            b'/Filter /DCTDecode /Length %d >>\nstream\n' % (w, h, len(raw))
            + raw + b'\nendstream'
        )
        pw, ph = w * 72.0 / dpi, h * 72.0 / dpi   # 픽셀 → 포인트
        content = b'q %.2f 0 0 %.2f 0 0 cm /Im0 Do Q' % (pw, ph)
        # ... Page 객체에 XObject와 Contents를 연결
```

같은 쪽 이미지를 반복해서 이어 붙여 네 단계의 테스트 파일을 준비했다. 상한선 안쪽만 보지 않고 거부 경로까지 함께 태워 보려고 상한(95MiB)을 넘는 108MB 파일까지 세트로 묶었다.

| 파일 | 크기 | 쪽수 | 용도 |
| --- | --- | --- | --- |
| 01 | 18MB | 10 | 실사용 규모의 고화질판 |
| 02 | 54MB | 30 | 중간 |
| 03 | 90MB | 50 | 상한(95MiB) 직전 |
| 04 | 108MB | 60 | 거부되는지 확인용 |

## 측정해 보니 '파일이 크다'는 말은 세 가지 다른 문제였다

네 파일을 순서대로 넣으며 구간별 소요 시간을 찍어 보니 병목이 도는 축이 세 갈래로 완전히 분리됐다.

<iframe src="/assets/diagrams/2026-08-26-why-you-must-test-with-huge-files.html"
        title="크다는 말을 세 축으로 가르는 다이어그램"
        loading="lazy" width="100%" height="620"
        style="border:1px solid var(--main-border-color); border-radius:6px;"></iframe>

> 잘려 보이면 [전체 화면으로 열기](/assets/diagrams/2026-08-26-why-you-must-test-with-huge-files.html).
{: .prompt-tip }

파일의 바이트 용량은 오직 서버 업로드 시간에만 비례했다. 18MB가 6.7초, 54MB가 17.8초, 90MB가 21.6초로 선형에 가깝게 늘었다.

반면 로컬 뷰어에서 PDF를 여는 초기 비용은 18MB에서 155ms, 54MB에서 37ms, 90MB에서 64ms로 전체 파일 용량과 무관했다. 대신 개별 쪽 하나를 캔버스에 그릴 때마다 파일 크기와 상관없이 400~1,300ms가 걸렸다. 4959×7017 픽셀, 즉 한 쪽당 35메가픽셀짜리 JPEG를 디코딩하는 비용이었다. 화면 미리보기 영역에는 1.2메가픽셀만 필요한데도 원본 35메가픽셀을 매번 다 풀어야 했다.

가장 의외였던 건 변환 결과물의 출력 규모였다. 우리 서비스는 입력 문서를 점자 판면(26줄 × 32칸) 격자로 변환해 화면에 펼치는데, 입력 파일 바이트 크기와 결과 DOM 규모가 전혀 비례하지 않았다.

| 입력 | 출력 판면 | 격자 셀 | DOM 요소 |
| --- | --- | --- | --- |
| 90MB PDF (50쪽) | 107면 | 89,024 | 98,630 |
| 1.2MB 텍스트 | 1,505면 | 1,252,160 | 1,384,826 |

1.2MB짜리 순수 텍스트 파일 하나가 90MB 고화질 PDF보다 14배 많은 125만 셀(DOM 138만 개)을 만들어 냈다. 대용량 테스트를 파일 바이트 수로만 생각하고 PDF 용량만 키웠다면 가장 무거운 렌더링 경로는 건드려 보지도 못할 뻔했다.

## pdf.js 플래그가 안 먹혔던 이유와 이웃 쪽 선렌더링

쪽당 400~1,300ms가 걸리는 이미지 디코딩 시간을 줄여 보려고 [pdf.js API 문서](https://mozilla.github.io/pdf.js/api/)를 뒤져 `enableHWA`(캔버스 하드웨어 가속) 옵션과 렌더링 배율을 조합해 같은 쪽을 반복 측정해 봤다.

| 설정 | 워커(파싱, 디코드) | 그리기 |
| --- | --- | --- |
| 현재 (배율 2) | 502ms | 464ms |
| `enableHWA: true` | 435ms | 435ms |
| 배율 1 | 382ms | 423ms |
| 둘 다 | 392ms | 416ms |

네 조합 모두 별 차이가 없었다. 원인을 파 보니 pdf.js 5.x는 이미 브라우저 네이티브 디코더인 [WebCodecs의 `ImageDecoder`](https://developer.mozilla.org/en-US/docs/Web/API/ImageDecoder)를 사용하고 있었다. 느린 자바스크립트 디코더 때문이 아니라 35메가픽셀 JPEG 자체를 푸는 물리적 시간이라 옵션 플래그로 깎을 여지가 없었다.

대신 같은 측정 로그에서 눈에 띈 숫자가 있었다.

| | 시간 |
| --- | --- |
| 처음 보는 쪽 그리기 | 497ms |
| 이미 본 쪽 다시 그리기 | 43ms |

pdf.js가 한 번 디코딩한 이미지 결과를 문서 인스턴스 내부에 캐시하고 있었다. 느린 건 각 쪽을 맨 처음 펼칠 때 한 번뿐이었다. 그래서 현재 보고 있는 쪽의 렌더링이 끝난 직후 유휴 시간에 앞뒤 이웃 쪽을 화면 밖 임시 캔버스에 미리 한 번 그려 두도록 순서를 바꿨다. 사용자가 다음 쪽으로 넘기는 순간에는 이미 캐시가 채워져 있어 43ms 경로로 바로 그려진다.

```ts
// 지금 쪽을 다 그린 뒤, 앞뒤 쪽을 화면 밖 캔버스에 한 번 그려 둔다.
// 실패해도 그만이다. 그 쪽으로 갈 때 정식 경로가 다시 그린다.
for (const n of [currentPage + 1, currentPage - 1]) {
  if (n < 1 || n > pdf.numPages) continue;
  const page = await pdf.getPage(n);
  const base = page.getViewport({ scale: 1 });
  const viewport = page.getViewport({ scale: (width * dpr) / base.width });
  const canvas = document.createElement('canvas');
  canvas.width = viewport.width;
  canvas.height = viewport.height;
  await page.render({
    canvasContext: canvas.getContext('2d', { alpha: false })!,
    viewport,
  }).promise;
}
```

출력 셀이 125만 개까지 불어나는 세 번째 축은 다행히 앞서 적용해 둔 판면 단위 메모이제이션과 컨테이너 이벤트 위임, [`content-visibility: auto`](https://developer.mozilla.org/en-US/docs/Web/CSS/content-visibility)가 잘 버텨 줬다. DOM 요소 138만 개짜리 텍스트 문서에서 검색어 13,802건을 일괄 치환하는 동안에도 메인 스레드 블로킹은 0ms로 유지됐다.

체감 끊김 여부도 눈대중 대신 [Long Tasks API](https://developer.mozilla.org/en-US/docs/Web/API/PerformanceLongTaskTiming)로 수치화했다. 메인 스레드를 50ms 넘게 점유한 작업만 모아서 합산했다(보통 100ms를 넘기면 사용자가 입력 지연을 느낀다).

```js
// 조작 하나가 UI를 얼마나 붙잡는지 잰다
const stalls = [];
new PerformanceObserver((list) => {
  for (const e of list.getEntries()) {
    stalls.push({ t: Math.round(e.startTime), ms: Math.round(e.duration) });
  }
}).observe({ entryTypes: ['longtask'] });

const since = (t0) => stalls.filter((s) => s.t >= t0).reduce((sum, s) => sum + s.ms, 0);
```

두 가지 편집 모드와 테스트 파일 여섯 개를 교차 실행한 전체 시나리오에서 50ms 초과 작업은 총 7건, 단일 최대 시간은 141ms였다.

## 정작 깨진 곳은 108MB 파일의 거부 경로였다

90MB 파일까지 무사히 통과한 뒤 마지막으로 상한 초과 확인용 108MB 파일을 넣었을 때 화면이 이상해졌다.

용량 제한 자체는 걸려서 서버로 업로드 요청이 나가지는 않았다. 그런데 화면 상태가 반쯤 넘어간 채로 멈췄다. 상단 탭과 원본 패널에는 108MB 파일 이름이 버젓이 올라가 정상 첨부된 것처럼 보였고, 오른쪽 결과 패널에는 이유 설명 없이 '업로드 실패'만 떴으며, 왼쪽 원본 패널에서는 파일을 불러오지 못했다는 문구 위로 로딩 스피너가 끝없이 돌고 있었다.

용량 검사가 API 업로드 호출 직전에만 들어 있었던 탓이다. 거기까지 가기 전에 이미 파일 선택 핸들러가 화면 상태를 새 파일로 덮어쓴 뒤였다. [파일 입력을 받아들이는 첫 진입점](https://developer.mozilla.org/en-US/docs/Web/API/File_API/Using_files_from_web_applications)으로 용량 검증을 끌어올려, 상한을 넘으면 기존 미리보기 URL을 정리하고 에러 상태만 남기도록 수정했다.

```ts
// 용량은 받는 자리에서 거른다. 업로드 단계에서만 보면 이미 화면에 올라간 뒤다.
const sizeError = fileSizeMessage(file);
if (sizeError) {
  setFileState((prev) => {
    if (prev.previewUrl) URL.revokeObjectURL(prev.previewUrl);
    return { ...EMPTY_STATE, error: sizeError };
  });
  return;
}
```

코드를 고치다 보니 기존 안내 문구와 실제 제한값도 서로 어긋나 있었다. UI 문구는 '100MB까지 가능'이라고 적혀 있는데 실제 코드 상한은 `95MiB`여서, 97MB짜리 파일을 넣은 사용자는 왜 거부됐는지 알 길이 없었다. 임계값과 실제 입력 파일 크기를 함께 보여 주도록 메시지를 맞췄다.

```
업로드할 수 있는 파일 크기는 95MB까지입니다. (넣으신 파일 108MB)
```

정상 범위 안의 22MB 파일만 계속 돌려 봤다면 이 코드 분기에는 한 번도 들어가지 못했을 버그였다. 사용자 제보가 내 로컬에서 재현되지 않을 때 제일 먼저 의심해야 할 건 내 테스트 입력의 크기와 형태였다.

## 참고 자료

- [Long Tasks API](https://developer.mozilla.org/en-US/docs/Web/API/PerformanceLongTaskTiming) 와 [W3C 명세](https://w3c.github.io/longtasks/)
- [`ImageDecoder` (WebCodecs)](https://developer.mozilla.org/en-US/docs/Web/API/ImageDecoder)
- [`content-visibility`](https://developer.mozilla.org/en-US/docs/Web/CSS/content-visibility)
- [pdf.js API](https://mozilla.github.io/pdf.js/api/)
- [웹 애플리케이션에서 파일 다루기](https://developer.mozilla.org/en-US/docs/Web/API/File_API/Using_files_from_web_applications)
