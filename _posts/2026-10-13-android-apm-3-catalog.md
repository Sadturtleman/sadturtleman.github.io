---
title: "Android APM 만들기 3편: 앱 빌드를 건드리지 않고 화면 목록 뽑아내기"
date: 2026-10-13 22:00:00 +0900
categories: [개발, 안드로이드]
tags: [android, kotlin, gradle, compiler-plugin, compose]
mermaid: true
---

[2편](/posts/android-apm-2-screen-discovery/)에서 설계로만 적어 두었던 화면 수집기를 실제 코드로 구현해 [PR #4](https://github.com/android-apm-tool/android-apm/pull/4)로 머지했다. 설계를 코드로 옮기면서 가장 먼저 부딪힌 건 결과 파일 크기였다. 37개 모듈짜리 실제 앱에 돌려 보니 병합된 화면 카탈로그 JSON 하나가 134,222,027바이트, 약 134MB로 찍혔다. 화면 목록을 확인하려고 연 파일이 에디터를 멈춰 세우는 크기였다.

파일 크기만이 아니었다. 평소 증분 빌드를 느리게 만들거나 캐시를 깨뜨리지 않으면서 프로젝트 전체 코드를 빠짐없이 읽어야 했고, 수집 도중 컴파일이 실패했을 때 반쯤 쓰인 JSON이 남아 대시보드를 속이는 일도 막아야 했다. 이 세 가지를 어떻게 풀었는지, 그리고 37개 모듈 앱에서 뽑힌 숫자를 어디까지 믿을 수 있는지를 기록해 둔다.

## 작업 세 개로 나눈 수집 흐름

<iframe src="/assets/diagrams/2026-10-13-android-apm-3-catalog.html"
        title="앱 컴파일 설정을 빌려 수집용 전체 컴파일을 하고, 모듈 원본을 요약해 보고서를 만들거나 하위 모듈 원본과 병합해 프로젝트 보고서를 만드는 흐름"
        loading="lazy" width="100%" height="720"
        style="border:1px solid var(--main-border-color); border-radius:6px;"></iframe>

> 잘려 보이면 [전체 화면으로 열기](/assets/diagrams/2026-10-13-android-apm-3-catalog.html).
{: .prompt-tip }

Gradle 태스크는 역할별로 세 단계다. `apmCompileDebugCatalog`가 수집 전용 컴파일을 돌리고, `apmCollectDebugCatalog`가 그 결과를 모듈 단위 카탈로그 JSON으로 뽑아낸 뒤, `apmMergeDebugCatalog`가 앱이 의존하는 하위 모듈들의 카탈로그를 모아 하나로 합친다. 사용하는 쪽에서는 마지막 병합 태스크 하나만 실행하면 된다.

```bash
./gradlew :app:apmMergeDebugCatalog
# → app/build/reports/android-apm/catalog/debug/project-catalog.json
```

## 평소 증분 빌드를 건드리지 않고 전체 소스 읽기

2편 말미에서 증분 컴파일 스냅샷은 화면 목록으로 쓸 수 없다고 적었는데, 직접 붙여 보니 이유가 더 명확해졌다. 컴파일러 플러그인은 컴파일러가 이번 실행에 넘겨준 파일만 본다. 평소 개발 빌드는 지난 빌드 이후 바뀐 파일만 다시 컴파일하는 증분 방식이라, 마지막 컴파일 결과만 저장하면 방금 고친 파일 하나짜리 화면 목록이 튀어나온다. 삭제된 화면이 이전 목록에 유령처럼 남아 있는지도 가려낼 길이 없다.

그래서 앱의 기본 컴파일 태스크는 그대로 두고 수집 전용 컴파일 태스크를 별도로 등록했다. 원래 Kotlin 컴파일 태스크에서 소스, 의존성, 컴파일러 옵션, 다른 플러그인 클래스패스를 그대로 빌려 오되 이 태스크에서만 증분 컴파일을 끈다. 출력 디렉터리도 따로 분리해 평소 빌드 설정과 캐시에는 손대지 않는다. [CatalogTasks.kt](https://github.com/android-apm-tool/android-apm/blob/1cd3dd2981f7f52e3eb0e3f2736c07437e7cb66f/apm-gradle-plugin/src/main/kotlin/dev/androidapm/gradle/CatalogTasks.kt)에서 핵심 설정만 추리면 아래와 같다.

```kotlin
val original = project.tasks.findByName("compileDebugKotlin") as KotlinJvmCompile
val collector = factory.registerKotlinJvmCompileTask("apmCompileDebugCatalog", original.compilerOptions)
collector.configure { task ->
    task.source(original.sources)                       // KSP 같은 코드 생성 결과도 함께 따라온다
    task.libraries.from(original.libraries)
    task.friendPaths.from(original.friendPaths)         // internal 선언을 볼 수 있게
    task.pluginClasspath.from(original.pluginClasspath, compiler)
    task.destinationDirectory.set(layout.buildDirectory.dir("intermediates/android-apm/debug/classes"))
    (task as KotlinCompile).incremental = false         // 이 작업에서만 증분을 끈다
    task.compilerOptions.freeCompilerArgs.set(original.compilerOptions.freeCompilerArgs.map { args ->
        // Compose 컴파일러 플러그인보다 먼저 실행해야 람다와 슬롯이 원래 모양으로 남아 있다
        args + "-Xcompiler-plugin-order=dev.androidapm.compiler>androidx.compose.compiler.plugins.kotlin"
    })
}
```

마지막 줄의 `-Xcompiler-plugin-order`가 2편에서 우려했던 lowering 순서 문제의 해법이었다. Compose 컴파일러 플러그인도 같은 IR 단계에서 트리를 변형하기 때문에, 그 뒤에 들어가면 `entry<Home> { HomeScreen() }`의 람다가 이미 다른 형태로 바뀌어 있다. 실행 순서를 명시해 Compose가 손대기 전의 원본 IR을 먼저 읽도록 고정했다.

물론 수집 태스크가 돌 때는 모듈 전체를 처음부터 컴파일하는 비용을 치른다. 대신 평소 `assembleDebug` 같은 개발 빌드에는 끼어들지 않고, 화면 목록이 필요할 때만 명시적으로 호출하는 구조라 감수할 만하다고 판단했다. 입력 소스가 바뀌지 않았다면 두 번째 실행부터는 Gradle이 `UP-TO-DATE`로 건너뛰므로 추가 비용도 거의 없다.

결과 파일에 수집 범위를 어떻게 표기할지도 엄밀하게 나눴다. 카탈로그의 `collectionStatus`에는 `COMPLETE_FOR_DECLARED_INPUTS` 값 하나만 들어간다. 지정된 컴파일 입력을 끝까지 훑었다는 뜻이지, 앱의 모든 화면을 100% 찾아냈다는 선언이 아니다(정적 분석의 원리상 한계는 2편에서 다뤘다). 호출 연결이 끝까지 풀렸는지는 `resolutionStatus` 필드에 `RESOLVED`와 `PARTIAL`로 분리해 적는다.

## 134MB짜리 원본과 343KB짜리 보고서 분리하기

첫 버전은 수집한 모든 중간 사실을 JSON 파일 하나에 몰아넣었다. 함수, 변수, 호출 그래프, 분기 조건, DI 선언까지 전부 담았다. 모듈 간 연결을 풀려면 이 근거들이 다 있어야 한다. A 모듈의 등록 코드가 B 모듈의 보조 함수를 부르고, 그 안에서 C 모듈의 화면 Composable을 그리는 식이기 때문이다.

문제는 그렇게 합친 37개 모듈 결과가 134,222,027바이트(약 134MB)였다는 점이다. 사람이 열어 볼 수도 없고 대시보드가 매번 파싱하기에도 무거웠다.

결국 출력 파일을 용도에 따라 둘로 쪼갰다.

| 파일 | 담는 것 | 누가 읽나 |
|---|---|---|
| 내부 원본 (v1) | 함수, 값, 호출, 조건, DI 선언 등 수집한 사실 전부 | 병합 작업만 |
| 공개 보고서 (v2) | 화면 후보, 등록과 진입점 연결, 참조한 Composable, 소스 위치, 진단 | 사람과 대시보드 |

병합 태스크는 항상 v1 내부 원본만 입력으로 읽는다. v2 공개 보고서는 원본에서 뽑아낸 요약본일 뿐 다시 병합 입력으로 들어가지 않는다. 보고서 포맷을 다이어트하다가 다음 병합에 필요한 연결 근거까지 날려 버리는 실수를 구조적으로 막기 위해서다. 보고서에서는 Composable 정의를 한 번만 기록한 뒤 ID 참조로 바꾸고, 소스 위치도 상대 경로와 줄 번호만 남겼다. 같은 37개 모듈 결과가 343,633바이트로 줄었다. 감소율로 따지면 99.744%다.

화면 두 개짜리 샘플 앱에서도 원본은 77,813바이트, 공개 보고서는 4,249바이트가 나온다. 보고서에서 `Home` 등록 항목 하나만 떼어 보면 이런 형태다.

```json
{
  "id": "28f07b56f8086ca6d351e065eb773d7c:93418775a86c8f5072cc3ad68070c65a:REGISTRATION:44136fa355b3678a",
  "source": { "path": "app/src/main/kotlin/dev/androidapm/sample/MainActivity.kt", "line": 34 },
  "providerId": "28f07b56f8086ca6d351e065eb773d7c",
  "context": "REGISTRATION",
  "classification": "NAV3_DESTINATION_CONTENT",
  "resolution": "RESOLVED",
  "keyCandidates": [{ "kind": "TYPE", "type": "dev.androidapm.sample.Home" }],
  "contentCalls": ["dev.androidapm.sample.HomeScreen"],
  "composableIds": ["f4dfc890dd310f7323c5971166cf252c", "3092daf6fba46d55f1558a6075b42a2c"]
}
```

`MainActivity.kt` 34번째 줄에 `Home` 타입 키로 등록된 항목이 있고, 내부에서 `HomeScreen`을 호출한다. `composableIds`에 적힌 해시 두 개는 하단 `composables` 테이블에서 각각 `HomeScreen`과 그 안의 `BasicText`로 매핑된다.

여기서 `contentCalls`의 첫 번째 함수를 곧장 화면 이름으로 확정하지는 않았다. 실제 프로젝트에서는 등록 람다가 `AppScaffold { HomeScreen() }`처럼 공통 레이아웃 래퍼부터 부르는 일이 흔해서, 첫 호출을 화면 이름으로 잡으면 앱의 모든 화면이 `AppScaffold`가 되어 버린다. 일단은 `NAV3_DESTINATION_CONTENT`(목적지에 등록된 콘텐츠 경계)로만 기록해 두고, 그 안의 어떤 함수를 대표 화면으로 볼지는 다음 단계의 분류기로 넘겼다.

## 실패 시 원자적 교체와 결정론적 캐시

수집용 컴파일도 결국 사용자 소스를 컴파일하는 작업이라 문법 오류 등으로 언제든 깨질 수 있다. 이때 쓰다 만 JSON 파일이 남으면 대시보드가 이를 정상 출력으로 읽고 화면 절반이 삭제됐다고 오판할 위험이 있었다.

그래서 두 가지 안전장치를 뒀다. 컴파일 태스크가 성공해야만 카탈로그 생성 태스크가 돌고, 파일을 쓸 때는 같은 폴더의 임시 파일에 끝까지 다 기록한 뒤 한 번에 교체(atomic move)한다.

```kotlin
private fun writeCatalog(output: File, catalog: Record, pretty: Boolean = false) {
    // 읽는 쪽이 반만 쓰인 결과를 보지 않도록 원자적으로 교체한다
    output.parentFile.mkdirs()
    val temporary = Files.createTempFile(output.parentFile.toPath(), "catalog-", ".json")
    try {
        Files.newBufferedWriter(temporary, Charsets.UTF_8).use { Json.write(catalog, it, pretty); it.append('\n') }
        try { Files.move(temporary, output.toPath(), ATOMIC_MOVE, REPLACE_EXISTING) }
        catch (_: AtomicMoveNotSupportedException) { Files.move(temporary, output.toPath(), REPLACE_EXISTING) }
    } finally { Files.deleteIfExists(temporary) }
}
```

임시 파일을 대상 파일과 같은 디렉터리에 두는 이유는 [`Files.move`](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/nio/file/Files.html)의 `ATOMIC_MOVE`가 파티션이나 디스크를 넘어갈 때 지원되지 않는 경우가 많기 때문이다. 만에 하나 파일 시스템이 원자적 이동을 거부하면 일반 덮어쓰기로 폴백한다. 컴파일이 실패하면 직전에 성공했던 보고서가 디스크에 그대로 남는데, 레포 문서에는 태스크가 실패했을 때 남아 있는 파일을 최신 결과로 읽지 말라는 주의사항을 명시해 뒀다.

[Gradle 빌드 캐시](https://docs.gradle.org/current/userguide/build_cache.html)를 제대로 태우기 위해 출력의 결정론성(determinism)도 맞췄다. 생성 시각이나 머신별 절대 경로를 모두 빼고 정렬 순서를 고정해, 입력이 같으면 바이트 단위로 똑같은 JSON이 나오게 했다. 샘플 앱에서 연속으로 두 번 실행하면 세 태스크 모두 `UP-TO-DATE`가 뜨며 0.6초 만에 끝난다. 37개 모듈 앱에서도 두 번째 실행에서는 카탈로그 관련 태스크 75개가 전부 `UP-TO-DATE`로 넘어갔고 출력 JSON의 SHA-256 해시도 일치했다. 반대로 소스 파일을 삭제해 등록이 0개가 된 모듈은 이전 파일을 남겨 두지 않고 빈 카탈로그로 새로 덮어써서 지워진 화면이 남지 않게 처리했다.

## 37개 모듈 실앱에 돌려 본 숫자

화면 두 개짜리 샘플 앱만으로는 검증이 부족해, 따로 개발 중인 룰업 앱에 로컬로 물려 봤다. 앱 본체 코드나 설정은 건드리지 않고, 검증 스크립트가 빌드 파일에 플러그인을 임시 주입했다가 측정이 끝나면 원래 바이트로 복원하는 방식으로 돌렸다.

| 항목 | 결과 |
|---|---|
| 모듈 / Kotlin 소스 파일 | 37 / 687 |
| 수집한 Composable 선언 | 690 |
| 보고서가 참조한 함수 | 759 (외부 라이브러리 포함) |
| Nav3 등록 / 경로 후보 | 1 / 48 |
| UI 진입점 / 화면 전환 컨테이너 | 1 / 1 |
| 연결 상태 | `PARTIAL` |
| 진단 | 96개 (분석 한도 89, 동적 후보 2, 콘텐츠 흐름 미해결 4, 외부 슬롯 미해결 1) |

표에서 눈에 띄는 숫자 세 개는 맥락을 같이 봐야 한다.

첫째로 Nav3 등록은 1개인데 경로 후보는 48개다. 이 앱이 `entry` 등록을 딱 한 군데서만 하고, 내부에서 경로 테이블을 조회해 화면 Composable을 분기하는 구조를 쓰고 있기 때문이다. 구조를 단순화하면 아래와 같다.

```kotlin
// 설명용으로 단순화한 모양이다. 실제 앱 코드가 아니다.
class Route(val path: String, val render: @Composable () -> Unit)

val routes = listOf(
    Route("home") { HomeScreen() },
    Route("settings") { SettingsScreen() },
    // ... 이런 줄이 48개
)

entryProvider {
    entry<GenericNavKey> { key -> routes.first { it.path == key.path }.render() }
}
```

```mermaid
flowchart LR
    A["등록 1개"] --> B["경로 테이블"]
    B --> C["home 화면"]
    B --> D["settings 화면"]
    B --> E["... 48개"]
```

등록 호출 자체만 세면 1개지만, 경로 리스트의 `render` 람다 전달을 끝까지 추적해 후보 48개를 건져 올렸다. 2편에서 설계했던 콘텐츠 전달 추적 규칙이 의도대로 작동한 대목이다. 다만 런타임에 넘어오는 `key.path` 문자열에 따라 어느 항목이 선택되는지까지는 정적으로 확정할 수 없으므로 후보 48개는 모두 `UNCLASSIFIED`로 남고, 전체 연결 상태 역시 `PARTIAL`로 기록된다.

둘째로 진단 96건 중 89건이 분석 한도 도달(`ANALYSIS_LIMIT_REACHED`)이다. 재귀나 깊은 호출 그래프에서 무한 루프에 빠지지 않도록 함수 흐름 깊이 40, 순회 단계 5,000, 표현식 깊이 24라는 상한을 걸어 두었다. 상한에 걸려 추적을 멈춘 지점은 조용히 버리지 않고 소스 파일 위치와 함께 진단에 남겨 둔다. 이 위치를 보고 상한 숫자를 늘릴지, 자주 쓰이는 코드 패턴을 전용 규칙으로 더 지원할지 결정할 수 있다.

셋째는 경로 후보 48개라는 숫자의 해석이다. 이 앱의 Figma 최종 디자인 파일에는 최상위 프레임이 124장 있다. 무턱대고 `48 / 124 = 39%`로 발견률을 계산하면 틀린다. 디자인 프레임 124장 안에는 하나의 라우트 안에서 상태만 바뀌는 온보딩 3단계, 상세 화면 내부 탭, 빈 화면 상태, 바텀시트와 다이얼로그, 웹뷰, 심지어 코드에 존재하지 않는 스토어 스크린샷까지 섞여 있기 때문이다.

1편에서 세운 '화면 정의 발견률 99%' 목표를 제대로 재려면 무엇을 화면 1개로 셀지 기준부터 맞춰야 한다. 기본 화면, 탭, 시트와 다이얼로그, 화면 내부 상태, 코드 외 산출물로 먼저 분류해 사람이 검수한 정답지(Ground Truth)를 구축한 뒤 수집 결과와 대조할 예정이다. 지금은 분류기도 정답지도 만들기 전이라 48이라는 숫자를 '코드에서 추적된 경로 후보 수'로만 읽고 있다.

## 다음 편

현재 카탈로그는 화면 후보가 어디에 등록돼 있는지까지는 뽑아 주지만, 그 람다 안의 함수들 중 어느 것이 실제 화면이고 어느 것이 공통 틀(`AppScaffold`)이나 하위 부품인지까지는 가려내지 못한다. 다음 편에서는 이 화면 분류 규칙을 세우고, 룰업 디자인 124장을 전수 분류해 정답 목록을 만든 뒤 실제 발견률 숫자를 처음으로 계산해 볼 생각이다.

## 참고 자료

- [android-apm-tool/android-apm](https://github.com/android-apm-tool/android-apm): 이 시리즈의 레포
- [PR #4: Nav3 카탈로그 수집과 병합, 읽기용 JSON v2 구현](https://github.com/android-apm-tool/android-apm/pull/4)
- [설계 문서: 정적 UI 카탈로그, 읽기용 JSON v2](https://github.com/android-apm-tool/android-apm/blob/1cd3dd2981f7f52e3eb0e3f2736c07437e7cb66f/docs/08-catalog-v1.md)
- [설계 문서: 카탈로그 구현 결정과 검증](https://github.com/android-apm-tool/android-apm/blob/1cd3dd2981f7f52e3eb0e3f2736c07437e7cb66f/docs/09-catalog-decisions-and-validation.md)
- [Kotlin: Compilation and caches in the Kotlin Gradle plugin](https://kotlinlang.org/docs/gradle-compilation-and-caches.html)
- [Gradle: Incremental build](https://docs.gradle.org/current/userguide/incremental_build.html)
- [Gradle: Build cache](https://docs.gradle.org/current/userguide/build_cache.html)
- [Java SE 17: Files.move와 ATOMIC_MOVE](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/nio/file/Files.html)
- [Navigation 3](https://developer.android.com/guide/navigation/navigation-3)
