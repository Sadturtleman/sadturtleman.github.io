---
title: "모듈을 나눴는데 왜 같이 다시 빌드되나"
date: 2026-09-07 14:10:00 +0900
categories: [개발, 안드로이드]
tags: [android, architecture, gradle, modularization, kmp]
mermaid: true
---

[Now in Android](https://github.com/android/nowinandroid)와 [안드로이드 권장 아키텍처 가이드](https://developer.android.com/topic/architecture)를 참고해 샘플 앱([Sadturtleman/EveryMuseum](https://github.com/Sadturtleman/EveryMuseum))을 `home`, `search`, `detail`, `store` 네 개의 feature 멀티 모듈로 쪼갰을 때는 내가 건드린 화면 모듈만 다시 빌드될 줄 알았다. 막상 상세 화면 파일 하나를 고치고 빌드를 돌리니 아무 상관없는 홈 모듈까지 줄줄이 다시 컴파일됐다.

모듈만 잘게 나눴을 뿐 의존 방향을 자주 바뀌는 구현체에 걸어 둔 탓이었다. 멀티 모듈 구성을 손보면서 두 군데의 의존 대상을 바꿨다. 화면 간 이동에서는 상대 화면 모듈 대신 라우트 정의 모듈을 바라보게 했고, 공통 계측 모듈에서는 안드로이드 프레임워크 API를 포트 인터페이스로 분리했다.

## 첫 번째 문제: 상세 화면으로 이동하려고 상세 모듈 전체를 참조하다

기능별로 모듈을 나누자마자 부딪힌 질문은 '홈 화면에서 상세 화면으로 넘어가는 내비게이션 코드를 어디에 둘 것인가'였다. 처음에는 가장 단순하게 홈의 presentation 모듈이 상세의 presentation 모듈을 직접 의존하게 연결했다.

```kotlin
// home/presentation/build.gradle.kts — 흔히 이렇게 된다
implementation(project(":detail:presentation"))   // DetailScreen 을 부르려고
```

동작은 바로 된다. 문제는 홈 모듈이 상세 화면의 공개 시그니처(ABI, 다른 모듈이 컴파일할 때 참조하는 공개 함수와 타입 모양)에 통째로 묶인다는 점이다. 함수 본문 내부만 고칠 때는 ABI가 유지되지만, 상세 화면 쪽에 공개 함수나 파라미터가 하나라도 바뀌면 홈 모듈까지 재컴파일 대상이 된다.

실제로 얼마나 번지는지 확인하려고 직접 의존 상태에서 `:detail:presentation`에 공개 함수 하나를 추가한 뒤 `:home:presentation` 컴파일만 요청해 봤다.

```bash
# :home:presentation 만 빌드 요청했는데
./gradlew :home:presentation:compileDebugKotlin

> Task :detail:presentation:compileDebugKotlin    # 상세 화면이 다시 컴파일되고
> Task :home:presentation:compileDebugKotlin      # 홈까지 따라온다
BUILD SUCCESSFUL in 4s
```

샘플 앱이라 4초에 끝났지만, 다시 돈 `:detail:presentation`은 Compose 컴파일러와 Hilt, KSP 어노테이션 처리가 무겁게 붙어 있는 모듈이다. feature가 수십 개인 실무 프로젝트였다면 가장 빈번하게 수정하는 UI 코드가 바뀔 때마다 옆 모듈들이 연쇄로 다시 도는 구조였다.

## 라우트 주소만 담은 32줄짜리 순수 Kotlin 모듈 분리

홈 화면이 상세 화면으로 이동할 때 진짜로 알아야 하는 정보는 `DetailScreen` Composable 자체가 아니라, `"/detail"`이라는 경로와 `id` 인자를 넘긴다는 규약뿐이다. 그 주소와 인자 타입만 담은 `:detail:navigation` 모듈을 별도로 떼어 냈다.

```kotlin
// detail/navigation/src/.../DetailPage.kt — 이 모듈에 있는 유일한 파일, 32줄
object DetailPage {
    const val PATH = "/detail"

    data class Args(val id: String = "") : Page {
        // 이동할 때: typed 인자 → 문자열 맵
        override fun toRoute(): NavRoute = NavRoute(PATH, mapOf("id" to id))

        companion object {
            // 도착해서: 문자열 맵 → typed 인자 (딥링크의 쿼리 파라미터도 같은 경로로 들어온다)
            fun from(args: Map<String, String>): Args = Args(id = args["id"].orEmpty())
        }
    }
}
```

```kotlin
// detail/navigation/build.gradle.kts — 안드로이드도, Compose도 없다
plugins { alias(libs.plugins.kotlin.jvm) }
dependencies { api(project(":common:navigation")) }
```

안드로이드 플러그인도 Compose 컴파일러도 붙지 않는 순수 JVM Kotlin 모듈이다. 이제 홈 화면 모듈은 상대 feature의 무거운 `presentation` 대신 가벼운 `navigation` 모듈만 참조한다.

```kotlin
// home/presentation/build.gradle.kts
implementation(project(":detail:navigation"))   // 32줄짜리 순수 코틀린 모듈
implementation(project(":search:navigation"))
implementation(project(":store:navigation"))
```

경로 문자열과 실제 `DetailScreen` Composable을 이어 붙이는 조립 코드는 최상위 `:app` 모듈 한 곳으로만 모았다.

```kotlin
// app/src/.../AppRouteRegistry.kt — 새 화면이 생기면 여기 한 줄을 더한다
val appRoutes: List<AppRoute> = listOf(
    AppRoute(path = HomePage.PATH,   render = { HomeScreen(hiltViewModel()) }),
    AppRoute(path = DetailPage.PATH, render = { DetailScreen(hiltViewModel()) }),
    // ...
)
```

<iframe src="/assets/diagrams/2026-09-07-depend-on-what-does-not-change.html"
        title="화면 대신 주소에 의존하도록 바꾼 모듈 구조 다이어그램"
        loading="lazy" width="100%" height="640"
        style="border:1px solid var(--main-border-color); border-radius:6px;"></iframe>

> 잘려 보이면 [전체 화면으로 열기](/assets/diagrams/2026-09-07-depend-on-what-does-not-change.html).
{: .prompt-tip }

분리 후 똑같이 `:detail:presentation` 코드를 수정한 뒤 `:home:presentation`을 빌드해 봤다. 이제 `:detail:presentation`은 홈의 빌드 그래프에 아예 포함되지도 않고 전부 `UP-TO-DATE`로 끝난다.

```bash
./gradlew :home:presentation:compileDebugKotlin

> Task :detail:navigation:compileKotlin UP-TO-DATE
> Task :home:presentation:compileDebugKotlin UP-TO-DATE   # 다시 안 함
BUILD SUCCESSFUL in 4s
```

반대로 `:detail:navigation`에 공개 상수를 추가해 ABI를 바꾸면 그때는 의도대로 홈 모듈도 다시 컴파일된다.

```bash
# DetailPage 에 const val 하나를 추가 (= ABI 변경)
> Task :detail:navigation:compileKotlin
> Task :home:presentation:compileDebugKotlin              # 다시 함
```

물론 라우트 모듈을 분리했다고 재컴파일 자체가 사라진 건 아니다. 재컴파일 방아쇠가 매일 고치는 UI 파일에서 거의 안 바뀌는 라우트 파일로 옮겨 갔고, 라우트 파일 내부 구현만 고칠 때는 Gradle의 [컴파일 회피(Compilation Avoidance)](https://kotlinlang.org/docs/gradle-compilation-and-caches.html)가 하위 모듈 재컴파일을 막아 줄 뿐이다. 실제 레포의 커밋 이력으로 두 모듈의 변경 빈도를 대조해 봤다.

| | `:detail:navigation` | `:detail:presentation` |
|---|---|---|
| 코드량 | 32줄 / 1파일 | 1,017줄 / 6파일 |
| 빌드 성격 | 순수 코틀린(JVM) | Android + Compose + Hilt + KSP |
| 지금까지 바뀐 커밋 수 | 1회 | 5회 (feature를 건드린 모든 커밋) |

feature를 손본 다섯 번의 커밋마다 `:detail:presentation`은 매번 수정됐지만 `:detail:navigation`은 최초 생성 커밋 1회 이후 한 번도 바뀌지 않았다. 나중에 확인해 보니 Google의 Navigation 3 공식 문서([Modularize navigation code](https://developer.android.com/guide/navigation/navigation-3/modularize))에서도 feature마다 라우트 키와 화면 구현 모듈을 분리하고 다른 feature는 라우트 키에만 의존하라고 똑같은 구조를 권하고 있었다.

## 두 번째 문제: 도메인 계측 로직 한가운데 들어간 안드로이드 API

두 번째로 손본 곳은 앱의 화면 로딩 시간을 네 구간(화면 진입 → 데이터 요청 → 렌더링 → 대용량 이미지 로딩)으로 쪼개 재는 `tti`(Time To Interactive) 공통 모듈이었다. 처음 짰을 때는 계측 규칙 코드 안에 안드로이드 의존성이 직접 섞여 있었다.

```kotlin
// 계측 로직 한가운데에 안드로이드가 박혀 있다
val startedAt = SystemClock.elapsedRealtime()   // android.os
dao.insertSpan(...)                             // androidx.room
Log.w(TAG, "기록 실패", e)                        // android.util
```

당장 안드로이드 앱 하나로 돌리는 데는 지장이 없지만, 구간을 언제 열고 언제 완료로 판정할지 같은 순수 규칙까지 `android.os.SystemClock`과 `androidx.room`에 묶여 버렸다. 향후 [Kotlin Multiplatform(KMP)](https://kotlinlang.org/docs/multiplatform-expect-actual.html)으로 공유 범위를 넓히거나 JVM 단위 테스트만 빠르게 돌리려 해도 안드로이드 환경 없이는 컴파일조차 안 되는 구조였다.

그래서 `tti` 모듈을 역할별로 셋으로 쪼갰다.

| 모듈 | 빌드 | 담당 |
|---|---|---|
| `:tti:domain` | 순수 코틀린(JVM) | 무엇을 언제 재는가 |
| `:tti:data` | Android + Room + Hilt | 시각, 저장의 안드로이드 구현 |
| `:tti:presentation` | Android + Compose | 화면에서 구간을 열고 닫는 helper |

`:tti:domain`이 외부 플랫폼에 요구하는 기능은 시계 읽기와 스팬 저장 딱 두 가지뿐이라, 이를 포트 인터페이스 두 개로 추출했다.

```kotlin
// :tti:domain — 안드로이드 import 가 하나도 없다
interface TtiClock {
    fun elapsedMillis(): Long    // 구간 길이를 재는 단조 시각(뒤로 가지 않는 시계)
    fun wallTimeMillis(): Long   // 오래된 기록을 버릴 때만 쓰는 벽시계
}

interface TtiRecordStore {
    suspend fun openSpan(tti: Tti, pageName: String, createdAt: Long, timeline: TtiTimeline, startedAt: Long)
    suspend fun closeSpan(tti: Tti, timeline: TtiTimeline, endedAt: Long)
    suspend fun findAll(): List<TtiRecord>
    suspend fun delete(ttis: List<Tti>)
}
```

실제 `SystemClock`과 Room DB 호출은 `:tti:data` 모듈의 구현체로 밀어 내고 Hilt로 바인딩했다.

```kotlin
// :tti:data — 여기서만 안드로이드를 안다
internal class AndroidTtiClock @Inject constructor() : TtiClock {
    // 벽시계가 아니라 elapsedRealtime 을 쓰는 이유: 사용자가 시각을 바꾸면 측정값이 음수가 된다
    override fun elapsedMillis() = SystemClock.elapsedRealtime()
    override fun wallTimeMillis() = System.currentTimeMillis()
}

@Module @InstallIn(SingletonComponent::class)
internal abstract class TtiDataModule {
    @Binds abstract fun bindClock(impl: AndroidTtiClock): TtiClock
    @Binds abstract fun bindStore(impl: RoomTtiRecordStore): TtiRecordStore
}
```

```mermaid
flowchart TB
    subgraph JVM["순수 코틀린 — 어느 플랫폼에서도 그대로"]
        d[":tti:domain<br/>네 구간 정의 · 기록기"]
        c["TtiClock (포트)"]
        s["TtiRecordStore (포트)"]
        d --> c
        d --> s
    end

    subgraph ANDROID["플랫폼에 묶이는 부분"]
        ac["AndroidTtiClock<br/>SystemClock"]
        rs["RoomTtiRecordStore<br/>Room"]
    end

    ac -.구현.-> c
    rs -.구현.-> s
```

가장 먼저 체감된 이득은 단위 테스트였다. 이전에는 `SystemClock`을 모킹하거나 에뮬레이터를 띄워야 했는데, 시계가 인터페이스로 빠지자 가짜 시계(`FakeTtiClock`)로 시간을 원하는 만큼 흘려보내며 합산 로직을 밀리초 단위로 즉시 검증할 수 있게 됐다.

```kotlin
// 가짜 시계로 구간 길이를 확정적으로 검증한다
val clock = FakeTtiClock()
TtiTimeline.entries.forEachIndexed { i, timeline ->
    recorder.startRecord(timeline, tti, PAGE)
    clock.elapse((i + 1) * 10L)      // 10 · 20 · 30 · 40ms 를 흘려보낸다
    recorder.endRecord(timeline, tti, PAGE)
}
assertEquals(100L, shooter.received.single().totalTimeMillis)
```

에뮬레이터에서 실제로 찍어 본 구간별 로그에서도 병목 위치가 선명하게 갈렸다.

```
TTI: /home   total=7021ms (VIEW_CREATE=138ms | BACKEND=1258ms | VIEW_BINDING=56ms | BIG_PART_LOADING=5569ms)
TTI: /detail total=1292ms (VIEW_CREATE=  7ms | BACKEND= 220ms | VIEW_BINDING= 9ms | BIG_PART_LOADING=1056ms)
```

홈 진입 총 7,021ms 중 API 응답(`BACKEND`)은 1,258ms였고 나머지 5,569ms가 이미지 로딩(`BIG_PART_LOADING`)이었다. 구간을 쪼개 두지 않았다면 막연히 홈 API부터 의심했을 숫자다.

> 주의할 점으로, `kotlin("jvm")` 순수 모듈이 됐다고 해서 곧장 KMP 전환이 끝난 건 아니다. 현재 `:tti:domain` 내부에는 `java.util.UUID`와 `javaClass.simpleName` 같은 JVM 전용 API가 남아 있어서, 실제 `kotlin("multiplatform")`의 `commonMain`으로 옮기려면 이 두 부분을 멀티플랫폼 공통 API로 한 번 더 치환하고 소스셋을 나눠야 한다.
{: .prompt-warning }

물론 전체 모듈이 서너 개뿐이고 풀 빌드가 몇 초 안에 끝나는 작은 프로젝트라면 feature마다 32줄짜리 `navigation` 모듈을 따로 파는 비용이 더 크다. 모듈을 쪼갤 가치가 있는지는 감으로 판단할 것 없이 `./gradlew <모듈>:compileKotlin`의 `UP-TO-DATE` 깨짐 여부와 `git log -- <경로>`의 실제 커밋 변경 빈도 두 가지만 찍어 보면 바로 답이 나온다.

## 참고 자료

- [Guide to app architecture](https://developer.android.com/topic/architecture) : 안드로이드 권장 아키텍처
- [Guide to Android app modularization](https://developer.android.com/topic/modularization) : 모듈화 개요
- [Common modularization patterns](https://developer.android.com/topic/modularization/patterns) : 낮은 결합도와 의존성 역전, 그것이 빌드 시간에 주는 영향
- [Modularize navigation code (Navigation 3)](https://developer.android.com/guide/navigation/navigation-3/modularize) : 라우트 키와 화면을 나누라는 공식 권고
- [Now in Android](https://github.com/android/nowinandroid) 와 [Modularization learning journey](https://github.com/android/nowinandroid/blob/main/docs/ModularizationLearningJourney.md) : 구글의 모듈화 레퍼런스
- [Compilation and caches in the Kotlin Gradle plugin](https://kotlinlang.org/docs/gradle-compilation-and-caches.html) : 증분 컴파일과 컴파일 회피
- [Expected and actual declarations](https://kotlinlang.org/docs/multiplatform-expect-actual.html) : KMP에서 플랫폼별 구현을 붙이는 방법
- 이 글의 코드: [Sadturtleman/EveryMuseum](https://github.com/Sadturtleman/EveryMuseum)
