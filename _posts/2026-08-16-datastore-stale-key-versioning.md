---
title: "배포 직후 서재가 비었다: DataStore에 남아 있던 구버전 정렬 키"
date: 2026-08-16 20:30:00 +0900
categories: [개발, 안드로이드]
tags: [android, datastore, migration, 버전관리, kotlin]
mermaid: true
---

캐시 개편 작업을 마치고 로컬과 QA 검증까지 이상 없이 통과해 1.9.0 버전을 배포했다. 배포 직후부터 '내 서재에 작품이 하나도 안 뜬다'는 사용자 제보가 올라오기 시작했다. 방금 손댄 캐시 코드부터 의심하며 로그를 뒤졌지만 원인은 전혀 엉뚱한 곳에 있었다. 예전 버전의 앱이 기기 로컬 저장소에 적어 두고 간 정렬 키 문자열 하나였다.

## 신규 설치 QA에서는 절대 안 잡혔던 원인

서재의 정렬 기준은 앱을 종료했다가 다시 켜도 유지돼야 해서 [Preferences DataStore](https://developer.android.com/topic/libraries/architecture/datastore)에 문자열로 저장하고 있었다. 1.9.0 이전 버전까지는 정렬 키 명세가 `recent`, `old` 두 가지였다.

1.9.0에서 서버와 맞춰 정렬 타입 명세를 `latest`, `oldest`로 변경하면서 코드 안의 `enum`만 고치고 이미 사용자 기기 디스크에 적혀 있던 문자열은 미처 챙기지 못했다. 기존 버전을 쓰던 사용자가 1.9.0으로 업데이트하자 DataStore에 남아 있던 구버전 키 `old`가 그대로 읽혀 API 파라미터로 실려 나갔고, 신 명세만 허용하던 서버에서 조회가 실패하며 목록 응답이 정상적으로 내려오지 않았다.

원인 파악을 더 늦춘 건 아이러니하게도 UI 레이어에 넣어 둔 방어 코드였다.

```kotlin
// UI 레이어: 모르는 값이 와도 화면은 그린다. 문제를 숨기는 방어다.
fun String.toSortLabel(): SortLabel = when (this) {
    "recent" -> SortLabel.RECENT
    "old"    -> SortLabel.OLDEST      // 구 키를 그대로 받아준다
    else     -> SortLabel.RECENT      // 알 수 없으면 기본값
}
```

이 매핑 덕분에 크래시는 나지 않았고, 상단 정렬 필터 UI에도 '등록 오래된 순'이라고 멀쩡하게 표시됐다. 화면 표시는 정상인데 작품 목록만 텅 비어 있으니 사용자도 개발자도 처음엔 정렬 파라미터를 의심하지 못했다.

<iframe src="/assets/diagrams/2026-08-16-datastore-stale-key-versioning.html"
        title="구버전 저장값이 빈 목록으로 이어지는 순서 다이어그램"
        loading="lazy" width="100%" height="620"
        style="border:1px solid var(--main-border-color); border-radius:6px;"></iframe>

> 잘려 보이면 [전체 화면으로 열기](/assets/diagrams/2026-08-16-datastore-stale-key-versioning.html).
{: .prompt-tip }

개발 환경과 QA에서 이 문제를 놓친 이유도 명확했다. 새로 앱을 설치한 기기에는 DataStore에 저장된 값이 없어 새 기본값(`latest`)이 들어갔기 때문이다. 이전 버전 앱에서 데이터를 쌓은 뒤 새 버전 APK를 덮어쓰는 업데이트 설치 시나리오를 돌리지 않으면 배포 직전까지 절대 드러나지 않는 버그였다.

앱 바이너리는 업데이트와 동시에 새 코드로 통째로 교체되지만, DataStore나 SharedPreferences, Room, 파일 캐시에 적힌 데이터는 몇 달 전 버전이 남긴 형태 그대로 살아남는다. UI 표시 계층에서는 알 수 없는 값에 관대하게 폴백하더라도, 저장소에서 값을 읽어 외부 API 요청으로 내보내는 경계에서는 반드시 현행 명세로 변환하거나 검증을 거쳤어야 했다.

## 서버 임시 호환 처리와 클라이언트 매핑 수정

당장 장애를 멈추는 급한 불은 백엔드에서 먼저 껐다. 앱 핫픽스는 스토어 심사와 사용자 수동 업데이트까지 시차가 생기지만 서버 배포는 즉시 반영되기 때문에, 서버가 구버전 키(`recent`, `old`)도 임시로 받아 매핑해 주도록 조치했다.

대신 서버에 레거시 허용 분기를 영구히 남겨 두면 나중에 아무도 지우지 못하는 기술 부채가 되므로, 구 키 유입 비율이 전체 요청의 0.1% 미만으로 떨어지고 앱 최소 지원 버전이 1.9.0 이상으로 올라가면 해당 분기를 걷어낸다는 제거 조건을 함께 정해 두었다.

클라이언트 핫픽스에서는 DataStore에서 읽은 원시 문자열이 API 호출부로 곧장 흘러가지 못하도록 도메인 `enum` 변환 함수를 단일 관문으로 세웠다.

```kotlin
enum class SortType(val apiKey: String) {
    LATEST("latest"),
    OLDEST("oldest");

    companion object {
        // 구 명세 키 → 신 명세 키. 저장소에서 읽은 값은 전부 이 문을 통과한다.
        private val LEGACY = mapOf(
            "recent" to LATEST,
            "old" to OLDEST,
        )

        fun fromStored(raw: String?): SortType =
            entries.firstOrNull { it.apiKey == raw }
                ?: LEGACY[raw]
                ?: LATEST // 알 수 없는 값은 기본값으로 강제
    }
}
```

Kotlin 1.9부터 표준으로 들어온 [`entries`](https://kotlinlang.org/docs/enum-classes.html)로 현행 키를 먼저 찾고, 없으면 `LEGACY` 맵으로 변환한 뒤, 그마저 매칭되지 않는 오염된 문자열이면 기본값(`LATEST`)으로 강제한다.

## DataStore에 스키마 버전과 공식 `DataMigration` 붙이기

이번 장애를 수습하면서 로컬 키-값 저장소를 다루는 기준을 바꿨다. Room 데이터베이스는 `@Database(version = ...)` 숫자를 올리고 [Migration](https://developer.android.com/training/data-storage/room/migrating-db-versions)을 등록하지 않으면 런타임에 즉시 예외를 던져 개발자가 마이그레이션 누락을 모르고 지나갈 수 없게 강제한다. 반면 DataStore 같은 키-값 저장소에는 그런 강제 장치가 없으니 데이터 자체에 스키마 버전 번호를 함께 기록해 관리하기로 했다.

```mermaid
flowchart TD
    A[저장값 읽기] --> B{저장된 schemaVersion 존재?}
    B -- 없음 --> D[구버전 값으로 간주]
    B -- 있음 --> C{current == stored?}
    C -- 같음 --> E[그대로 사용]
    C -- 다름 --> D
    D --> F{마이그레이션 규칙 있음?}
    F -- 있음 --> G[신 명세로 변환 후 저장]
    F -- 없음 --> H[값 폐기 → 기본값 사용]
    G --> E
    H --> E
```

읽는 호출부마다 변환 코드를 흩뿌리는 대신, DataStore 생성 시점에 공식 훅인 [`DataMigration`](https://developer.android.com/reference/kotlin/androidx/datastore/core/DataMigration)을 등록하면 첫 읽기나 쓰기가 일어나기 전에 마이그레이션과 저장이 단 한 번 원자적으로 실행된다(`SharedPreferences`에서 이전할 때도 직접 읽지 않고 [`SharedPreferencesMigration`](https://developer.android.com/reference/kotlin/androidx/datastore/migrations/SharedPreferencesMigration)을 쓰면 된다).

```kotlin
private val SORT_ORDER = stringPreferencesKey("sort_order")
private val SCHEMA_VERSION = intPreferencesKey("schema_version")
private const val CURRENT_SCHEMA = 2 // 정렬 명세가 바뀔 때마다 올린다

private val sortMigration = object : DataMigration<Preferences> {

    override suspend fun shouldMigrate(currentData: Preferences): Boolean =
        currentData[SCHEMA_VERSION] != CURRENT_SCHEMA

    override suspend fun migrate(currentData: Preferences): Preferences =
        currentData.toMutablePreferences().apply {
            val stored = currentData[SORT_ORDER]
            // 규칙이 있으면 변환, 없으면 키 자체를 지워 기본값을 쓰게 한다
            when (stored) {
                "recent" -> this[SORT_ORDER] = SortType.LATEST.apiKey
                "old"    -> this[SORT_ORDER] = SortType.OLDEST.apiKey
                null     -> Unit
                else     -> remove(SORT_ORDER)
            }
            this[SCHEMA_VERSION] = CURRENT_SCHEMA
        }

    override suspend fun cleanUp() = Unit
}

val Context.settings: DataStore<Preferences> by preferencesDataStore(
    name = "settings",
    produceMigrations = { listOf(sortMigration) },
)
```

이때 버전 값으로 앱의 `versionCode`를 그대로 쓰지 않고 저장소 전용 `CURRENT_SCHEMA` 상수를 따로 둔 데는 이유가 있다. [앱 `versionCode`](https://developer.android.com/studio/publish/versioning)는 저장 포맷과 무관한 단순 UI 수정 릴리스마다 매번 올라가기 때문에, 그걸 기준으로 삼으면 업데이트할 때마다 불필요한 마이그레이션 쓰기가 돌게 된다.

이후 팀 배포 체크리스트에도 두 가지를 추가했다. 로컬 저장값이나 API 파라미터 명세가 바뀌는 릴리스에서는 반드시 구버전 APK 위에 신버전을 덮어쓰는 업데이트 QA를 거치고, 영향 범위가 큰 변경은 Google Play의 [단계적 출시](https://support.google.com/googleplay/android-developer/answer/6346149)로 소수 비율에서 먼저 이상 징후를 확인한 뒤 전체로 넓히기로 했다.

## 참고 자료

- [DataStore](https://developer.android.com/topic/libraries/architecture/datastore)
- [`DataMigration` API 레퍼런스](https://developer.android.com/reference/kotlin/androidx/datastore/core/DataMigration)
- [`SharedPreferencesMigration` API 레퍼런스](https://developer.android.com/reference/kotlin/androidx/datastore/migrations/SharedPreferencesMigration)
- [Room 데이터베이스 마이그레이션](https://developer.android.com/training/data-storage/room/migrating-db-versions)
- [앱 버전 지정 (versionCode / versionName)](https://developer.android.com/studio/publish/versioning)
- [Google Play 단계적 출시](https://support.google.com/googleplay/android-developer/answer/6346149)
- [Enum classes](https://kotlinlang.org/docs/enum-classes.html)
- 관련 글: [온보딩에서 유저 정보와 버전 체크가 꼭 필요한 이유]({% post_url 2026-06-26-onboarding-user-version-check %})
