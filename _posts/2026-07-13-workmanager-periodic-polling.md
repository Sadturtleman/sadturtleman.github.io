---
title: "WorkManager 주기 폴링 실전: 명시적 초기화, 동적 주기, 그리고 네트워크가 꺼져 있을 때"
date: 2026-07-13 17:00:16 +0900
categories: [개발, 안드로이드]
tags: [android, workmanager, polling, background, hilt]
---

기기에서 수집한 습관 인증 신호를 주기적으로 서버에 올리는 백그라운드 작업을 맡았을 때, 처음에는 30분짜리 `PeriodicWorkRequest` 하나 등록하면 끝날 일이라고 생각했다. 막상 UseCase와 저장소, 로거 등 의존성 8개를 주입받는 `@HiltWorker`를 붙이고 팀 전송 스펙을 코드로 옮기기 시작하니 첫 실행부터 Worker 인스턴스화가 실패했고, 고정 주기와 오프라인, Doze 구간에서 빈틈이 연달아 드러났다.

이 문제를 해결하며 구현한 명시적 초기화 설정과 서버 주도 동적 주기 변경, 그리고 폴링 자체가 멈췄을 때의 복구 구조를 정리해 둔다.

> 코드는 공개 저장소 [RuleUp-ASM/Android](https://github.com/RuleUp-ASM/Android)의 `verification` 모듈 (`VerificationSyncWorker`, `VerificationSyncSchedulerImpl`)에서 가져왔다. §0.x 표기는 팀 내부 전송 스펙 문서의 절 번호다.
{: .prompt-info }

## `@HiltWorker`를 쓰려고 기본 자동 초기화를 걷어낸 이유

WorkManager는 별도 설정을 하지 않으면 앱 프로세스가 뜨는 순간 `androidx.startup`의 `InitializationProvider`가 기본 설정으로 자동 초기화를 끝내 버린다. 편해 보이지만 생성자 주입을 쓰는 순간 곧바로 발목을 잡는다.

자동 초기화가 등록하는 기본 `WorkerFactory`는 `(Context, WorkerParameters)` 인자 두 개짜리 생성자만 리플렉션으로 호출할 줄 안다. 게다가 `ContentProvider` 기반이라 `Application.onCreate()`보다도 먼저 실행되어, Hilt의 DI 그래프가 세팅되기 전에 WorkManager 초기화가 끝나 버린다. 이 상태로 주기 작업이 실행되면 Hilt의 `HiltWorkerFactory`가 개입할 틈이 없어 `VerificationSyncWorker` 인스턴스 생성 단계에서 바로 실패한다.

해결하려면 먼저 `AndroidManifest.xml`에서 WorkManager 기본 이니셜라이저 메타데이터를 명시적으로 제거해야 한다.

```xml
<!-- WorkManager 기본 이니셜라이저 제거 → App(Configuration.Provider)로 on-demand 초기화 -->
<provider
    android:name="androidx.startup.InitializationProvider"
    android:authorities="${applicationId}.androidx-startup"
    android:exported="false"
    tools:node="merge">
    <meta-data
        android:name="androidx.work.WorkManagerInitializer"
        android:value="androidx.startup"
        tools:node="remove" />
</provider>
```

그다음 `Application` 클래스가 `Configuration.Provider`를 구현하도록 만들어, 앱 코드에서 처음으로 `WorkManager.getInstance()`를 부르는 시점에 `HiltWorkerFactory`를 물린 설정으로 지연(on-demand) 초기화되게 연결했다.

```kotlin
@HiltAndroidApp
class App : Application(), Configuration.Provider {
    // @HiltWorker 들을 인스턴스화하는 HiltWorkerFactory 를 등록한다.
    @Inject lateinit var workerFactory: HiltWorkerFactory

    override val workManagerConfiguration: Configuration
        get() = Configuration.Builder()
            .setWorkerFactory(workerFactory)
            .build()
}
```

이렇게 짝을 맞춰 두면 Worker 생성자에 `@AssistedInject`로 필요한 의존성들을 안전하게 주입받을 수 있다.

```kotlin
@HiltWorker
class VerificationSyncWorker @AssistedInject constructor(
    @Assisted appContext: Context,
    @Assisted params: WorkerParameters,
    private val runSyncUseCase: RunSyncUseCase,
    private val syncScheduler: SyncScheduler,
    // ... 진행률 캐시, 설정 저장소, 애널리틱스 로거 등
) : CoroutineWorker(appContext, params)
```

> 매니페스트에서 자동 초기화만 지우고 `Application`의 `Configuration.Provider` 구현을 빠뜨리면 첫 `getInstance()` 호출 시 `IllegalStateException: WorkManager is not initialized` 예외와 함께 앱이 죽는다. 두 설정은 항상 한 세트로 움직여야 한다.
{: .prompt-warning }

## 서버가 내려주는 전송 주기와 센서별로 다른 수집 주기

처음엔 30분 상수를 넣어 두려 했지만 스펙을 구체화하면서 폴링을 전송 층과 로컬 수집 층 두 단계로 나누고, 둘 다 고정 상수를 버렸다.

### 전송 주기는 매 응답마다 서버가 조정한다 (스펙 §0.3)

전송 간격을 클라이언트에 상수로 고정해 배포하면 운영 중에 서버가 트래픽을 조절할 수단을 잃는다. 참여 중인 챌린지가 하나도 없는 휴면 사용자에게 30분마다 폴링을 돌리는 것도 낭비고, 서버 부하가 치솟을 때 백오프를 지시할 수도 없다.

그래서 동기화 요청은 클라이언트가 시작하되 다음 주기는 서버가 정해 주는 구조를 택했다. 최초 주기는 로그인 시 클라이언트가 기기 정보(`sdkInt`, `model`, `lowRam`, 배터리 최적화 여부)를 올려 보내면 서버가 단말 사양에 맞춰 산정해 내려준다(이 초기 정책은 리프레시 토큰 갱신 주기인 1주일마다 재동기화되어 OS 업그레이드 같은 환경 변화도 반영한다). 이후에는 매 sync 성공 응답마다 다음 전송 간격인 `flushIntervalSec`가 내려온다.

```json
{
  "syncedAt": "2026-06-26T12:00:01Z",
  "flushIntervalSec": 1800,
  "updatedChallenges": [
    { "challengeId": "C1", "todayStatus": "SUCCESS", "progressRate": 25.0 }
  ],
  "ignoredSignalTypes": []
}
```

Worker는 동기화가 끝날 때마다 로컬 진행률 캐시를 갱신하고 서버가 준 값으로 다음 주기 예약을 교체한다.

```kotlin
override suspend fun doWork(): Result {
    val result = runSyncUseCase(scope, collectedAt)
    if (result != null) {
        progressCacheStore.upsert(result.updatedChallenges) // 로컬 캐시 갱신
        syncScheduler.reschedule(result.nextSyncAfterSec)   // 서버 flushIntervalSec 로 주기 재설정
    }
    return Result.success()
}
```

```kotlin
override fun reschedule(nextSyncAfterSec: Int) {
    // WorkManager 최소 주기 15분 floor 적용.
    val minutes = (nextSyncAfterSec / 60L).coerceAtLeast(15L)
    WorkManager.getInstance(context).enqueueUniquePeriodicWork(
        WORK_NAME,
        ExistingPeriodicWorkPolicy.UPDATE, // 실행 중인 주기 작업의 간격만 교체
        buildRequest(minutes),
    )
}
```

구현할 때 WorkManager의 정책 제약을 두 가지 챙겨야 했다. 먼저 주기 작업의 최소 간격이 15분으로 고정돼 있어 서버가 그보다 작은 초 단위를 내려보내더라도 클라이언트에서 `coerceAtLeast(15L)`로 하한을 맞춰 준다. 또한 예약 정책을 최초 등록 시에는 `KEEP`으로, 응답 후 주기 변경 시에는 `ExistingPeriodicWorkPolicy.UPDATE`로 구분해 썼다. 앱을 켤 때마다 예전 방식인 `REPLACE`로 덮어쓰면 타이머 기준 시각이 매번 초기화되면서 주기 작업이 영영 발화하지 않는 기아 상태에 빠질 수 있기 때문이다.

### 로컬 신호 수집은 데이터 증발 시점과 API 쿼터를 따른다 (스펙 §0.3)

서버 전송과 별개로 단말 내부에서 센서와 사용 기록을 긁어 모으는 수집 주기는 각 OS API의 제약에 맞춰 신호별로 다르게 설정했다.

```json
"collection": {
  "GEOFENCE":    { "enabled": true },                  // push 방식 — cadence 무관
  "SCREEN_TIME": { "enabled": true, "pollSec": 900 },  // OS purge 보다 짧게
  "WAKE":        { "enabled": true, "pollSec": 900 },  // 매일 아침 1회 보장
  "HEALTH":      { "enabled": true, "pollSec": 1800 }  // read quota 보수적
}
```

스크린타임(`SCREEN_TIME`)이 의존하는 `UsageStatsManager`는 일정 시간이 지나면 OS가 세부 이벤트 로그를 영구 삭제하므로 삭제 주기보다 짧은 15분(900초) 간격으로 퍼 담아야 한다. 반대로 Health Connect(`HEALTH`)는 백그라운드 읽기 호출에 엄격한 레이트 리밋이 걸려 있어 너무 자주 호출하면 `RateLimitException`에 막히므로 30분(1,800초) 주기로 챌린지 활성 시간대에만 아껴 읽는다. 기상 인증(`WAKE`)은 아침 시간대 직후 1회 포착이 핵심이고, 지오펜스(`GEOFENCE`)와 활동 인식은 OS 브로드캐스트 수신기가 밀어 주는 이벤트 방식이라 아예 폴링 주기가 필요 없다.

## 오프라인, Doze, 서버 장애에서 데이터를 잃지 않는 다섯 겹의 방어

다음 실행 주기를 서버 응답에 의존하는 구조는 모바일 환경의 불안정성과 정면으로 부딪힌다. 지하철이나 비행기 모드에서 네트워크가 끊기기도 하고, Doze 모드가 백그라운드 실행을 몇 시간씩 미루기도 하며, 서버 장애나 잘못된 페이로드 때문에 요청이 실패하거나 아예 단말이 장기간 침묵할 수도 있다.

<iframe src="/assets/diagrams/2026-07-13-workmanager-periodic-polling.html"
        title="수집과 전송을 분리한 폴링 구조 다이어그램"
        loading="lazy" width="100%" height="640"
        style="border:1px solid var(--main-border-color); border-radius:6px;"></iframe>

> 잘려 보이면 [전체 화면으로 열기](/assets/diagrams/2026-07-13-workmanager-periodic-polling.html).
{: .prompt-tip }

가장 먼저 오프라인 유실을 막으려고 수집과 전송 사이에 Room 영속 버퍼를 끼워 완전히 분리했다(스펙 §0.2). 로컬 수집 워커는 네트워크 제약 없이 돌아가며 신호를 Room DB에 차곡차곡 쌓기만 하고, `NetworkType.CONNECTED` 제약은 서버 전송 워커에만 걸어 두었다. 단말이 오프라인이면 전송만 대기 상태로 보류됐다가 망이 붙는 즉시 누적된 버퍼를 한꺼번에 밀어 올린다.

```kotlin
private fun buildRequest(intervalMinutes: Long): PeriodicWorkRequest =
    PeriodicWorkRequest
        .Builder(VerificationSyncWorker::class.java, intervalMinutes, TimeUnit.MINUTES)
        .setConstraints(
            Constraints.Builder()
                .setRequiredNetworkType(NetworkType.CONNECTED) // 전송 워커에만
                .build(),
        ).build()
```

밀린 데이터를 한 번에 재전송할 때 생기는 중복 판정 위험은 신호 단위 멱등 키로 풀었다. Health Connect 데이터는 고유 `recordId`를, 자체 수집 신호는 `(userId, signalType, observedAt)` 복합 키를 서버가 대조해 이미 반영된 신호는 무시한다. 누적 배치가 너무 커져 `413 Payload Too Large`가 돌아오면 청크를 쪼개서 다시 보낸다.

OS의 Doze 모드와 억지로 싸우려고 배터리 소모가 심한 상시 Foreground Service를 띄우지는 않기로 했다(스펙 §0.6). 평상시 주기 폴링이 Doze 유예 구간으로 밀리는 건 허용하되, 지오펜스 진입처럼 즉각 반영이 필요한 시점에만 `setExpedited`를 건 일회성 따라잡기(catch-up) 작업을 큐에 넣는다. 단말의 신속 실행 쿼터가 다 떨어졌을 때는 에러 대신 일반 작업으로 내려가 실행되도록 `RUN_AS_NON_EXPEDITED_WORK_REQUEST`를 지정하고, 연속 이벤트 폭주는 `ExistingWorkPolicy.KEEP`으로 합쳤다.

```kotlin
fun enqueueCatchUp(context: Context, policy: ExistingWorkPolicy = ExistingWorkPolicy.KEEP) {
    val request = OneTimeWorkRequest.Builder(VerificationSyncWorker::class.java)
        .setExpedited(OutOfQuotaPolicy.RUN_AS_NON_EXPEDITED_WORK_REQUEST) // 쿼터 소진 시 강등
        .setConstraints(/* CONNECTED 동일 */)
        .build()
    WorkManager.getInstance(context)
        .enqueueUniqueWork(CATCH_UP_WORK_NAME, policy, request)
}
```

서버 응답 실패도 원인별로 행동을 갈랐다. 모든 예외에 무조건 `Result.retry()`를 반환하면 스키마가 깨진 잘못된 페이로드(`400`)가 영원히 재전송 큐를 맴돌고, 반대로 전부 `Result.success()`로 삼키면 일시적인 서버 과부하 때 데이터가 날아간다. 예외 매핑 함수를 분리해 `400` 계열은 버퍼에서 폐기 후 종료하고, `429 Too Many Requests`나 네트워크 타임아웃만 지수 백오프 재시도를 타게 했다.

```kotlin
internal fun syncOutcomeFor(error: Throwable?): SyncOutcome =
    when (error) {
        null -> SyncOutcome.SUCCESS
        is InvalidSignalPayloadException -> SyncOutcome.DISCARD // 400: 폐기, 무한 재전송 금지
        is SyncTooFrequentException -> SyncOutcome.RETRY        // 429: 백오프 재시도
        else -> SyncOutcome.RETRY
    }
```

서버 입장에서 가장 구분하기 어려운 '조용한 침묵'도 명시적 데이터로 바꿨다(스펙 §0.5, §0.7). 보낼 인증 신호가 0건인 주기에도 빈 sync 요청을 보내되 `gaps[]` 필드에 권한 회수, OS의 오래된 로그 삭제, 15일 경과 같은 공백 사유를 적어 올리고, 요청 봉투(envelope)마다 마지막 성공 시각과 앱의 `standbyBucket`, 배터리 최적화 예외 여부를 담은 워커 heartbeat를 동봉한다. 덕분에 서버는 사용자가 정말 습관을 빼먹은 것인지 OS가 백그라운드를 재운 것인지 구분할 수 있고, 클라이언트 UI는 항상 로컬 진행률 캐시를 먼저 그리므로 서버가 잠시 응답하지 않아도 화면이 깨지지 않는다.

마지막 구멍은 깊은 Doze나 장기 미사용으로 클라이언트 워커 자체가 아예 깨어나지 못하는 상황이다. 이때는 호출 방향을 반대로 바꾼다. 서버는 heartbeat가 끊긴 시점을 알고 있으므로 해당 기기에만 알림 창이 뜨지 않는 사일런트 FCM 데이터 메시지를 발송해 프로세스를 깨우고, 수신기가 앞서 만든 `enqueueCatchUp`을 정적 호출해 밀린 버퍼를 비워 낸다.

```text
서버 정책(기기별 주기)
  → 정상 경로: 클라가 주기마다 스스로 sync
  → 클라 미기동(Doze·오프라인): 서버가 FCM 데이터 메시지(타게팅) 발사
      → FCM wake → expedited WorkManager 기동 → 버퍼 누적분 일괄 전송 → ACK + 정책 델타
```

FCM 데이터 메시지 역시 전달이 100% 보장되지는 않고 매 주기를 서버 푸시로 돌리면 서버가 전체 단말의 스케줄러 부담을 떠안게 되므로, 평시에는 클라이언트 주기 폴링이 주도하고 폴링이 멈췄을 때만 서버 푸시가 깨우는 상호 보완 구조로 맞췄다(클라이언트의 FCM 수신 핸들러 연결은 현재 스펙 확정 후 후속 구현 단계다).

## 참고 자료

- [WorkManager 개요](https://developer.android.com/topic/libraries/architecture/workmanager)
- [커스텀 WorkManager 설정](https://developer.android.com/develop/background-work/background-tasks/persistent/configuration/custom-configuration) : 자동 이니셜라이저 제거와 `Configuration.Provider` 공식 가이드
- [WorkRequest 정의](https://developer.android.com/develop/background-work/background-tasks/persistent/getting-started/define-work) : 15분 최소 주기, Constraints, expedited work
- [Android에서 FCM 메시지 수신](https://firebase.google.com/docs/cloud-messaging/android/receive) : 데이터 메시지 수신 동작
