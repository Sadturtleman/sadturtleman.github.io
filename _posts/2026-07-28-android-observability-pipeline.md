---
title: "로그 출구가 셋이면 아무도 못 찾는다: 안드로이드 관측 파이프라인 합치기"
date: 2026-07-28 18:00:00 +0900
categories: [개발, 안드로이드]
tags: [android, observability, logging, kotlin, ddd]
---

[RuleUp-ASM/Android](https://github.com/RuleUp-ASM/Android)에는 한동안 `Timber`, `AnalyticsLogger`, `CrashReporter` 세 개의 로그 출구가 각자 따로 돌고 있었다. 필터링 조건도 포맷도 제각각이라 원하는 로그가 안 보이면 애초에 호출부가 빠진 건지, 레벨 필터에 막힌 건지, 현재 빌드 변형에 배선이 누락된 건지, 백엔드 전송이 실패한 건지 네 가지 의심 지점을 출구 세 곳마다 따로 뒤져야 했다. 그러다 보니 원인을 찾는 대신 임시 `Log.d` 한 줄을 더 넣는 악순환이 반복됐고, 정작 필요한 화면 전환이나 프레임 드랍 같은 성능 지표는 수집 경로조차 없었다.

이 세 갈래 출구를 단일 관측 파이프라인으로 합치면서([PR #159](https://github.com/RuleUp-ASM/Android/pull/159)) 가장 공들인 부분들과, 에뮬레이터에 직접 올려 보고서야 터진 런타임 버그, 그리고 초안에서 과감히 걷어낸 추상화들을 기록해 둔다.

## 페이로드 할당 전에 게이트부터 태우기

먼저 흩어져 있던 호출 진입점을 진단 텍스트와 구조화 페이로드 두 형태로 통일했다.

```kotlin
// 진단 텍스트
observability.log(Severity.WARN, tag = "HttpClient") { "재시도 $attempt 회차 실패" }

// 구조화 페이로드 (비즈니스·성능 채널)
observability.log(Channel.BUSINESS) {
    BusinessPayload.ScreenView(screen = screen, referrer = referrer)
}
```

통합 파사드를 설계할 때 가장 먼저 피하려 한 구조는 완성된 페이로드 객체를 인자로 넘겨받은 뒤 내부에서 활성화 여부를 검사하는 형태였다.

```kotlin
// 이렇게 하면 버려질 이벤트도 비용을 다 치른다
fun log(payload: ObsPayload) {
    if (!policy.isEnabled(payload.channel, payload.severity, payload.tag)) return
    sink.emit(...)
}
```

이렇게 짜면 필터에 걸려 버려질 이벤트도 호출 시점에 문자열 보간, 데이터 클래스 인스턴스화, 속성 맵 생성을 전부 마친 뒤가 된다. 스크롤 중 쏟아지는 사용자 액션이나 매 프레임 콜백에서 올라오는 성능 이벤트처럼 초당 수십 번 호출되는 경로에서는 이 불필요한 할당이 그대로 GC 부담으로 쌓인다.

그래서 페이로드 생성부를 람다로 지연시키고 `log` 함수를 `inline`으로 선언했다.

```kotlin
inline fun log(
    channel: Channel,
    severity: Severity = Severity.INFO,
    tag: String? = null,
    payload: () -> ObsPayload,
) {
    if (!policy.isEnabled(channel, severity, tag)) return
    val built = payload()
    checkGateConsistency(channel, severity, tag, built)
    logInternal(built)
}
```

[Kotlin `inline` 함수](https://kotlinlang.org/docs/inline-functions.html) 덕분에 람다 객체 자체도 힙에 할당되지 않는다. 게이트에서 탈락하면 `isEnabled` 불리언 검사 한 번과 `return`으로 즉시 끝난다.

다만 게이트 판정용 인자(`channel`, `severity`, `tag`)를 람다 바깥에서 먼저 받다 보니, 개발자가 실수로 게이트 인자와 람다 내부 페이로드의 채널과 심각도를 서로 다르게 적을 여지가 생겼다. 게이트는 A 채널 기준으로 통과시켰는데 실제 기록은 B 채널로 남으면 추적성이 다시 깨진다. 이를 막으려고 개발과 QA 빌드에서만 도는 정합성 검사를 넣었다(인라이닝된 호출부에서 모듈의 `internal` 함수를 부를 수 있도록 `@PublishedApi`를 붙였다).

```kotlin
@PublishedApi
internal fun checkGateConsistency(channel: Channel, severity: Severity, tag: String?, payload: ObsPayload) {
    if (profile == BuildProfile.PRODUCTION) return
    require(payload.channel == channel && payload.severity == severity && payload.tag == tag) {
        "게이트는 $channel/$severity/$tag 로 판단했는데 페이로드는 " +
            "${payload.channel}/${payload.severity}/${payload.tag} 다."
    }
}
```

## 채널별 독립 하한선(floor)과 예외 격리 위치

<iframe src="/assets/diagrams/2026-07-28-android-observability-pipeline.html"
        title="관측 파이프라인 흐름 다이어그램"
        loading="lazy" width="100%" height="620"
        style="border:1px solid var(--main-border-color); border-radius:6px;"></iframe>

> 잘려 보이면 [전체 화면으로 열기](/assets/diagrams/2026-07-28-android-observability-pipeline.html).
{: .prompt-tip }

도메인 레이어가 아는 출구는 `Sink` 인터페이스 하나뿐이고, 여러 백엔드로 이벤트를 복제해 흘려보내는 일은 합성 싱크 배선이 맡는다.

정책 게이트를 짜다가 아찔했던 지점은 프로덕션 로그 레벨 하한(floor)이었다. 운영 환경에서 노이즈를 줄이려고 기본 로그 하한을 `WARN`으로 올리는 일이 흔한데, 만약 모든 채널이 단일 floor를 공유하면 사고가 난다. 화면 조회(`ScreenView`) 같은 비즈니스 이벤트나 렌더링 지연 같은 성능 지표는 오류 개념이 없어 기본 심각도가 `INFO`다. 진단 로그를 줄이려고 `WARN`을 거는 순간 애널리틱스와 성능 대시보드 수집이 통째로 멈춰 버린다.

그래서 최소 레벨 하한을 채널마다 독립적으로 분리하고, 설정에 명시되지 않은 신규 채널은 차단 대신 `Severity.VERBOSE`(제한 없음)로 열리도록 기본값을 잡았다.

```kotlin
override fun isEnabled(channel: Channel, severity: Severity, tag: String?): Boolean {
    val config = snapshot.get()   // 불변 스냅샷을 지역변수로 한 번만 읽는다
    if (channel in config.disabledChannels) return false
    val floor = tag?.let { config.tagOverrides[it] }
        ?: config.channelFloors[channel]
        ?: Severity.VERBOSE
    return severity atLeast floor
}
```

`AtomicReference`로 들고 있는 불변 설정 스냅샷을 함수 시작 시 지역변수에 딱 한 번만 읽어 오는 것도 동시성 버그를 막기 위해서다. 한 번의 판정 안에서 `snapshot.get()`을 여러 번 호출하면 그사이에 원격 설정이 교체됐을 때 실제로는 존재한 적 없는 반반짜리 설정 조합으로 판정이 날 수 있다.

`try/catch` 예외 격리 위치도 도메인 파사드가 아닌 하위 합성 싱크(`CompositeSink`)에만 뒀다. `Sink.emit`은 기본적으로 논블로킹 호출이라 네트워크 타임아웃이나 쿼터 초과 같은 실제 전송 실패는 백그라운드 워커에서 비동기로 터지며 파사드까지 올라오지도 않는다. 파사드에 `try/catch`를 씌워 봐야 실효성 없이 도메인만 지저분해지므로, 실제 자식 싱크들을 순회하며 호출하는 지점에서 개별 싱크의 동기 예외를 격리했다.

```kotlin
private inline fun forEachChild(action: (Sink) -> Unit) {
    var failure: Throwable? = null
    for (index in children.indices) {
        try { action(children[index]) }
        catch (t: Throwable) {
            if (t is CancellationException) throw t   // 코루틴 취소는 흐름 제어다
            if (t is VirtualMachineError) throw t     // OOM 을 삼키면 안 된다
            report(children[index], t)
            if (failure == null) failure = t
        }
    }
    // 프로덕션은 삼키고, DEV/QA 는 다시 던져 계약 위반을 즉시 드러낸다
    if (profile != BuildProfile.PRODUCTION) failure?.let { throw it }
}
```

코루틴 취소 신호인 `CancellationException`과 치명적 런타임 오류인 `VirtualMachineError`는 삼키면 상위 코루틴 취소 전파와 OOM 처리가 망가지므로 즉시 그대로 다시 던진다.

## 단위 테스트만으로는 못 잡고 에뮬레이터에서 터진 두 가지

컴파일과 단위 테스트를 모두 통과한 뒤 에뮬레이터에 앱을 올렸을 때 예상치 못한 버그 두 개가 바로 터졌다.

하나는 5초 단위로 프레임 소요 시간을 모아 p95를 내던 jank 측정 창의 길이가 214초로 찍힌 현상이었다. 프레임 콜백은 화면에 변경이 생겨 다시 그려질 때만 호출된다는 점을 간과했다. 사용자가 정지된 화면을 가만히 읽고 있는 동안에는 콜백이 아예 오지 않다가, 몇 분 뒤 다시 스크롤하는 순간 이전 측정 창이 끊기지 않고 그대로 이어져 창 길이가 214초로 부풀어 올랐다. 직전 프레임과의 간격이 1초 넘게 벌어지면 기존 창을 닫고 새 창을 열도록 수정해, 안드로이드 Vitals의 [700ms 이상 frozen frame](https://developer.android.com/topic/performance/vitals/render) 집계 기준이 왜곡되지 않게 고쳤다.

다른 하나는 앱을 실행하자마자 `lateinit property observability has not been initialized` 크래시로 죽은 사고였다. `MainActivity.onCreate`에서 진입 딥링크를 파싱하며 진단 로그를 한 줄 남겼는데, 그 코드가 `super.onCreate()`보다 윗줄에 있었다. Hilt의 필드 주입은 `super.onCreate()` 내부에서 일어나므로 주입 전 프로퍼티에 접근한 셈이었다. 앱을 죽이지 말아야 할 관측 코드가 앱 시작을 막아 버린 사례라, 호출 순서를 바로잡고 실기기 기동 확인을 필수 절차로 넣었다.

## 초안에서 만들었다가 직접 지운 다섯 가지 추상화

이번 작업에서 코드를 새로 짠 시간 못지않게 초기 설계안에 넣었던 컴포넌트들을 덜어내는 데 많은 시간을 썼다. 초안에 있던 `Decision`(수용/억제/폐기 3단계 판정), `EventSchema`(런타임 스키마 검증기), `Sanitizer`(개인정보 자동 마스킹), `DedupSink`(중복 이벤트 제거), `EventId`/`SessionId`를 구현 도중 전부 삭제했다.

직접 붙여 보니 각각 불필요하거나 오히려 해가 됐다. `EventSchema`는 sealed class 페이로드 생성자의 타입 시그니처가 이미 컴파일 타임에 보장하는 제약을 런타임에 중복 검사하고 있었고, `Decision`의 수용과 억제는 실제 동작이 똑같아 이름만 나뉜 분기였다. `DedupSink`는 실제로 두 번 발생한 의미 있는 중복 클릭이나 재시도까지 하나로 합쳐 버려 분석 정보를 훼손했다.

가장 위험했던 건 `Sanitizer`였다. 속성 키 이름에 위치 정보 약자인 `lat`이 포함되면 자동으로 마스킹해 지우는 규칙을 넣었는데, 막상 돌려 보니 `latency`, `p95_latency`, `platform`, `latest`, `translate` 필드가 아무 경고 없이 전부 날아갔다. 관측 파이프라인이 정작 핵심 관측 지표를 조용히 지우고 있었던 셈이다. 당장 명확한 소비자가 없는 범용 추상화는 미리 넣지 않는다는 기준을 다시 확인했고, 남은 Firebase 실서버 전송 검증과 인스펙터 모듈 테스트는 후속 작업으로 이어서 진행할 예정이다.

## 참고 자료

- [Inline functions](https://kotlinlang.org/docs/inline-functions.html)
- [Slow rendering](https://developer.android.com/topic/performance/vitals/render) : slow frame과 frozen frame 기준
- [JankStats Library](https://developer.android.com/topic/performance/jankstats)
- [Multibindings](https://dagger.dev/dev-guide/multibindings) : `@IntoSet` 으로 싱크 체인 조립
- [Customize your Crashlytics crash reports](https://firebase.google.com/docs/crashlytics/customize-crash-reports?platform=android) : `recordException` 으로 비치명적 예외 기록
- 관련 PR: [RuleUp-ASM/Android#159](https://github.com/RuleUp-ASM/Android/pull/159)
