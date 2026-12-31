---
title: 백프레셔가 왜 중요한가, 안드로이드 MVI 코드로 보는 네 가지 전략
date: 2026-06-29 21:00:00 +0900
categories: [개발, 안드로이드]
tags: [backpressure, kotlin, coroutines, flow, mvi]
mermaid: true
---

[RuleUp-ASM/Android](https://github.com/RuleUp-ASM/Android)를 MVI 구조로 작성하면서 이벤트가 몰리는 구간 네 군데를 서로 다른 방식으로 제어했다. 버튼 빠른 연타, 화면 전환이나 토스트 같은 일회성 Effect, 수시로 갱신되는 화면 UI 상태, 그리고 백그라운드에서 쏟아지는 디버그 로그 오버레이다. 네 구간 모두 이벤트를 만드는 속도가 소비하는 속도보다 빨라질 수 있는 백프레셔(backpressure) 상황이었지만, 데이터 성격이 달라 한 가지 전략으로 통일할 수는 없었다.

## 생산이 소비를 앞지를 때의 네 가지 선택지

생산자가 초당 100개의 이벤트를 밀어 넣는데 소비자가 초당 10개밖에 처리하지 못한다면 남는 90개를 어떻게 다룰지 코드에서 정해 두어야 한다. 아무 제한 없이 무제한 큐에 계속 쌓아 두면 결국 `OutOfMemoryError`로 이어지고, 제어 없이 메인 스레드에서 다 받아내려 하면 화면이 굳으면서 ANR이 난다.

<iframe src="/assets/diagrams/2026-06-29-backpressure-in-android-flow.html"
        title="생산이 소비보다 빠를 때의 네 가지 전략 다이어그램"
        loading="lazy" width="100%" height="620"
        style="border:1px solid var(--main-border-color); border-radius:6px;"></iframe>

> 잘려 보이면 [전체 화면으로 열기](/assets/diagrams/2026-06-29-backpressure-in-android-flow.html).
{: .prompt-tip }

우리 앱에서는 데이터가 유실돼도 되는지, 중간 과정보다 최신 상태만 중요한지, 생산자를 잠시 멈춰 세워도 되는지에 따라 버리기(Drop), 버퍼링(Buffer), 최신값 유지(Conflation), 대기(Suspend) 네 가지를 나눠 썼다.

## 전략 1: 넘치는 입력 즉시 버리기 (`SingleClickHelper`)

결제나 방 생성 버튼을 0.1초 간격으로 세 번 연타했을 때는 첫 번째 클릭만 실행하고 뒤따라온 두 번은 바로 버려야 한다. 큐에 쌓아 두었다가 순차 실행하면 똑같은 요청이 세 번 나간다.

`SingleClickHelper`에서는 500ms 시간 창(time window)과 작업 실행 중 플래그(`_isRunning`) 두 겹으로 중복 클릭을 드랍했다. ([core/ui/.../SingleClickHelper.kt](https://github.com/RuleUp-ASM/Android/blob/develop/core/ui/src/main/kotlin/com/ruleup/ui/helper/SingleClickHelper.kt))

```kotlin
class SingleClickHelper(
    private val throttleMillis: Long = 500L,
) {
    private val _isRunning = MutableStateFlow(false)
    val isRunning = _isRunning.asStateFlow()
    private var lastClickTime = 0L

    fun launch(scope: CoroutineScope, block: suspend () -> Unit) {
        if (_isRunning.value) return   // 이미 실행 중인 작업이 있으면 드랍
        if (!pass()) return            // 직전 클릭으로부터 500ms 안이면 드랍
        scope.launch {
            _isRunning.value = true
            try { block() } finally { _isRunning.value = false }
        }
    }

    private fun pass(): Boolean {
        val now = SystemClock.elapsedRealtime()
        if (now - lastClickTime < throttleMillis) return false  // throttle 창
        lastClickTime = now
        return true
    }
}
```

첫 입력만 즉시 통과시키고 뒤이은 입력을 흘려보내는 leading-edge throttle 방식이다. 입력이 멈춘 뒤 마지막 값을 내보내는 Flow `debounce`나 일정 주기마다 최근 값을 뽑는 `sample`은 첫 클릭 반응이 늦어지므로 버튼 클릭에는 leading-edge가 맞는다. ViewModel 내부에서도 MVI Intent가 들어올 때 `if (state.isRecommending) return`, `if (state.isCreating) return` 가드를 두어 이미 진행 중인 비동기 API 호출과 겹치는 중복 요청을 같은 방식으로 걸러 냈다.

## 전략 2와 4: 버퍼링과 생산자 대기 (`MviViewModel`의 Effect 채널)

반대로 화면 이동이나 스낵바, 토스트 알림 같은 일회성 부수 효과(Effect)는 단 하나라도 유실되면 사용자가 다음 화면으로 넘어가지 못한 채 갇혀 버린다. 그래서 베이스 `MviViewModel`에서는 화면 상태는 `StateFlow`로, 일회성 Effect는 고정 크기 버퍼가 달린 `Channel`로 분리해 노출했다. ([core/ui/.../MviViewmodel.kt](https://github.com/RuleUp-ASM/Android/blob/develop/core/ui/src/main/kotlin/com/ruleup/ui/mvi/MviViewmodel.kt))

```kotlin
abstract class MviViewModel<I : MviIntent, S : UiState, E : ReducerEvent, F : MviEffect>(
    initialState: S,
) : ViewModel() {
    private val _uiState = MutableStateFlow(initialState)
    val uiState: StateFlow<S> = _uiState.asStateFlow()

    private val _effect = Channel<F>(Channel.BUFFERED)   // ② 버퍼링
    val effect: Flow<F> = _effect.receiveAsFlow()

    protected fun dispatch(event: E) {
        _uiState.update { current -> reduce(current, event) }
    }

    protected fun emitEffect(effect: F) {
        viewModelScope.launch { _effect.send(effect) }   // ④ suspend send (버퍼 차면 대기)
    }
}
```

UI가 화면 회전 등으로 잠시 구독을 멈춘 짧은 순간에 발생한 Effect는 `Channel.BUFFERED` 버퍼가 받아 주고, 만약 버퍼까지 가득 차면 suspend 함수인 `_effect.send`가 소비자가 비워 줄 때까지 송신 코루틴을 일시 중단(suspend)시킨다. 이벤트를 버리지 않고 생산 속도를 늦추는 조합이다.

```mermaid
sequenceDiagram
    participant V as Composable(View)
    participant VM as MviViewModel
    participant R as Reducer
    V->>VM: onIntent(Intent)
    VM->>R: dispatch(ReducerEvent)
    R-->>VM: new State
    VM-->>V: uiState (StateFlow, 최신값 구독)
    VM->>VM: emitEffect(Effect)
    VM-->>V: effect (Channel, 1회 소비)
    Note over V: collectAsStateWithLifecycle()로 State 구독<br/>LaunchedEffect로 effect.collect()
```

## 전략 3: 최신값만 남기기 (`StateFlow` 콘플레이션과 상한 버퍼)

`StateFlow`는 기본적으로 콘플레이션(conflation)으로 동작한다. 상태가 짧은 시간에 여러 번 연속으로 바뀌어도 UI 수집기가 바쁘면 중간 상태들은 건너뛰고 가장 마지막 상태만 받아 그린다. 현재 화면이 최종적으로 어떤 모습이어야 하는지만 중요한 UI 상태에 알맞다.

단일 상태가 아니라 최근 이력 목록을 들고 있어야 하는 고빈도 스트림에서는 직접 크기 상한을 잘라 주는 방식으로 메모리를 지켰다. 백그라운드 스레드에서 로그가 쉴 새 없이 들어오는 앱 내 디버그 로그 오버레이(`DebugLogStore`)는 최근 200줄만 유지하고 오래된 항목을 밀어낸다. ([app/.../debug/DebugLogStore.kt](https://github.com/RuleUp-ASM/Android/blob/develop/app/src/main/java/com/ruleup/android_ruleup/debug/DebugLogStore.kt))

```kotlin
private const val MAX_LINES = 200

private val _logs = MutableStateFlow<List<Entry>>(emptyList())
val logs: StateFlow<List<Entry>> = _logs.asStateFlow()

@Synchronized
fun add(entry: Entry) {
    val next = (_logs.value + entry).takeLast(MAX_LINES)  // 200줄로 상한 → 오래된 로그 폐기
    _logs.value = next
}
```

`takeLast(MAX_LINES)`로 컬렉션 상한을 고정해 두었기 때문에 로그가 아무리 빠르게 폭주해도 리스트가 차지하는 메모리는 일정 수준 이상 늘어나지 않는다.

## 비차단으로 버릴 때는 드랍 흔적을 반드시 남기기

코루틴 스코프 바깥에서 호출해야 해서 `suspend send` 대신 비차단 `trySend`를 써야 하는 구간도 있었다. 이때 버퍼가 찼다고 아무 기록 없이 조용히 이벤트를 버리면 나중에 '간헐적으로 화면 전환이 안 된다'는 버그가 올라왔을 때 원인을 추적하기가 막막해진다. 내비게이션 헬퍼에서는 `trySend`가 실패했을 때 드랍된 시그널을 명시적으로 로그에 남기도록 처리했다. ([core/ui/.../NavigationHelperImpl.kt](https://github.com/RuleUp-ASM/Android/blob/develop/core/ui/src/main/kotlin/com/ruleup/ui/helper/NavigationHelperImpl.kt))

```kotlin
private val _navigationFlow = Channel<NavSignal>(capacity = Channel.BUFFERED)
override val navigationFlow: Flow<NavSignal> = _navigationFlow.receiveAsFlow()

private fun emit(navSignal: NavSignal) {
    val result = _navigationFlow.trySend(navSignal)
    if (result.isFailure) println("NavigationHelper dropped: $navSignal")  // 버린 사실을 기록
}
```

비동기 이벤트 관련 버그를 만났을 때 개별 비즈니스 로직부터 의심하기 쉽지만, 실제로는 그 구간의 채널이나 플로우 버퍼 상한과 오버플로 정책이 비어 있어서 생기는 경우가 적지 않았다. 새 스트림을 열 때는 이 값이 유실돼도 괜찮은 값인지부터 먼저 따져 보고 연산자를 고르고 있다.

## 참고 자료

- [Flows](https://kotlinlang.org/docs/coroutines-flow.html) : 콜드 플로우와 핫 플로우, 수집과 취소의 기본 동작
- [buffer 연산자](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/buffer.html) : `SUSPEND`, `DROP_OLDEST`, `DROP_LATEST` 오버플로 전략
- [StateFlow and SharedFlow](https://developer.android.com/kotlin/flow/stateflow-and-sharedflow) : 상태 홀더로서의 `StateFlow` 와 `SharedFlow` 설정
