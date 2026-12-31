---
title: 퍼포먼스 로깅이 필요한 이유와 사용 방법
date: 2026-07-06 12:00:00 +0900
categories: [개발, 안드로이드]
tags: [android, performance, logging, tracing, kotlin]
---

화면 전환이나 업로드가 버벅인다는 얘기를 들었을 때 가장 먼저 손이 가는 건 의심스러운 함수 앞뒤로 시간 측정 로그 한 줄을 찍어 보는 일이다. 당장 내 테스트 기기에서 몇 ms가 걸렸는지는 바로 보이지만, 그 한 줄만으로는 프레임 렌더링이나 GC와 시간축 위에서 어떻게 겹쳤는지, 실제 사용자들의 저사양 기기에서는 얼마나 느린지까지 알 수 없다.

안드로이드 앱에서 성능을 숫자로 남기는 방법은 개발 중 일회성 확인(`measureTimeMillis`, `measureTime`), 병목 원인 분석용 시스템 트레이스(`androidx.tracing`), 배포 후 실사용자 수집(Firebase Performance Monitoring, JankStats) 세 단계로 나뉜다. 막연한 체감을 '온보딩 API가 p90 기준 1.8초 걸린다'처럼 비교 가능한 숫자로 바꾸기 위해 단계별 도구와 적용 기준을 정리해 둔다.

## 감으로 하는 최적화가 자주 빗나가는 이유

계측 없이 성능 문제에 손을 대면 대개 세 군데서 막힌다.

첫째로 개발자의 직감이 실제 병목과 어긋나는 경우가 많다. 이미지 디코딩이 무거울 거라 짐작하고 비트맵 코드를 한참 다듬었는데, 막상 트레이스를 열어 보면 그 직전에 실행된 DB 쿼리가 메인 스레드를 붙잡고 있는 식이다. 전후 측정값이 없으면 고친 뒤에 체감이 나아진 것 같아도 실제 개선인지 기분 탓인지 구분할 길이 없다.

둘째로 개발 환경과 실사용자 환경의 격차다. 개발자는 대개 최신 플래그십 단말과 쾌적한 사내 Wi-Fi에서 앱을 돌려 본다. 반면 실제 사용자는 출시된 지 4년 지난 보급형 기기로 출퇴근길 지하철 LTE 망에서 앱을 켠다. 로컬에서 절대 재현되지 않는 지연은 운영 환경에서 지표를 걷어 봐야만 존재를 알 수 있다.

셋째로 성능 회귀(regression)는 한 번의 커밋으로 티 나게 오지 않는다. 새 기능을 붙일 때마다 콜드 스타트가 50ms씩만 늘어나도 열 번의 릴리스를 거치면 0.5초가 불어난다. 릴리스별로 기준선 지표를 꾸준히 남겨 두어야만 'v1.4 배포부터 시작 시간이 꺾였다'는 사실을 뒤늦지 않게 잡아낼 수 있다.

## 평균 대신 백분위로 볼 핵심 지표들

처음부터 모든 함수에 계측을 걸려다 보면 로그만 넘치고 정작 볼 숫자를 못 챙긴다. 사용자 체감과 직결되는 다섯 가지 경로를 우선순위로 잡는다.

| 지표 | 의미 | 목표 예시 |
|---|---|---|
| 콜드 스타트 | 앱 아이콘 탭 → 첫 화면 표시 | 2초 이내 |
| 화면 전환 (TTID) | 네비게이션 → 화면 그려짐 | 500ms 이내 |
| 네트워크 요청 | API 호출 → 응답 파싱 완료 | 엔드포인트별 p90 |
| 프레임 드랍 (jank) | 16ms를 넘긴 프레임 비율 | 1% 이하 |
| 무거운 작업 | 이미지 처리, DB 마이그레이션 등 | 작업별 소요 시간 |

이 지표들을 집계할 때는 산술 평균보다 백분위(p50, p90, p99)를 봐야 한다. 평균 800ms라는 평범한 숫자 뒤에는 사용자 90%가 300ms에 통과하는 동안 하위 10%는 5초씩 빈 화면을 기다리고 있다는 사실이 숨어 있곤 한다. 앱을 지우거나 이탈하는 사용자는 대개 그 느린 꼬리 구간에서 나온다.

<iframe src="/assets/diagrams/2026-07-06-android-performance-logging.html"
        title="성능 측정 사이클 다이어그램"
        loading="lazy" width="100%" height="620"
        style="border:1px solid var(--main-border-color); border-radius:6px;"></iframe>

> 잘려 보이면 [전체 화면으로 열기](/assets/diagrams/2026-07-06-android-performance-logging.html).
{: .prompt-tip }

## 1단계: 로컬 일회성 확인용 `measureTimeMillis`와 `measureTime`

개발 도중 특정 블록의 소요 시간만 빠르게 찍어 볼 때는 코틀린 표준 라이브러리의 `measureTimeMillis`가 가장 간편하다.

```kotlin
import kotlin.system.measureTimeMillis

val elapsed = measureTimeMillis {
    val user = userRepository.fetchUser()
    val challenges = challengeRepository.fetchChallenges(user.id)
}
Log.d("Perf", "onboarding load: ${elapsed}ms")
```

코루틴 `suspend` 함수를 잴 때도 마찬가지로 벽시계 경과 시간을 확인하는데, 반환 타입을 `Duration` 단위로 명확히 다루고 싶다면 `kotlin.time.measureTime`을 쓰는 편이 깔끔하다.

```kotlin
import kotlin.time.measureTime

val duration = measureTime {
    syncUseCase()   // suspend 함수
}
Log.d("Perf", "sync took $duration")
```

단, 이 방식은 로컬 로그캣에 한 줄 남고 휘발되어 버전 간 추이를 비교할 수 없고, 그대로 커밋하면 운영 코드가 지저분해진다. 로컬에서 가설을 빠르게 확인하고 지우는 용도로만 제한한다.

## 2단계: Perfetto 타임라인에 올리는 `androidx.tracing`

느린 구간은 찾았는데 왜 느린지 스레드 경합이나 렌더링 타이밍까지 파고들어야 할 때는 `androidx.tracing`을 쓴다. 내 함수 구간을 시스템 트레이스 위에 이름 붙은 블록으로 올려 준다.

```kotlin
// build.gradle.kts
dependencies {
    implementation("androidx.tracing:tracing-ktx:1.2.0")
}
```

```kotlin
import androidx.tracing.trace

fun bindChallengeList(items: List<Challenge>) = trace("bindChallengeList") {
    trace("sortItems") {
        items.sortedByDescending { it.createdAt }
    }
    trace("submitToAdapter") {
        adapter.submitList(items)
    }
}
```

이렇게 감싸 둔 뒤 Android Studio 프로파일러에서 System Trace를 뜨거나 [Perfetto UI](https://ui.perfetto.dev)에서 기록 파일을 열면, 프레임 렌더링, GC, 다른 백그라운드 스레드와 나란히 `bindChallengeList` 하위 블록(`sortItems`, `submitToAdapter`)이 시간축 위에 그려진다.

`Trace.beginSection()`과 `endSection()`을 직접 짝지어 부르다 예외 경로에서 닫는 호출을 빼먹으면 트레이스 계층이 꼬이는데, `tracing-ktx`의 `trace` 인라인 람다는 `finally` 블록에서 자동으로 섹션을 닫아 주어 안전하다. 릴리스 빌드에서 트레이싱이 꺼져 있을 때는 오버헤드가 거의 없어 코드에 그대로 남겨 둘 수 있고, 추후 Macrobenchmark의 커스텀 섹션 측정 지점으로 그대로 재활용된다.

## 3단계: 배포 후 실사용자 분포 수집하기

로컬 프로파일링이 끝났다면 실제 배포된 기기들의 분포를 감시할 차례다. 자체 BigQuery 이벤트 파이프라인이 아직 없다면 도입 비용이 낮은 조합은 Firebase Performance Monitoring과 JankStats(`androidx.metrics`)다.

Firebase Performance는 콜드 스타트와 기본 화면 렌더링, HTTP 요청을 자동 수집하고, 아래처럼 중요한 비즈니스 작업에 커스텀 트레이스를 얹을 수 있다.

```kotlin
import com.google.firebase.perf.FirebasePerformance

suspend fun uploadVerificationImage(uri: Uri) {
    val trace = FirebasePerformance.getInstance().newTrace("verification_image_upload")
    trace.start()
    try {
        val compressed = compressImage(uri)
        trace.putMetric("compressed_bytes", compressed.size.toLong())
        api.upload(compressed)
        trace.putAttribute("result", "success")
    } catch (e: Exception) {
        trace.putAttribute("result", "failure")
        throw e
    } finally {
        trace.stop()
    }
}
```

`putMetric`으로 압축 후 바이트 크기 같은 정량 수치를, `putAttribute`로 성공과 실패 여부나 망 종류 같은 필터 속성을 같이 달아 두면 대시보드에서 특정 조건만 발라내 p90 추이를 볼 수 있다. 다만 프로덕션 트레이스는 과도하게 심으면 런타임 오버헤드와 수집 쿼터 비용이 함께 늘어나므로, 앞서 정리한 콜드 스타트와 핵심 API 몇 개부터 기준선을 잡아 나가는 편이 현실적이다.

## 참고 자료

- [Overview of system tracing](https://developer.android.com/topic/performance/tracing) : 시스템 트레이스와 커스텀 이벤트 개요
- [Get started with Performance Monitoring for Android](https://firebase.google.com/docs/perf-mon/get-started-android) : Firebase 자동 수집과 커스텀 트레이스 도입
- [JankStats](https://developer.android.com/topic/performance/jankstats) : 실사용자 기기의 프레임 드랍 측정
