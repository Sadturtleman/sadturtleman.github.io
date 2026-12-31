---
title: "칸이 5,000개인 화면에서 문자열을 5,000번 만들고 있었다"
date: 2026-08-29 17:30:00 +0900
categories: [개발, 성능]
tags: [performance, react, flyweight, memoization, 디자인패턴]
---

점자 편집기([Semojum/FE](https://github.com/Semojum/FE))에 마우스 드래그로 여러 칸을 한꺼번에 선택하는 기능을 붙인 뒤, 렌더링 중에 도는 연산량을 뒤늦게 세어 보고 아차 싶었다. 가로 32칸 × 세로 26줄짜리 점자 판면에서 글자 한 칸이 곧 `<div>` 하나인데, 마우스를 끄는 동안 초당 수십 번씩 한 판의 920칸 전체가 다시 계산되면서 매번 CSS 클래스 문자열을 새로 조합해 만들고 있었다.

여기에 [flyweight 패턴](https://en.wikipedia.org/wiki/Flyweight_pattern)과 줄 단위 메모이제이션을 적용해 함수 벤치마크 기준 실행 시간을 17배 줄였고, 렌더 도중 새로 할당되는 클래스 문자열을 920개에서 0개로 만들었다. 다만 처음 기대했던 '메모리 절감'은 반만 맞는 이야기였고, 첫 구현에서는 이름만 flyweight였지 조회할 때마다 또 다른 문자열을 새로 찍어내는 실수도 거쳤다.

## DOM 총량은 막아 뒀는데 재계산 횟수가 남았다

편집기 화면은 글자 하나가 들어가는 '칸', 칸 32개가 모인 '줄', 줄 26개가 모인 '판' 단위로 이어진다. 판 하나를 그릴 때 생성되는 DOM 요소 수는 아래와 같다.

| 단위 | 요소 수 |
|---|---|
| 한 줄 | 줄 `<div>` 1 + 줄번호 1 + 칸 32 = 34 |
| 한 판 | 눈금줄 34 + 26줄 × 34 = 약 920 |
| 화면에 붙는 판 | 보이는 판 + 앞뒤 2판씩 ≈ 5~6판 |
| 합계 | 약 5,000~5,500 |

문서 전체의 DOM 총량은 이미 가상 스크롤과 [`content-visibility: auto`](https://developer.mozilla.org/en-US/docs/Web/CSS/content-visibility)로 제어해 둔 상태였다. 현재 보고 있는 화면 근처 5~6판만 실제 DOM에 마운트하고 화면 밖 판은 브라우저가 레이아웃과 페인트를 건너뛰므로, 문서가 300판으로 늘어나도 DOM 노드 수는 5,000개 선을 넘지 않는다.

구멍은 총량이 아니라 한 판 안에서 일어나는 재렌더링이었다. 커서가 한 칸만 옆으로 움직여도 해당 판에 속한 920칸이 전부 다시 평가됐고, 칸마다 아래 클래스 조합 함수가 돌고 있었다.

```ts
// 칸 하나의 CSS 클래스를 만든다. 렌더마다, 칸마다 배열을 만들고 join한다.
const cellCls = (row, selected, isCaret, highlighted, dimmed, find, inSelection) =>
  [
    'flex h-[19px] w-[19px] shrink-0 items-center justify-center …', // 크기·정렬 (늘 같음)
    'border-[#e4ebf5]',                                              // 테두리 (늘 같음)
    isCaret ? 'bg-[#5b8ce6] text-white'          // 커서가 놓인 칸
      : inSelection ? 'bg-[#5b8ce6]/35'          // 드래그로 고른 칸
      : find === 'active' ? 'bg-[#f9c74f] …'     // 검색 결과 중 지금 보는 것
      : /* … 아홉 갈래 … */ 'bg-white',           // 아무것도 아닌 칸
    dimmed && !isCaret ? 'text-[#c8ccd4]' : '',  // 흐리게 표시할 글자인지
  ].join(' ');
```

호출 한 번에 임시 배열 하나와 `join(' ')` 결과 문자열 하나가 새로 만들어진다. 한 판이 다시 그려질 때마다 배열과 문자열이 920쌍씩 할당되고 버려지는 구조였다.

## 경우의 수를 세어 보니 18개뿐이었다

여러 인스턴스가 공통으로 갖는 불변 데이터를 밖으로 빼 하나만 공유하는 게 flyweight 패턴이다. 우리 격자 화면에 대입해 보면 공유 가능한 대상이 명확히 갈린다.

각 칸의 DOM 노드 자체는 화면상 고유한 좌표를 차지해야 하므로 공유할 수 없다. 반면 칸에 붙는 `className` 문자열은 분기 조건을 다 세어 봐도 기본, 커서, 드래그 선택, 검색 현재 위치, 검색 일반 결과, 커서가 놓인 줄, 수정 불가, 경고, 강조까지 아홉 가지 상태뿐이었다. 여기에 흐리게 표시(`dimmed`) 여부 두 가지를 곱해도 가능한 결과 문자열은 총 18종류로 끝난다.

결과가 18종류뿐인데 매 렌더마다 920번씩 문자열을 이어 붙일 이유가 없었다. 앱 초기화 시점에 2차원 배열로 18개를 미리 만들어 두고 인덱스로 꺼내 쓰도록 바꿨다.

```ts
// 아홉 가지 모양에 번호를 준다. 고르는 순서가 곧 우선순위다.
const TONE = { caret: 0, sel: 1, findActive: 2, /* … */ plain: 8 } as const;

// [모양][흐리게] 두 겹 배열. 열여덟 개를 앱 시작할 때 한 번만 이어 붙인다.
const CELL_CLASS: string[][] = TONE_CLASS.map((tone) => [
  `${CELL_BASE} ${tone}`,
  `${CELL_BASE} ${tone} ${CELL_DIM}`,
]);

// 이제 이 함수는 아무것도 만들지 않는다. 어느 칸인지 골라서 꺼내 줄 뿐이다.
export const cellClassFor = (row, selected, isCaret, highlighted, dimmed, find, inSelection) => {
  const tone = isCaret ? TONE.caret : inSelection ? TONE.sel : /* … */ TONE.plain;
  return CELL_CLASS[tone][dimmed && !isCaret ? 1 : 0];
};
```

부수적인 이점도 생겼다. 매번 같은 내용의 새 문자열이 아니라 아예 동일한 문자열 참조(reference)를 반환하므로, React가 이전 props와 `className` 변경 여부를 비교할 때 문자열 길이를 따라 글자를 대조할 필요 없이 포인터 비교 한 번으로 끝낸다.

## 첫 구현의 실수: 문자열 키로 조회하면 할당은 그대로다

사실 처음부터 위처럼 2차원 정수 인덱스로 짠 건 아니었다. 첫 수정 때는 습관대로 상태 조합을 템플릿 리터럴 키로 묶어 객체 맵에서 꺼내도록 작성했다.

```ts
return CELL_CLASS[`${tone}|${dimmed && !isCaret ? 1 : 0}`];   // ← 여기
```

결과 문자열 18개를 미리 캐시해 뒀으니 할당을 없앴다고 착각했는데, 정작 조회하는 줄에서 매번 `` `${tone}|${dim}` ``이라는 키 문자열을 920개씩 새로 만들고 있었다. 할당되는 문자열의 길이만 짧아졌을 뿐 객체 생성 횟수는 원점 그대로였다.

기존 `join` 방식, 문자열 키 조회 방식, 2차원 배열 인덱스 조회 방식 세 가지를 한 판(920칸) × 2,000프레임(총 184만 회 호출) 조건으로 벤치마크해 보니 차이가 그대로 드러났다.

```js
const CELLS = 920, FRAMES = 2000;
const run = (fn, label) => {
  let sink = 0;                       // 결과를 안 쓰면 엔진이 통째로 지워버린다
  const t0 = performance.now();
  for (let f = 0; f < FRAMES; f++)
    for (let i = 0; i < CELLS; i++) sink += fn(i % 9, (i & 7) === 0).length;
  console.log(label, (performance.now() - t0).toFixed(1), 'ms');
};
```

| 방식 | 시간 |
|---|---|
| 1) 배열 만들고 `join` | 84~87 ms |
| 2) flyweight에 문자열 키로 조회 | 32~33 ms |
| 3) flyweight에 배열 색인으로 조회 | 4.9~5.1 ms |

3회 반복 편차 ±3% 이내에서 2차원 배열 색인 방식(3번)은 기존 방식(1번) 대비 약 17배, 문자열 키 방식(2번) 대비로도 6.3배 빨랐다. 미리 만들어 두었느냐보다 꺼내 쓰는 경로에서 새 할당이 0건인지를 확인해야 했다.

## 상주 메모리가 아니라 GC가 치울 단명 객체를 줄인 셈

힙 사용량도 직접 찍어 봤다. GC가 회수하지 못하도록 호출 결과 200만 개를 미리 잡아 둔 배열에 전부 매달아 두고 전후 `heapUsed`를 비교했다.

```js
const N = 2_000_000;
const hold = new Array(N);              // 배열 자체는 측정 시작 전에 미리 잡아 둔다
const before = process.memoryUsage().heapUsed;
for (let i = 0; i < N; i++) hold[i] = fn(i % 9, (i & 7) === 0);
const after = process.memoryUsage().heapUsed;
```

| 방식 | 200만 개를 붙들었을 때 힙 증가 | 서로 다른 값 |
|---|---|---|
| 배열과 `join` | +86 MB | 18개 |
| flyweight | +0.0 MB | 18개 |

담긴 텍스트 종류는 양쪽 다 18개뿐인데 `join` 쪽은 서로 다른 문자열 인스턴스 200만 개가 생겨 86MB를 더 썼고, flyweight 쪽은 기존 18개 문자열에 대한 참조만 채워져 추가 힙 증가가 0.0MB였다.

다만 실제 브라우저 런타임에서 저 86MB가 메모리에 계속 상주하고 있었던 건 아니다. 매 프레임 렌더가 끝나면 직전 프레임의 문자열 920개는 곧바로 참조를 잃고 영 제너레이션(Young Generation) 가비지가 된다. 즉 이번 작업으로 줄인 건 앱의 상주 메모리 점유율이 아니라 드래그 중 초당 수십 번씩 쌓이던 단명 객체 할당량과 GC 수거에 쓰이던 CPU 시간이었다.

## 줄 단위 `React.memo`와 메모를 깨뜨리던 세 군데

문자열 생성 비용을 없애도 React가 매번 920개 셀 컴포넌트를 끝까지 순회하며 가상 DOM을 비교하는 비용은 그대로 남는다. 커서 이동이나 드래그 선택 변화는 대개 한두 줄에만 영향을 주므로, 줄(34개 요소) 단위로 [`React.memo`](https://react.dev/reference/react/memo)를 씌워 나머지 줄은 아예 비교를 건너뛰게 만들었다. 다시 훑는 대상이 920개에서 34개로 줄어든다.

<iframe src="/assets/diagrams/2026-08-29-flyweight-grid-cell-class.html"
        title="메모 단위와 생성 비용을 비교한 다이어그램"
        loading="lazy" width="100%" height="620"
        style="border:1px solid var(--main-border-color); border-radius:6px;"></iframe>

> 잘려 보이면 [전체 화면으로 열기](/assets/diagrams/2026-08-29-flyweight-grid-cell-class.html).
{: .prompt-tip }

막상 `React.memo`를 붙인 직후에는 기대만큼 스킵이 일어나지 않았다. 부모가 내려주는 props 중에 렌더마다 새 참조를 만드는 코드가 세 군데 숨어 있었기 때문이다.

- 선택 범위를 `{from, to}` 객체 리터럴로 넘기던 부분을 원시 숫자 props 두 개로 쪼갰다. 객체로 넘기면 값이 같아도 매번 새 참조라 얕은 비교가 항상 실패한다.
- 데이터가 비어 있는 줄에 습관적으로 적어 둔 `mask[i] ?? []` 기본값이 매 렌더마다 새 빈 배열 인스턴스를 만들고 있었다. 모듈 상단에 동결된 공유 빈 배열 상수 하나를 선언해 넘기도록 고쳤다.
- 현재 줄이 위아래 줄과 같은 문단 묶음인지 판별하려고 전체 줄 배열을 통째로 넘기던 구조도 걷어냈다. 배열 중 한 줄만 바뀌어도 모든 줄의 메모가 깨지기 때문에, 인접 여부 계산은 부모에서 끝내고 자식 줄에는 boolean 값 두 개만 내려보냈다.

## 아직 못 잰 것과 다음 단계

한계도 명확히 남겨 둔다. 위에 적은 17배와 86MB는 순수 함수 호출만 떼어 놓고 돌린 마이크로벤치마크 수치다. 실제 브라우저에서 마우스를 빠르게 드래그할 때 프레임당 커밋 시간이 몇 ms 줄었는지는 아직 종단 간 프로파일링으로 재지 못했다. 만약 줄 단위 메모이제이션 후에도 저사양 PC에서 드래그 끊김이 남는다면, 다음 단계로는 한 줄(32칸)을 개별 `<div>` 대신 텍스트 노드 한 덩어리로 그리고 선택과 커서 하이라이트만 그 위에 오버레이 사각형으로 얹어 DOM 수를 30분의 1로 줄이는 방향을 검토할 생각이다.

## 참고 자료

- [`memo`](https://react.dev/reference/react/memo) : props가 그대로면 다시 그리지 않게 하는 방법과, 메모가 깨지는 흔한 이유
- [`useMemo`](https://react.dev/reference/react/useMemo) : 렌더마다 새로 만들어지는 값을 붙잡아 두기
- [`content-visibility`](https://developer.mozilla.org/en-US/docs/Web/CSS/content-visibility) : 화면 밖 요소의 배치와 그리기를 건너뛰기
- [`Map`](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Map) : 키 순서가 보장되는 자료구조, 상한을 둔 캐시에 쓸 때
- [Flyweight pattern](https://en.wikipedia.org/wiki/Flyweight_pattern) : 패턴의 원래 정의
- 이번 작업 커밋: [`c6fd4cd`](https://github.com/Semojum/FE/commit/c6fd4cde0c343eda22f15a07510d8e1b39f03050)
