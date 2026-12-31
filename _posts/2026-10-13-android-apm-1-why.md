---
title: "Android APM 만들기 1편: 이 화면은 어떻게 들어가고, 왜 느린가"
date: 2026-10-13 20:00:00 +0900
categories: [개발, 안드로이드]
tags: [android, performance, profiling, gradle, compose]
mermaid: true
---

얼마 전 [마이페이지 한 화면의 로딩 시간을 개선](/posts/image-latency-is-round-trips/)하면서 꽤 많은 수작업을 치렀다. 화면이 실제로 쓸 수 있게 되는 시점을 잡으려고 측정용 Modifier 코드를 직접 심고, 앱을 강제 종료했다가 다시 띄우는 `adb` 스크립트를 짜서 150번을 반복 실행했다. 고작 화면 하나, 진입 경로 하나를 재는 데 그만큼의 품이 들었다.

화면이 스무 개만 넘어가도 이 방식은 더 이상 굴러가지 않는다. 홈에서 버튼을 눌러 들어갈 때와 푸시 알림이나 딥링크로 곧장 진입할 때의 비용이 제각각인데, 앱 전체에 화면이 총 몇 개이고 각각 어디서 들어올 수 있는지조차 머릿속 기억에 의존해야 하기 때문이다. 이 반복 작업을 개발자 PC에서 돌아가는 로컬 분석 도구로 자동화해 보려고 [android-apm](https://github.com/android-apm-tool/android-apm)을 만들기 시작했다(운영 중인 실사용자 기기에서 지표를 걷어 가는 원격 모니터링 SaaS가 아니라, 개발 단계에서 로컬로 띄워 쓰는 프로파일링 도구다). 1편에서는 본격적인 구현에 앞서 기존 도구들의 빈자리와 목표 구조를 먼저 정리해 둔다.

## 기존 프로파일러만으로는 계속 손이 갔던 세 가지

수동으로 화면 성능을 잴 때마다 발목을 잡던 지점은 세 군데였다.

가장 먼저 측정 대상의 전체 목록이 없다. 앱에 어떤 화면들이 있고 어떤 경로들로 진입할 수 있는지는 코드베이스 곳곳에 흩어져 있다. 홈 탭, 알림 클릭, 다른 화면에서의 전환이 모두 같은 목적지 화면으로 이어지더라도 앞단 상태에 따라 로딩 비용이 달라지는데, 결국 개발자가 당장 떠올린 대표 경로 한두 개만 재고 넘어가게 된다.

기존 도구들의 기준축이 '화면'이 아니라 '시간 구간'이라는 점도 아쉬웠다. [Android Studio 프로파일러](https://developer.android.com/studio/profile)와 [Perfetto](https://perfetto.dev/docs/)는 녹화된 시간 동안의 함수 호출과 CPU, 메모리 변화를 정밀하게 그려 주지만, 타임라인의 어느 지점에서 어떤 화면이 열렸는지는 사람이 눈으로 대조해 찾아야 한다. [Macrobenchmark](https://developer.android.com/topic/performance/benchmarking/macrobenchmark-overview)는 반복 실행을 자동화해 주지만 역시 어떤 화면을 어떤 순서로 열지 시나리오 코드를 사람이 일일이 작성해야 한다. 반대로 [Firebase Performance Monitoring](https://firebase.google.com/docs/perf-mon) 같은 운영 지표 도구는 배포 후 집계값을 보는 용도라, 개발 중에 "이 진입 경로에서 어느 함수가 몇 ms를 잡아먹었나"까지 파고들기 어렵다.

마지막으로 측정 당시의 환경 조건이 숫자에서 떨어져 나간다. 같은 코드라도 기기 사양, OS 버전, 디스크 캐시 유무, 네트워크 시간대에 따라 수치가 크게 출렁인다. 실제로 지난번 마이페이지 측정에서도 같은 원본 빌드를 40분 간격으로 두 번 쟀을 뿐인데 p95가 1,496ms에서 1,135ms로 달라졌다. 수치 옆에 기기와 조건 메타데이터가 함께 묶여 있지 않으면 이전 측정값과 비교할 수가 없다.

정밀한 로우레벨 계측기는 이미 충분하다. 내게 비어 있던 건 그 앞단의 '화면 목록과 진입 경로 지도'였고, 그 지도를 먼저 뽑아낸 뒤 측정 기록을 그 위에 매달고 싶었다.

## 빌드 타임 정적 수집과 런타임 실측의 결합

구상한 동작 흐름은 두 단계로 나뉜다.

1. 빌드 시점: Kotlin 컴파일러가 소스를 해석해 들고 있는 중간 표현(IR)을 읽어 앱 내 화면([Jetpack Compose](https://developer.android.com/develop/ui/compose/mental-model)의 `@Composable`) 목록과 화면 간 이동([Navigation 3](https://developer.android.com/guide/navigation/navigation-3) 등록 등) 후보를 추출한다. 앱을 기기에 띄우지 않아도 코드에서 확정할 수 있는 뼈대다.
2. 실행 시점: 계측 코드가 주입된 앱을 실기기에서 돌려 함수 호출 시간, CPU, 메모리, 디스크 I/O, 네트워크 요청을 수집하고 개발 PC의 로컬 서버로 스트리밍한다.

로컬 서버가 이 두 데이터를 합쳐 `localhost` 웹 대시보드에 화면 단위로 띄워 준다.

<iframe src="/assets/diagrams/2026-10-13-android-apm-1-why.html"
        title="Android APM 구조 다이어그램: 빌드 때 화면 목록을 만들고, 기기 실행 기록과 로컬 서버에서 합쳐 대시보드로 보여준다"
        loading="lazy" width="100%" height="880"
        style="border:1px solid var(--main-border-color); border-radius:6px;"></iframe>

> 잘려 보이면 [전체 화면으로 열기](/assets/diagrams/2026-10-13-android-apm-1-why.html).
{: .prompt-tip }

빌드 단계 분석을 [Kotlin 컴파일러 플러그인](https://kotlinlang.org/docs/custom-compiler-plugins.html)으로 잡은 이유는 함수 이름만으로는 화면을 식별할 수 없어서다. 이름이 `HomeScreen`이라고 꼭 독립 화면이라는 법도 없고, `Screen` 접미사가 없다고 화면이 아니라는 보장도 없다. 어떤 Composable이 Navigation 3(Nav3)의 어느 라우트 키에 등록되는지, 로그인 여부에 따라 어떤 화면으로 분기되는지는 실제 호출과 람다 전달 관계를 따라가야 나오는데, 선택한 [빌드 변형(variant)](https://developer.android.com/build/build-variants) 기준의 그 관계가 가장 온전하게 남아 있는 곳이 컴파일 도중의 IR이다.

## 목표하는 사용 흐름과 대시보드 구성

사용하는 개발자 입장에서는 플러그인 추가와 Gradle 태스크 실행 두 단계만 거치게 설계했다. 플러그인을 선언하거나 Gradle Sync를 돌릴 때는 아무 부가 작업도 돌지 않고, 명시적으로 APM 태스크를 호출했을 때만 수집과 서버가 기동된다.

```kotlin
// app/build.gradle.kts — 지금 샘플 앱에 실제로 적용돼 있는 형태
plugins {
    alias(libs.plugins.android.application)
    alias(libs.plugins.kotlin.compose)
    id("io.github.android-apm-tool.apm")
}
```

실행용 태스크 이름은 아직 구현 전 설계안에 정의해 둔 형태다.

```bash
# 설계안의 작업 이름 (아직 없음). <Variant> 자리에 Debug 같은 빌드 종류가 들어간다
./gradlew :app:apmCollectDebugCatalog   # 모듈마다 화면·진입 경로 후보 수집
./gradlew :app:apmMergeDebugCatalog     # 모듈 결과를 앱 하나의 목록으로 병합
./gradlew :app:apmRunDebug              # 분석 → 빌드 → 서버 → 기기 실행까지 한 번에
```

`apmRunDebug` 실행 후 브라우저에서 `localhost`를 열면 네 가지 뷰로 구성된 대시보드가 뜬다. 앞의 세 화면은 전체 지도에서 개별 경로의 함수 호출까지 위에서 아래로 좁혀 들어가는 구조다. 구현에 앞서 [Figma 시안](https://www.figma.com/design/qGdhVOiSGSh9VUAMFfl40h/APM?node-id=132-12445)으로 화면 구성을 먼저 확정했다.

> 시안에 나오는 앱(ShopSample), 화면, 수치는 전부 화면 구성을 보여주려고 만든 예시 데이터다. 실제로 잰 값이 아니다.
{: .prompt-info }

```mermaid
flowchart TD
    A["유저 로드 지도<br/>화면과 화면 이동을 그래프로"] -->|화면 상태 하나 선택| B["인바운드 경로·기기별 트레이스<br/>들어오는 경로별 측정값"]
    B -->|경로 하나 선택| C["함수 호출·자원 시계열<br/>호출 막대 + 자원 그래프"]
    D["구성 탐색<br/>모듈 의존성·권한·리소스"]
```

첫 화면인 유저 로드 지도는 앱의 각 화면을 노드로, 화면 전환을 화살표로 배치한다. 같은 화면이라도 로딩 중, 콘텐츠 표시, 빈 결과, 오류처럼 서로 다른 화면 상태를 노드 옆에 분리해 두어 '상품 상세의 오류 상태'처럼 특정 상태만 찍어서 들어갈 수 있다. 여기서 관심 있는 화면 구간을 묶어 분석 범위(유저 로드)로 지정한다.

![유저 로드 지도 시안. 홈, 검색 결과, 상품 상세, 장바구니, 로그인, 주문·결제 여섯 화면이 화살표로 이어지고, 각 화면 카드 오른쪽에 로딩·콘텐츠·오류 같은 상태 목록이 붙어 있다](/assets/img/android-apm/1-road-map.png){: w="1680" h="1080" }
_유저 로드 지도. 예시 앱의 6개 화면과 29개 상태. 상품 상세의 "콘텐츠" 상태를 고른 모습이다_

특정 화면 상태를 클릭하면 그 상태로 진입하는 인바운드 경로들이 표로 펼쳐진다. 홈에서 카드를 눌러 들어온 경로와 푸시 알림으로 직행한 경로가 별도 행으로 분리되고, 측정 기기(Pixel 8, Galaxy S23, Galaxy A54 등)도 섞지 않고 탭으로 골라 본다.

![인바운드 경로 시안. 상품 상세 콘텐츠 상태로 들어오는 경로 8개가 표로 나열되고, 각 줄에 TTI, 앱 메모리, CPU, 디스크, Jank 값이 있다. 위쪽에서 Pixel 8, Galaxy S23, Galaxy A54 중 측정 기기를 고르고, 아래에는 자원 변화 그래프와 기기 성능 정보가 있다](/assets/img/android-apm/2-inbound-trace.png){: w="1920" h="1440" }
_인바운드 경로와 기기별 트레이스. 마지막 줄(R08)은 수집된 기록이 없어 0이 아니라 "미측정"으로 표시된다_

경로 하나를 고르면 상세 시계열 뷰로 넘어간다. 왼쪽에는 화면 레이아웃과 각 UI 영역이 그려진 완료 시점이 매핑되고, 가운데에는 실행 순서대로 함수 호출 막대가 놓인다. 같은 함수가 열 번 호출됐으면 '10회, 평균 3ms'로 뭉개지 않고 막대 열 개를 그대로 그린다. 오른쪽에는 CPU, 앱 메모리, 힙, 디스크 I/O, Jank 시계열이 나란히 놓이며 특정 함수 막대를 클릭하면 모든 자원 그래프에서 동일 시간대가 하이라이트된다. 네트워크 호출에는 첫 바이트 도달 시간(TTFB)이 함께 달린다.

![함수 호출·자원 시계열 시안. 왼쪽에 상품 상세 화면 UI, 가운데에 UI 완성 시점 화살표와 코루틴별 함수 호출 막대, GET /products/42 요청 상세가 있고, 오른쪽에 CPU, 앱 메모리, 힙, 기기 RAM, 디스크 I/O, Jank 그래프가 지표별로 따로 그려져 있다](/assets/img/android-apm/3-call-timeline.png){: w="1920" h="1568" }
_함수 호출과 자원 시계열. "검색 결과 → 상품 상세" 경로 하나를 연 모습이다_

마지막 구성 탐색 탭은 런타임 측정과 별도로 모듈 간 의존성 그래프를 그리고, 개별 모듈을 선택하면 외부 라이브러리와 매니페스트 권한, 리소스, 테스트 구성을 요약해 보여 준다.

![구성 탐색 시안. :app 모듈에서 :feature:product, :core:model, :data 모듈로 implementation 의존성 화살표가 이어지고, 오른쪽 패널에 권한 2개, Android 리소스 326개, 테스트 42개가 요약되어 있다](/assets/img/android-apm/4-config.png){: w="1920" h="1080" }
_구성 탐색. 프로젝트 안의 모듈만 그래프 노드로 그리고, 외부 패키지는 모듈을 눌렀을 때 펼친다_

## 설계 단계에서 먼저 못 박은 데이터 정직성 원칙

기능 목록보다 먼저 설계 문서에 적어 둔 원칙이 하나 있다. 측정 도구가 불확실한 추측값을 정확한 숫자인 것처럼 띄워 주는 순간 그 도구는 아무도 믿지 않게 된다는 점이다.

- 미수집, 미지원, 수집 실패, 이벤트 유실은 `0`으로 채우지 않고 각각의 상태를 구분해 표기한다.
- 특정 함수가 도는 동안 프로세스 전체 메모리가 늘었다고 해서 그 증가분을 해당 함수의 할당량으로 단정하지 않는다. 같은 시각에 다른 스레드도 메모리를 쓴다.
- 아주 짧게 끝난 함수 구간에 자원 폴링 샘플이 하나도 찍히지 않았다면 보간하지 않고 '측정 해상도 밖'으로 남긴다.
- 기기, OS, 빌드 변형, 캐시 조건이 다른 실행 기록을 임의로 평균 내지 않는다.
- 시간축에서 인접해 일어난 두 이벤트를 인과 관계로 단정해 묶지 않는다.

화면 정적 수집도 마찬가지다. 사람이 정답지를 미리 만들어 둔 평가용 프로젝트들에서 코드에 정의된 화면의 99% 이상(코드에 구조가 없는 SDUI 제외)을 찾아내는 것을 목표로 잡았지만, 정답지가 없는 실제 사용자 프로젝트에서 임의로 추산한 발견률 퍼센트를 띄우지는 않을 생각이다. 대신 분석한 입력 범위와 정적으로 끝까지 풀지 못한 미해결 항목 건수를 그대로 보여 주고, 화면 발견 여부와 진입 경로 연결 여부도 별도 지표로 분리해 집계한다.

## 현재 구현 진척과 적용 범위

1편 시점에서 레포에 올라간 실제 코드는 빌드 파이프라인에 플러그인을 꽂는 배선까지다.

- [AGP 9](https://developer.android.com/build/releases/agp-9-0-0-release-notes) 내장 Kotlin 환경에 Gradle 플러그인이 붙어 컴파일러 플러그인을 전달한다.
- K2 컴파일러의 IR 단계에서 플러그인이 동작해 진단 로그를 파일로 출력한다.
- Compose와 Nav3 기반 샘플 앱의 debug 빌드에서 `SampleApp`, `HomeScreen`, `DetailScreen` 심볼이 IR 로그에 찍히는 것까지 확인했다.

지금 레포에서 바로 실행해 볼 수 있는 명령은 아래 두 가지다.

```bash
# 플러그인 설정만 확인한다. 앱을 컴파일하거나 실행하지 않는다
./gradlew -p samples/compose-app :app:apmDoctor

# 일반 debug 빌드에서 IR 진단 결과를 출력한다 (개발용 옵션, 기본은 꺼져 있음)
./gradlew -p samples/compose-app :app:assembleDebug -Papm.irProbe=true
```

아직은 마지막 컴파일 한 번의 스냅샷만 찍는 수준이라 증분 빌드에서는 수정된 파일만 들어오고 Compose가 만든 내부 람다도 섞여 나온다. 정식 화면 수집기, 기기 계측 에이전트, 로컬 수집 서버, 웹 대시보드는 앞으로 하나씩 채워 나가야 하며 현재 확인한 버전 조합도 Kotlin 2.3.21, AGP 9.0.0, Nav3 1.0.1 하나뿐이다.

물론 화면이 서너 개뿐이고 진입 경로가 단순한 소규모 앱이라면 이런 도구를 띄우는 것보다 Android Studio 프로파일러를 직접 붙이는 편이 훨씬 빠르다. 멀티 모듈에 수십 개 화면이 얽혀 있고 딥링크, 알림, 탭 전환 등 진입 경로마다 여러 기기에서 반복 측정해야 하는 규모를 겨냥해 만들고 있다.

## 다음 편

[2편](/posts/android-apm-2-screen-discovery/)에서는 본격적으로 코드에서 화면 목록을 뽑아내는 정적 분석 설계를 다룬다. KSP 대신 컴파일러 플러그인을 고른 이유, FIR과 IR의 선택 기준, 정지 문제 때문에 모든 화면을 다 찾을 수 없는 원리적 한계와 그 안에서 누락을 줄이려고 세운 수집 규칙을 적었다.

## 참고 자료

- [android-apm-tool/android-apm](https://github.com/android-apm-tool/android-apm): 이 시리즈의 레포. 설계 문서는 `docs/` 에 있다
- [Figma: APM 화면 시안 최종안](https://www.figma.com/design/qGdhVOiSGSh9VUAMFfl40h/APM?node-id=132-12445)
- [Android Studio: Profile your app performance](https://developer.android.com/studio/profile)
- [Perfetto 문서](https://perfetto.dev/docs/)
- [Macrobenchmark 개요](https://developer.android.com/topic/performance/benchmarking/macrobenchmark-overview)
- [Firebase Performance Monitoring](https://firebase.google.com/docs/perf-mon)
- [Navigation 3](https://developer.android.com/guide/navigation/navigation-3)
- [Thinking in Compose](https://developer.android.com/develop/ui/compose/mental-model)
- [Configure build variants](https://developer.android.com/build/build-variants)
- [Kotlin: Custom compiler plugins](https://kotlinlang.org/docs/custom-compiler-plugins.html)
- [Android Gradle Plugin 9.0 릴리즈 노트](https://developer.android.com/build/releases/agp-9-0-0-release-notes)
