---
title: "토큰 갱신 코드 하나로 레이스 컨디션 두 번, 데드락 한 번"
date: 2026-10-14 02:30:00 +0900
categories: [개발, 안드로이드]
tags: [android, kotlin, network, okhttp, concurrency]
mermaid: true
---

액세스 토큰이 만료된 상태로 특정 화면에 들어가자 응답이 하나도 돌아오지 않았다. 그 화면에 그치지 않고, 이후 앱에서 보내는 모든 API 요청이 그대로 먹통이 됐다. 동시에 나가는 요청이 적은 화면에서는 한 번도 재현되지 않던 증상이었다.

발단은 7월에 [RuleUp-ASM/Android](https://github.com/RuleUp-ASM/Android)에 붙인 스무 줄짜리 토큰 자동 갱신 코드였다. 401 응답을 받으면 리프레시 토큰으로 새 토큰을 받아 재시도하는 흔한 구조였는데, 처음엔 이 정도면 끝난다고 생각했다. 그 코드 하나에서 석 달 동안 버그가 세 번 터졌다. 앞의 두 번은 레이스 컨디션이었고, 마지막 한 번이 앱 전체 요청을 멈춰 세운 데드락이었다.

## 7월에 처음 붙인 구조

처음 401 자동 갱신을 붙일 때는 OkHttp의 [Authenticator](https://javadoc.io/doc/com.squareup.okhttp3/okhttp/5.3.2/index.html) 안에서 리프레시 토큰으로 새 토큰을 받고 곧바로 재시도하게 짰다. 여러 요청이 동시에 401을 받으면 갱신 요청도 중복으로 나갈 테니 `synchronized`로 한 번에 스레드 하나만 들어가게 막았고, 먼저 들어간 스레드가 이미 토큰을 바꿔 놓았으면 뒤따라 들어온 쪽은 그 새 토큰으로 재시도하도록 분기를 뒀다. 핵심만 추리면 이렇다.

```kotlin
override fun authenticate(route: Route?, response: Response): Request? {
    synchronized(this) {
        val failedToken = response.request.header("Authorization")?.removePrefix("Bearer ")
        val current = tokenRepository.cachedAccessToken()
        // 실패한 토큰과 지금 토큰이 다르면 다른 스레드가 이미 갱신을 마친 것이다
        if (!current.isNullOrBlank() && current != failedToken) return response.retryWith(current)

        val refreshToken = runBlocking { tokenRepository.getRefreshToken() } ?: return null
        val newToken = runBlocking { tokenRefresher.get().refresh(refreshToken) }  // Retrofit 호출
        if (newToken == null) {
            runBlocking { tokenRepository.clear() }   // 세션 만료로 보고 로그아웃
            return null
        }
        runBlocking { tokenRepository.saveTokens(newToken) }
        return response.retryWith(newToken.accessToken)
    }
}
```

당시에는 대수롭지 않게 넘긴 지점이 두 군데 있었다. `synchronized`는 이 `Authenticator` 인스턴스 안으로 들어온 요청끼리만 줄을 세운다는 점, 그리고 `runBlocking`이 Retrofit 갱신 호출이 끝날 때까지 현재 스레드를 붙잡고 기다린다는 점이다. 이 두 가지가 시간차를 두고 차례로 터졌다.

## 첫 번째 버그: 자동 로그인과 Authenticator가 동시에 갱신을 쏘다 (#120)

앱을 껐다 켜면 가끔 로그인이 풀려 있다는 이슈가 올라왔다([#120](https://github.com/RuleUp-ASM/Android/issues/120)). 원인을 따라가 보니 앱 안에 토큰 갱신이 나가는 길이 두 갈래였다. 스플래시 화면의 자동 로그인 로직도 시작 시점에 리프레시 토큰으로 갱신을 호출하고 있었는데, 거의 같은 시점에 다른 화면이 보낸 API가 401을 받으면 `Authenticator`도 갱신을 쐈다. `synchronized`는 `Authenticator` 내부에서만 유효하니 두 경로는 서로를 전혀 몰랐다.

```mermaid
sequenceDiagram
    participant A as 자동 로그인
    participant B as Authenticator
    participant S as 서버
    A->>S: 갱신(토큰 R0)
    B->>S: 갱신(토큰 R0)
    S-->>A: 성공, 새 토큰 R1
    S-->>B: 401 (R0은 이미 무효)
    Note over B: 세션 만료로 보고 토큰 삭제
```

우리 서버는 갱신할 때마다 리프레시 토큰도 새로 발급하고 직전 토큰은 즉시 폐기하는 토큰 회전(Rotation) 방식을 쓴다. 먼저 도착한 요청이 새 토큰 `R1`을 받아 가는 순간 기존 `R0`은 무효가 되고, 간발의 차로 늦게 도착한 요청은 401을 맞는다. 앱은 그 401을 세션 만료로 처리해 로컬 토큰을 지워 버렸고, 방금 정상적으로 받아 둔 `R1`까지 함께 날아갔다.

이때는 뒤늦게 실패한 쪽이 로컬 저장소를 한 번 더 확인하는 방식으로 막았다([PR #121](https://github.com/RuleUp-ASM/Android/pull/121)). 갱신 요청이 실패했더라도 현재 저장된 리프레시 토큰이 내가 방금 보냈던 토큰과 달라져 있다면, 다른 경로가 이미 새 토큰으로 회전시켜 둔 셈이니 삭제하지 않고 넘어가는 코드다.

```kotlin
.fold(
    onSuccess = { tokenRepository.saveTokens(it); true },
    onFailure = {
        val latest = tokenRepository.getRefreshToken()
        if (latest != null && latest != refreshToken) true   // 다른 쪽이 이미 회전시켰다
        else { tokenRepository.clear(); false }
    },
)
```

당장 눈앞의 로그아웃은 멈췄다. 다 고친 줄 알고 넘어갔는데, 실은 갱신 요청이 두 번 나가는 구조를 그대로 둔 채 앱에서만 사후에 결과를 맞춰 본 땜질이었다. 서버에는 여전히 폐기된 `R0`이 한 번 더 도착하고 있었다.

## 두 번째 버그: 서버의 토큰 재사용 감지에 걸리다 (#456)

두 달 뒤 같은 로그아웃 제보가 다시 올라왔다([#456](https://github.com/RuleUp-ASM/Android/issues/456)). 이번에는 증상이 바로 나타나지 않았다. 앱을 처음 켤 때(콜드 스타트)는 7월에 넣어 둔 방어 분기 덕분에 멀쩡히 넘어갔는데, 한참 앱을 쓰다가 액세스 토큰이 다시 만료돼 새 리프레시 토큰으로 정상적인 갱신을 보내자 거기서 401이 떨어졌다.

서버 쪽 로직을 확인해 보고서야 이유를 알았다. 서버는 리프레시 토큰을 회전시킬 뿐 아니라, 이미 무효가 된 이전 토큰이 다시 들어오면 토큰 탈취에 의한 재사용으로 간주해 그 토큰에서 이어진 후속 토큰들까지 전부 폐기하고 있었다. OAuth 2.0 보안 권고인 [RFC 9700](https://datatracker.ietf.org/doc/html/rfc9700#section-4.14.2)의 리프레시 토큰 보호 방식 그대로다. 서버 입장에서는 폐기된 토큰을 보낸 쪽이 공격자인지 늦게 도착한 정상 클라이언트인지 구분할 수 없으니 살아 있는 토큰까지 함께 막아 버린다.

결국 7월의 수정은 앱이 그 순간만 버티게 해 줬을 뿐이다. 서버에서는 콜드 스타트 때 중복 요청이 들어온 시점에 이미 재사용 감지가 발동해 세션이 폐기됐고, 그 결과가 다음 갱신 시점에 뒤늦게 터진 것이었다.

이번에는 갱신이 나가는 통로를 아예 하나로 모았다([PR #463](https://github.com/RuleUp-ASM/Android/pull/463)). 자동 로그인과 `Authenticator`가 모두 같은 `TokenRefresher`를 거치게 하고, 같은 리프레시 토큰에 대한 갱신은 요청 하나를 공유해 쓰도록 single-flight 구조로 바꿨다.

```kotlin
class TokenRefresherImpl @Inject constructor(private val api: AuthApi) : TokenRefresher {
    private val scope = CoroutineScope(SupervisorJob() + Dispatchers.IO)
    private val lock = Mutex()
    private var latest: Pair<String, Deferred<RefreshedSession?>>? = null   // (보낸 토큰, 진행 중이거나 끝난 갱신)

    override suspend fun refresh(refreshToken: String): RefreshedSession? {
        val shared = lock.withLock {
            latest?.takeIf { it.first == refreshToken }?.second
                ?: scope.async { request(refreshToken) }.also { latest = refreshToken to it }
        }
        return try {
            shared.await()
        } catch (e: Exception) {
            // 일시적 실패를 붙잡아 두면 같은 토큰으로 재시도할 때마다 같은 실패를 받는다
            lock.withLock { if (latest?.second === shared) latest = null }
            throw e
        }
    }
}
```

구현할 때 세 가지 조건을 맞췄다. 진행 중인 갱신이 있으면 새로 요청을 보내지 않고 기존 [`Deferred`](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines/-deferred/)를 같이 기다린다. 이미 끝난 갱신이라도 회전 전의 같은 토큰을 들고 뒤늦게 들어온 호출에는 방금 받은 결과를 그대로 돌려준다. 늦게 온 쪽이 이전 토큰을 다시 서버로 보내면 또 재사용 감지에 걸리기 때문이다. 대신 네트워크 오류나 5xx 같은 일시적 실패는 캐시해 두지 않고 비워서 다음 호출이 새로 요청을 보낼 수 있게 했고, 잠금은 대기 중에 스레드를 막지 않도록 코루틴 [`Mutex`](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.sync/-mutex/)를 썼다.

단위 테스트도 이 세 가지를 그대로 검증했다. 같은 토큰으로 동시에 두 번 부르면 실제 요청이 한 번만 나가는지, 완료된 뒤 같은 토큰으로 늦게 불러도 재요청하지 않는지, 500 응답 뒤에는 다시 요청이 나가는지를 확인했다.

## 세 번째 버그: 요청 5개가 동시에 만료되자 앱이 멈췄다 (#477)

갱신 단일화 PR을 반영한 바로 다음 날, 더 이상한 증상이 나왔다([#477](https://github.com/RuleUp-ASM/Android/issues/477)). 액세스 토큰이 만료된 상태에서 진입과 동시에 여러 요청을 쏘는 화면에 들어가자 응답이 하나도 오지 않았고, 그 뒤로는 앱의 모든 API 요청이 멈췄다. 동시 요청이 적은 화면에서는 같은 만료 상황에서도 멀쩡했다. 멈춘 화면은 들어갈 때 요청을 5개 보내고 있었다.

하필 5개에서 멈춘다는 점이 단서였다. 코루틴의 `Dispatchers.IO`와는 별개로, OkHttp는 비동기 요청 동시 실행 수를 관리하는 자체 대기열 겸 스레드 풀인 [Dispatcher](https://github.com/square/okhttp/blob/parent-5.3.2/okhttp/src/commonJvmAndroid/kotlin/okhttp3/Dispatcher.kt)를 두고 있다. 기본 한도는 전체 64개, 호스트 하나당 5개다. 한도를 넘긴 요청은 앞선 요청이 끝날 때까지 메모리 대기열에서 기다린다. Retrofit의 `suspend` 함수도 내부적으로 OkHttp의 비동기 `enqueue`를 타기 때문에([KotlinExtensions.kt](https://github.com/square/retrofit/blob/3.0.0/retrofit/src/main/java/retrofit2/KotlinExtensions.kt)) 이 호스트당 5개 제한을 그대로 받는다.

```kotlin
// OkHttp 5.3.2 Dispatcher 기본값
var maxRequests = 64          // 전체 동시 실행 한도
var maxRequestsPerHost = 5    // 호스트 하나당 동시 실행 한도
```

문제는 `Authenticator`가 도는 위치였다. `Authenticator`는 401을 받은 바로 그 요청의 스레드 위에서 실행되고, 콜백이 끝날 때까지 원래 요청은 진행 중으로 남아 자기 실행 슬롯을 계속 쥐고 있다. 그 상태에서 갱신 요청을 같은 클라이언트 기반의 Retrofit으로 보내면, 갱신 요청 역시 동일한 `Dispatcher`의 같은 호스트 대기열에 들어가 줄을 선다.

<iframe src="/assets/diagrams/2026-10-14-token-refresh-dispatcher-deadlock.html"
        title="요청 5개가 공용 대기열의 5칸을 모두 쓴 채 401을 받고 갱신 관문에서 기다리며, 갱신 요청은 같은 대기열의 빈 칸을 기다리다 멈추는 순서. 고친 뒤에는 갱신 요청이 별도 대기열로 나가 새 토큰을 받고 5개가 재시도한다"
        loading="lazy" width="100%" height="920"
        style="border:1px solid var(--main-border-color); border-radius:6px;"></iframe>

> 잘려 보이면 [전체 화면으로 열기](/assets/diagrams/2026-10-14-token-refresh-dispatcher-deadlock.html).
{: .prompt-tip }

멈추는 순서를 따라가 보면 이렇다.

1. 화면 진입과 동시에 요청 5개가 출발해 호스트당 한도인 5칸을 모두 차지한다.
2. 5개 모두 401을 받고 `Authenticator`로 들어간다. 하나는 `synchronized` 안에서, 나머지 넷은 그 앞에서 기다린다. 다섯 개 모두 슬롯을 쥔 채다.
3. 안에 들어간 하나가 갱신 요청을 넣는다. 이미 빈 칸이 없으니 갱신 요청은 `Dispatcher` 대기열에서 기다린다.
4. 빈 칸이 나려면 앞의 5개가 끝나야 하고, 5개가 끝나려면 대기열에 갇힌 갱신이 먼저 끝나야 한다. 아무도 움직이지 못한다.

동시 요청이 4개였다면 슬롯 하나가 남아 갱신 요청이 출발했을 것이다. 요청이 적은 화면에서 재현되지 않았던 이유다. 코드만 놓고 보면 7월에 처음 붙인 구조부터 이 조건만 맞으면 언제든 멈출 수 있었는데, 만료 시점에 요청 5개를 동시에 쏘는 화면을 만나기 전까지 드러나지 않았을 뿐이다. 그래서 동시성 테스트를 작성할 때도 호스트당 한도인 5개 이상을 동시에 흘려보내야 이 교착이 재현된다.

고친 방법은 갱신 요청만 다른 줄에 세우는 것이었다([PR #479](https://github.com/RuleUp-ASM/Android/pull/479)). 인증 갱신 API 전용 `Retrofit`을 따로 만들고, 거기에 물리는 `OkHttpClient`에만 새 `Dispatcher`를 줬다.

```kotlin
@Provides @Singleton @Named(AUTH_RETROFIT)
fun provideAuthRetrofit(okHttpClient: OkHttpClient, json: Json, @BaseUrl baseUrl: String): Retrofit =
    // 동시 401을 받은 호출들이 기본 디스패처의 호스트당 한도(5)를 붙잡고 있어도
    // 갱신은 자기 디스패처에서 출발한다
    buildRetrofit(okHttpClient.newBuilder().dispatcher(Dispatcher()).build(), json, baseUrl)
```

`newBuilder()`로 파생한 클라이언트는 커넥션 풀과 나머지 설정은 그대로 공유하고 `Dispatcher`만 따로 갖는다. 401을 받고 대기 중인 일반 요청들이 기본 `Dispatcher`의 5칸을 다 붙잡고 있어도, 기다림을 풀어 줄 갱신 요청은 자기 전용 `Dispatcher`에서 바로 출발한다.

다른 방법도 따져 봤다. `maxRequestsPerHost`를 늘리는 건 한도를 6이나 10으로 미룰 뿐이라 동시 요청이 그만큼 몰리면 똑같이 멈춘다. 갱신만 비동기 `enqueue` 대신 동기 `execute()`로 보내면 `Dispatcher`의 비동기 한도를 받지 않지만, 그러려면 갱신 경로만 Retrofit의 `suspend` 함수를 포기해야 했다. 전용 `Dispatcher`를 분리하는 쪽이 수정 범위가 가장 좁았다.

## 세 번을 겪고 나서

돌아보면 첫 번째와 두 번째는 같은 레이스 컨디션이었다. 첫 수정 때 결과를 사후에 맞춰 덮어 둔 탓에 서버가 매번 재사용을 감지하고 있었다는 사실을 두 달 뒤에야 알았다. 두 번째 수정에서야 갱신이 나가는 길을 하나로 모았는데, 이번에는 요청을 한 줄로 세운 그 관문이 정작 자신이 풀어 줘야 할 요청들과 같은 `Dispatcher` 대기열을 쓰고 있어서 세 번째 데드락이 났다.

세 번의 수정을 거친 지금의 갱신 경로는 아래와 같다.

```mermaid
flowchart LR
    A["자동 로그인"] --> G["갱신기 하나<br/>같은 토큰은 한 번만"]
    B["401 받은 요청들"] --> G
    G --> Q["갱신 전용 대기열"]
    Q --> S["서버"]
```

## 참고 자료

- [RuleUp-ASM/Android](https://github.com/RuleUp-ASM/Android): 작업한 앱
- 이슈 [#120](https://github.com/RuleUp-ASM/Android/issues/120), [PR #121](https://github.com/RuleUp-ASM/Android/pull/121): 첫 번째 레이스와 땜질
- 이슈 [#456](https://github.com/RuleUp-ASM/Android/issues/456), [PR #463](https://github.com/RuleUp-ASM/Android/pull/463): 갱신 단일화
- 이슈 [#477](https://github.com/RuleUp-ASM/Android/issues/477), [PR #479](https://github.com/RuleUp-ASM/Android/pull/479): 디스패처 교착
- [OkHttp 5.3.2 API 문서](https://javadoc.io/doc/com.squareup.okhttp3/okhttp/5.3.2/index.html)
- [OkHttp Dispatcher.kt (5.3.2)](https://github.com/square/okhttp/blob/parent-5.3.2/okhttp/src/commonJvmAndroid/kotlin/okhttp3/Dispatcher.kt): `maxRequests`, `maxRequestsPerHost` 기본값
- [Retrofit KotlinExtensions.kt (3.0.0)](https://github.com/square/retrofit/blob/3.0.0/retrofit/src/main/java/retrofit2/KotlinExtensions.kt): suspend 호출이 `enqueue` 를 쓰는 부분
- [Kotlin: Shared mutable state and concurrency](https://kotlinlang.org/docs/shared-mutable-state-and-concurrency.html)
- [kotlinx.coroutines: runBlocking](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines/run-blocking.html)
- [kotlinx.coroutines: Mutex](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.sync/-mutex/)
- [RFC 9700: OAuth 2.0 Security Best Current Practice, 4.14.2 리프레시 토큰 보호](https://datatracker.ietf.org/doc/html/rfc9700#section-4.14.2)
