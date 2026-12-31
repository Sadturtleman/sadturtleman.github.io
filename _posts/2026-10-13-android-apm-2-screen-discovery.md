---
title: "Android APM 만들기 2편: 컴파일러 안에서 화면을 찾는 법, 그리고 다 못 찾는 이유"
date: 2026-10-13 20:50:00 +0900
categories: [개발, 안드로이드]
tags: [android, kotlin, compose, gradle, compiler-plugin]
mermaid: true
---

코드베이스에서 `Screen`으로 끝나는 함수를 검색하면 숫자는 금방 나온다. 문제는 그 검색 결과 안에 화면이 아닌 하위 컴포넌트가 섞여 있고, 정작 이름에 `Screen`이 안 붙은 실제 화면은 통째로 빠진다는 데 있다. 어떤 함수가 실제 화면으로 동작하는지는 함수 이름이 아니라 어디에 등록되고 어떤 경로로 호출되는지를 따라가야만 보인다.

[1편](/posts/android-apm-1-why/)에서 android-apm은 앱의 화면 목록부터 먼저 뽑아 놓고 그 위에 실행 측정을 얹는 도구라고 소개했다. 이번 편에서는 왜 텍스트 검색이나 KSP 대신 Kotlin 컴파일러 플러그인을 택했는지, K2 컴파일러의 FIR과 IR 중 왜 IR에서 코드를 읽는지, 그리고 정적 분석이 원리상 모든 화면을 다 찾을 수 없는 이유와 그 한계 안에서 누락을 줄이려고 세운 수집 규칙을 다룬다.

## 화면 목록은 코드 어디에 숨어 있나

레포에 들어 있는 샘플 앱은 화면이 딱 두 개뿐이라 등록 구조를 살펴보기에 적당하다.

```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent { SampleApp() }          // UI 진입점
    }
}

@Composable
fun SampleApp() {
    val backStack = remember { mutableStateListOf<Any>(Home) }
    NavDisplay(
        backStack = backStack,
        onBack = { backStack.removeLastOrNull() },
        entryProvider = entryProvider {
            entry<Home> { HomeScreen(onOpenDetail = { backStack.add(Detail) }) }   // 키 Home → HomeScreen
            entry<Detail> { DetailScreen() }                                       // 키 Detail → DetailScreen
        },
    )
}
```

이 앱에 `Home`과 `Detail` 두 화면이 존재한다는 사실은 프로젝트 어디에도 별도 목록 파일로 적혀 있지 않다. Compose 그리기가 시작되는 UI 진입점(`setContent`)이 `SampleApp`을 부르고, 그 안의 Nav3 등록 함수인 `entry<Home>`이 람다를 받고, 그 람다가 `HomeScreen`을 호출한다는 연쇄를 따라가야 비로소 드러난다. Nav3 라이브러리가 컴파일 타임에 내비게이션 그래프 파일을 따로 뽑아 주지도 않으니 이 호출 관계를 도구가 직접 읽어야 했다.

## 텍스트 검색과 KSP를 버리고 컴파일러 플러그인으로 간 이유

호출 관계를 얻는 후보를 네 가지 놓고 저울질했다.

가장 먼저 앱을 직접 띄워 지나간 화면을 런타임에 기록하는 방식은 실제로 방문한 화면만 남는다. 1편에서 지적했던 '사람이 기억하는 경로만 측정하게 되는 문제'로 되돌아가는 셈이라, 런타임 로그는 사후에 실제 노출 여부를 대조하는 보조 수단으로만 쓰고 기준 목록의 출발점에서는 뺐다.

정규식이나 텍스트로 소스를 훑는 방식은 속도는 빠르지만 코드에 적힌 `entry`가 진짜 Nav3의 등록 함수인지 판별할 수 없다. 동명의 자체 함수일 수도 있고, `import ... as` 별칭을 썼을 수도 있고, 모듈별 래퍼 함수 안으로 숨었을 수도 있다.

어노테이션 처리에 흔히 쓰는 [KSP](https://kotlinlang.org/docs/ksp-overview.html)도 검토했지만 곧바로 막혔다. KSP 공식 문서에 명시돼 있듯 KSP는 클래스와 함수 선언, 타입 시그니처까지만 모델링하고, 함수 본문(body) 안의 표현식에는 접근하지 못한다. 우리가 추적해야 할 `entry<Home> { HomeScreen() }`은 `SampleApp` 함수 본문 안쪽 람다에 들어 있으므로 KSP로는 볼 수 없는 영역이다.

결국 남은 선택지가 Kotlin 컴파일러 플러그인이었다. 컴파일러가 심볼 해석과 타입 추론을 마친 트리를 그대로 넘겨받기 때문에, `entry`가 어느 패키지의 어떤 오버로드인지 정확히 식별하면서 함수 본문과 중첩 람다 내부까지 다 들여다볼 수 있다. 현재 빌드 중인 variant, 코드 생성기가 만든 소스, 실제 클래스패스까지 본래의 앱 컴파일과 똑같은 입력을 공유한다는 이점도 컸다. 더구나 1편에서 계획한 함수 호출 시간 계측은 어차피 바이트코드 생성 직전에 측정 코드를 끼워 넣는 컴파일러 플러그인 작업이라, 화면 수집부터 같은 기반 위에서 시작하는 편이 중복 투자를 줄이는 길이었다.

물론 컴파일러 플러그인 JAR 혼자서는 빌드에 붙지 않는다. 사용자가 `build.gradle.kts`에 플러그인 ID 한 줄만 적으면 대상 variant의 Kotlin 컴파일 태스크에 컴파일러 플러그인과 옵션을 연결해 주는 Gradle 플러그인을 짝으로 함께 구성했다.

## FIR과 IR 중 IR 단계를 고른 이유

[Kotlin 컴파일러 플러그인 공식 문서](https://kotlinlang.org/docs/custom-compiler-plugins.html)는 컴파일 파이프라인을 파싱, 분석과 해석, IR 생성, IR lowering(바이트코드 생성 직전 람다나 인라인 함수 등을 단순한 형태로 풀어내는 단계), 코드 생성 다섯 단계로 설명한다. 플러그인이 개입할 수 있는 지점은 크게 앞단(FIR)과 뒷단(IR) 두 곳이다.

앞단인 FIR은 [K2 컴파일러](https://kotlinlang.org/docs/k2-compiler-migration-guide.html)에서 새로 도입된 프런트엔드 자료 구조다. 이름 해석, 오버로드 결정, 타입 추론이 여기서 일어나며, FIR 확장(`FirDeclarationGenerationExtension`, `FirAdditionalCheckersExtension` 등)은 어노테이션이나 빈 메서드를 추가하거나 새 컴파일 경고를 띄워 IDE 편집기에도 즉시 반영되게 할 때 쓴다. 즉, 컴파일러의 해석 과정 자체에 끼어드는 용도다.

반면 뒷단인 IR은 앞단의 의미 해석이 전부 끝난 뒤에 만들어지는 중간 표현이다. 진입점도 `IrGenerationExtension`의 `generate()` 하나로 단순하고, 모듈 전체의 완성된 IR 트리를 통째로 넘겨받는다. IDE에는 영향을 주지 않고 컴파일 산출물만 다루거나 분석할 때 적합하다.

우리 화면 수집기는 코드 해석 규칙을 바꿀 필요 없이 이미 해석이 완료된 모듈 트리를 한 번 순회하며 호출, 람다, 타입 관계만 읽어 내면 된다. 향후 실행 시간 계측 코드를 심는 작업 역시 IR에서 이뤄지므로 진입점을 `IrGenerationExtension` 하나로 통일했다.

<iframe src="/assets/diagrams/2026-10-13-android-apm-2-screen-discovery.html"
        title="화면 수집 구조 다이어그램: Kotlin 컴파일러의 FIR, IR, lowering 단계 중 IR 단계에서 플러그인이 세 가지 수집기를 돌려 모듈별 목록을 만들고, 프로젝트 병합 후 화면·상태·미해결로 분류한다"
        loading="lazy" width="100%" height="880"
        style="border:1px solid var(--main-border-color); border-radius:6px;"></iframe>

> 잘려 보이면 [전체 화면으로 열기](/assets/diagrams/2026-10-13-android-apm-2-screen-discovery.html).
{: .prompt-tip }

2편 작성 시점에 레포에 올라간 [ApmIrProbe.kt](https://github.com/android-apm-tool/android-apm/blob/3dcb13ac8848b8fa2b3d0d50a6e27ff97eac3743/apm-compiler-plugin/src/main/kotlin/dev/androidapm/compiler/ApmIrProbe.kt)는 이 파이프라인 연결을 검증하는 최소 프로브였다. IR 트리를 순회하며 `@Composable` 어노테이션이 붙은 함수 이름을 수집한다(아래 코드는 파일 출력부를 생략하고 주석만 한국어로 옮겼다).

```kotlin
internal class ApmIrProbe(
    private val messages: MessageCollector,
    private val reportFile: File? = null,
) : IrGenerationExtension {
    override fun generate(moduleFragment: IrModuleFragment, pluginContext: IrPluginContext) {
        val composables = sortedSetOf<String>()
        moduleFragment.acceptChildrenVoid(object : IrVisitorVoid() {
            override fun visitElement(element: IrElement) = element.acceptChildrenVoid(this)

            override fun visitSimpleFunction(declaration: IrSimpleFunction) {
                if (declaration.hasAnnotation(FqName("androidx.compose.runtime.Composable"))) {
                    composables += declaration.fqNameWhenAvailable?.asString() ?: declaration.name.asString()
                }
                super.visitSimpleFunction(declaration)
            }
        })
        // 이번 호출에서 본 파일만의 스냅샷이다. 증분 컴파일이면 일부 파일만 들어온다.
        // ... 결과를 보고 파일에 쓴다
    }
}
```

샘플 앱에서 실행해 보면 `SampleApp`, `HomeScreen`, `DetailScreen`이 정상적으로 찍히는데, Compose 컴파일러가 내부적으로 생성한 합성 람다들도 함께 딸려 나온다. Compose 컴파일러 역시 같은 IR을 수정하는 컴파일러 플러그인이라 어느 플러그인이 먼저 도느냐에 따라 트리 모양이 달라지기 때문이다. 등록 람다가 lowering으로 변형되기 전 상태를 읽는 것을 목표로 삼고 실행 순서 제어를 별도로 검증하기로 했다.

> Kotlin 공식 문서는 컴파일러 플러그인 API가 안정화되지 않아 마이너 릴리스마다 호환성이 깨질 수 있다고 명시한다. 그래서 지원 버전을 Kotlin 2.3.21로 먼저 고정하고, 검증되지 않은 컴파일러 버전에서 실행되면 빈 결과를 내보내는 대신 버전 호환성 진단을 남기도록 설계했다.
{: .prompt-warning }

## 정적 분석만으로는 절대 다 못 찾는 영역

IR 트리에 타입과 심볼 정보가 다 들어 있어도 컴파일 타임에 알 수 없는 정보까지 건져 올릴 수는 없다. 설계 단계에서 먼저 선을 그어 둔 한계는 여섯 가지다.

| 경우 | 왜 못 찾나 | 예 |
|---|---|---|
| 실행해야 정해지는 값 | 조건을 계산하지 않는다 | 서버 플래그, 조립한 키 |
| 코드에 없는 화면 | 구조가 서버 데이터에 있다 | SDUI |
| 못 보는 코드 | 이번 컴파일 입력이 아니다 | AAR 안의 화면, 다른 variant |
| 간접 호출 | 대상이 실행 시점에 정해진다 | 인터페이스, 리플렉션, DI |
| 화면의 경계가 애매함 | 화면, 상태, 부품 구분이 코드에 없다 | 테마 래퍼, 카드 겸용 함수 |
| 지원 밖 탐색 방식 | 첫 구현은 Compose + Nav3만 | XML 내비게이션, Fragment |

앞의 네 가지는 정적 분석의 원리적 한계다. 서버가 내려주는 JSON으로 UI를 그리는 SDUI(Server-Driven UI)나 이미 컴파일된 외부 바이너리(AAR) 내부는 소스/IR 입력에 없고, 런타임 분기나 다형성 호출은 실행해 보기 전엔 확정되지 않는다. 반대로 다섯 번째는 우리가 분류 기준을 세워야 할 영역이고, 여섯 번째는 지원 대상을 순차적으로 넓히면 되는 범위 문제다.

원리적 한계라는 말은 수사적인 표현이 아니라 1936년 앨런 튜링의 [정지 문제](https://ko.wikipedia.org/wiki/%EC%A0%95%EC%A7%80_%EB%AC%B8%EC%A0%9C) 증명에서 바로 도출되는 결론이다. 임의의 함수가 유한한 시간 안에 끝나는지 판별하는 일반 알고리즘이 존재할 수 없으므로, 아래 같은 등록 코드는 어떤 정적 분석기도 완벽히 판정할 수 없다.

```kotlin
entryProvider {
    entry<Home> { HomeScreen() }

    if (thisLoopEventuallyEnds(input)) {
        // 이 화면이 실제로 등록되는지 확실히 알려면 위 함수가 끝나는지부터 알아야 한다.
        // 그걸 알아내는 수집기를 만들면 튜링이 틀렸다는 뜻이니, 블로그 말고 논문을 써야 한다
        entry<Secret> { SecretScreen() }
    }
}
```

[라이스 정리](https://en.wikipedia.org/wiki/Rice%27s_theorem)에 따라 "이 화면이 런타임에 실제로 도달 가능한가" 같은 프로그램의 비자명한 의미적 성질은 일반적으로 결정 불가능하다.

그래서 수집기의 목표를 '실제로 뜨는 화면만 정확히 골라내기'가 아니라 '코드상 등록될 가능성이 있는 후보를 빠짐없이 모으기'로 잡았다. 조건식을 계산하려 들지 않고 `if`와 `when`의 양쪽 분기를 모두 수집하는 이유다. 이러면 죽은 분기 안의 `SecretScreen`까지 후보에 들어오지만, 실제 도달 여부는 나중에 기기 실행 로그와 사람의 검토로 걸러 내면 된다. 1편에서 발견률 99% 목표의 분모를 '실제 노출 화면'이 아닌 '코드에 정의된 화면(SDUI 제외)'으로 잡은 것도 같은 맥락이다.

빌드 시스템 특성에서 오는 제약도 있었다. Kotlin의 [증분 컴파일](https://kotlinlang.org/docs/gradle-compilation-and-caches.html)이 켜져 있으면 수정한 파일과 그 영향권만 다시 컴파일되므로 `IrGenerationExtension`에도 모듈의 일부 파일만 넘어온다. 앞서 만든 프로브의 출력을 그대로 저장하면 수정하지 않은 파일의 화면들이 목록에서 증발해 버린다.

## 누락을 줄이기 위해 세운 수집 규칙들

찾을 수 없는 영역을 인정한 위에서, 코드에 적힌 화면 정의를 최대한 건져 올리고 못 푼 연결은 투명하게 드러내도록 여섯 가지 규칙을 정했다.

### 세 갈래 진입점을 동시에 훑어 합친다

단일 등록 패턴만 쫓아가면 그 바깥에 놓인 화면을 통째로 놓친다. 세 가지를 독립적으로 수집한 뒤 병합 단계에서 엮기로 했다.

1. 전체 선언 수집: 모듈 내 일반 소스와 생성 소스에 선언된 모든 `@Composable` 함수, Composable 람다, 함수 참조를 일단 전부 모은다. 당장 호출부가 보이지 않는 선언도 이 단계에서는 버리지 않는다.
2. UI 진입점 탐색: `MainActivity` 한 곳에 한정하지 않고 전체 모듈에서 `setContent`, `ComposeView.setContent`, 그리고 앱 코드에 직접 호출부가 없어도 프레임워크가 런타임에 부르는 [`AbstractComposeView.Content`](https://developer.android.com/reference/kotlin/androidx/compose/ui/platform/AbstractComposeView) 오버라이드까지 시작점으로 잡는다.
3. Nav3 등록 추적: `entry<T>` DSL뿐 아니라 키 기반 등록, 보조 확장 함수, 람다로 직접 작성한 entry provider와 fallback 분기까지 포함한다([Nav3 기본 가이드](https://developer.android.com/guide/navigation/navigation-3/basics)). 이때 `entry` 여부는 함수 이름 문자열이 아니라 해석된 심볼의 패키지, 수신 객체 타입, 시그니처를 대조해 판별한다.

### 슬롯 전달과 모든 조건 분기를 따라간다

Compose에서는 상위 함수가 하위 화면을 직접 호출하지 않고 `AppTheme { 내용 }`처럼 Composable 인자(슬롯)로 넘기거나, 고차 함수가 람다를 반환해 전달하는 패턴이 흔하다. 수집기는 직접 호출뿐 아니라 슬롯 인자, 함수 참조, 반환된 람다 흐름을 모두 이어서 추적하고 조건문은 모든 분기를 열어 본다.

```kotlin
setContent {
    AppTheme {                      // 래퍼: 내용을 슬롯으로 받을 뿐 화면이 아니다
        AppRoot()
    }
}

@Composable
fun AppRoot() {
    if (signedIn) MainNavigation()  // 조건은 계산하지 않고 두 분기를 다 수집
    else LoginScreen()              // Nav3 밖에 있는 화면 후보
}
```

위 코드에서 수집기가 추출하는 구조는 아래와 같다.

```mermaid
flowchart TD
    A["setContent<br/>UI 진입점"] -->|슬롯 전달| B["AppTheme<br/>래퍼, 화면 아님"]
    B -->|호출| C[AppRoot]
    C -->|"조건부 (signedIn)"| D[MainNavigation]
    C -->|"조건부 (그 외)"| E["LoginScreen<br/>Nav3 밖 화면 후보"]
    D -->|Nav3 등록| F["entry 등록들<br/>키 → 화면 콘텐츠"]
```

슬롯만 감싸는 `AppTheme`은 경로는 통과하되 화면 카운트에서는 제외하고, Nav3 바깥에서 조건부로 뜨는 `LoginScreen`은 별도 화면 후보로 건져 올린다. 여기서 화살표는 어디까지나 UI 포함 및 구성 관계이며, 사용자 클릭이나 상태 변화에 따른 화면 간 이동 그래프는 별도 분석 단계에서 다룬다.

### 모듈별로 쪼개진 보조 함수와 DI 연결을 잇는다

멀티 모듈 앱에서는 등록 코드를 feature 모듈의 확장 함수로 빼 두고 앱 모듈이나 DI 다중 바인딩으로 모아서 등록하는 구성을 자주 쓴다([Nav3 모듈화 가이드](https://developer.android.com/guide/navigation/navigation-3/modularize)).

```kotlin
fun EntryProviderScope<NavKey>.productEntries(enableReviews: Boolean) {
    entry<Product> { key -> ProductScreen(key.productId) }

    if (enableReviews) {
        entry<Reviews> { key -> ReviewsScreen(key.productId) }
    }
}

val provider = entryProvider<NavKey> {
    productEntries(enableReviews = featureFlags.reviews)
}
```

이 경우 `productEntries` 내부의 등록 후보를 해당 모듈에서 먼저 기록해 두고, 이 함수를 호출하는 상위 모듈에서 실제 `provider`와 이어 붙인다. `Reviews` 항목에는 보조 함수 호출 여부와 `enableReviews` 조건 정보가 함께 달린다. 제네릭 래퍼 내부의 `entry<T>` 역시 타입 파라미터 `T`를 보존했다가 호출부의 실타입 인자로 치환한다. DI 컨테이너를 거치는 패턴은 라이브러리마다 바인딩 규칙이 달라 지원 어댑터를 하나씩 명시적으로 추가하기로 했다.

### 함수 이름이 아니라 사용된 자리로 화면을 분류한다

동일한 Composable 함수가 어떤 경로에서는 독립 화면으로 쓰이고 다른 화면 안에서는 요약 카드로 재사용될 수 있다. 그래서 '화면 여부'를 함수 선언 자체에 고정하지 않고 등록되거나 호출된 맥락 단위로 매긴다. 같은 화면 안의 로딩과 에러 분기 역시 별도 화면으로 부풀리지 않고 해당 화면의 하위 상태로 묶는다.

### 수집 전용 비증분 컴파일을 따로 돌린다

증분 컴파일 시 일부 파일만 보이는 문제를 피하려고, 평소 개발 빌드는 건드리지 않은 채 동일 variant의 소스, 생성 소스, 클래스패스, 옵션을 그대로 복제한 비증분 수집 태스크를 모듈별로 따로 두기로 했다. 출력은 [Gradle 태스크 출력](https://docs.gradle.org/current/userguide/incremental_build.html)으로 등록해 입력 변화가 없으면 캐시를 재사용하고, 컴파일이 깨졌을 때는 이전 산출물이 새 결과로 둔갑하지 않게 막는다.

### 끝까지 못 푼 연결은 진단 코드로 남긴다

정적으로 끝까지 추적하지 못한 항목을 조용히 버리면 사용자는 화면이 누락됐다는 사실조차 알 수 없다. 미해결 항목은 아래 예시처럼 모듈 카탈로그에 이유(`diagnostics`)와 함께 그대로 노출한다.

```json
{
  "moduleId": ":feature:product",
  "variant": "debug",
  "collectionStatus": "COMPLETE_FOR_DECLARED_INPUTS",
  "resolutionStatus": "PARTIAL",
  "screenCandidates": [],
  "diagnostics": [
    { "code": "UNRESOLVED_KEY_VALUE", "note": "키 값이 실행 시점에 정해짐" },
    { "code": "EXTERNAL_MODULE_NO_CATALOG", "note": "의존 라이브러리 내부를 분석하지 못함" },
    { "code": "UNCLASSIFIED_UI_CONTENT", "note": "화면인지 부품인지 판정 못 함" }
  ]
}
```

`COMPLETE_FOR_DECLARED_INPUTS`는 선언된 컴파일 입력을 빠짐없이 순회했다는 표시일 뿐 모든 연결이 풀렸다는 뜻이 아니다. 대시보드에서 이 미해결 목록을 근거와 함께 따로 띄워 주고, 추후 기기 실행 중 찍힌 런타임 관측 로그로 실제 노출 여부와 동적 키 값을 메우도록 역할을 나눴다.

발견률 평가 역시 사람이 정답 목록을 미리 만들어 둔 테스트용 프로젝트에서만 정밀도(화면 아닌 것을 화면으로 잘못 센 비율)와 재현율(정의된 화면을 찾은 비율)을 분리해 측정하고, 정답지가 없는 일반 사용자 프로젝트에서는 불확실한 추정 퍼센트 대신 분석 범위와 미해결 진단 건수만 정직하게 보여 주기로 했다.

## 다음 편

여기까지는 IR 프로브 동작 확인과 수집 규칙 설계다. 이 설계를 실제 Gradle 비증분 수집 태스크와 병합 파이프라인으로 구현해 37개 모듈 앱에 돌려 본 결과는 [3편](/posts/android-apm-3-catalog/)으로 이어진다.

## 참고 자료

- [android-apm-tool/android-apm](https://github.com/android-apm-tool/android-apm): 이 시리즈의 레포
- [설계 문서: IR 기반 화면 발견과 Nav3 연결](https://github.com/android-apm-tool/android-apm/blob/3dcb13ac8848b8fa2b3d0d50a6e27ff97eac3743/docs/03-nav3-entry-discovery.md)
- [Kotlin: Custom compiler plugins](https://kotlinlang.org/docs/custom-compiler-plugins.html)
- [Kotlin: K2 compiler migration guide](https://kotlinlang.org/docs/k2-compiler-migration-guide.html)
- [Kotlin: KSP overview](https://kotlinlang.org/docs/ksp-overview.html)
- [Kotlin: Compilation and caches in the Kotlin Gradle plugin](https://kotlinlang.org/docs/gradle-compilation-and-caches.html)
- [Compose compiler](https://developer.android.com/develop/ui/compose/compiler)
- [Navigation 3 basics](https://developer.android.com/guide/navigation/navigation-3/basics)
- [Navigation 3 modularization](https://developer.android.com/guide/navigation/navigation-3/modularize)
- [Using Compose in Views](https://developer.android.com/develop/ui/compose/migrate/interoperability-apis/compose-in-views)
- [AbstractComposeView](https://developer.android.com/reference/kotlin/androidx/compose/ui/platform/AbstractComposeView)
- [Gradle: Incremental build](https://docs.gradle.org/current/userguide/incremental_build.html)
- [정지 문제 (위키백과)](https://ko.wikipedia.org/wiki/%EC%A0%95%EC%A7%80_%EB%AC%B8%EC%A0%9C)
- [Rice's theorem (Wikipedia)](https://en.wikipedia.org/wiki/Rice%27s_theorem)
