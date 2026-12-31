---
title: "글로벌 서비스라면 GMS부터 확인하라: FCM과 지오펜스가 조용히 죽는 기기들"
date: 2026-07-14 09:00:00 +0900
categories: [개발, 안드로이드]
tags: [android, gms, fcm, play-services]
mermaid: true
---

습관 인증 앱([RuleUp-ASM/Android](https://github.com/RuleUp-ASM/Android))의 FCM 푸시 구조를 설계하다가 코드베이스를 검색해 보고 멈칫했다. 이미 헬스장 체류 인증에 지오펜스를 쓰고 있고 곧 FCM과 Play Integrity까지 붙일 예정이었는데, 정작 기기에 GMS(Google Mobile Services)가 설치돼 있는지 확인하는 코드가 단 한 줄도 없었다.

한국 시장만 보고 만들 때는 시판되는 삼성과 구글 단말이 전부 GMS 인증 기기라 당연하게 넘어가지만, 해외 국가로 배포 범위를 넓히는 순간 이 전제가 깨진다. 우리 앱에서 어떤 기능이 AOSP만으로 돌고 어떤 기능이 GMS 부재 시 침묵하는지 의존성부터 다시 발라냈다.

## AOSP와 GMS의 경계, 그리고 크래시 없이 침묵하는 실패

흔히 안드로이드 기본 기능이라고 묶어 부르는 API들은 실제로는 두 층으로 나뉜다.

하나는 오픈소스 OS 본체인 AOSP(Android Open Source Project)와 그 위에서 앱에 직접 번들링되는 Jetpack 라이브러리다. 액티비티, 서비스, `WorkManager`, `Room`이 여기에 속하며 어느 안드로이드 단말에서든 동일하게 동작한다.

다른 하나는 구글과 라이선스 계약을 맺고 호환성 인증을 통과한 제조사 단말에만 탑재되는 사유 서비스 묶음인 GMS다. Play 스토어, Play Services 런타임 APK, FCM, Google Maps, `FusedLocationProviderClient`와 지오펜스, Play Integrity가 모두 이 층에 속한다.

<iframe src="/assets/diagrams/2026-07-14-android-gms-global-service.html"
        title="기기에 따라 사라지는 서비스 층 구조 다이어그램"
        loading="lazy" width="100%" height="640"
        style="border:1px solid var(--main-border-color); border-radius:6px;"></iframe>

> 잘려 보이면 [전체 화면으로 열기](/assets/diagrams/2026-07-14-android-gms-global-service.html).
{: .prompt-tip }

까다로운 점은 GMS 클라이언트 SDK 대부분이 앱 안에 실제 구현을 품고 있는 게 아니라, 기기에 깔려 있는 Play Services 시스템 APK로 IPC 요청을 넘기는 얇은 래퍼라는 사실이다. 그래서 GMS가 없는 기기에서도 앱 빌드와 APK 설치, 화면 실행까지는 아무 에러 없이 진행된다. 런타임에 해당 기능을 호출했을 때만 예외로 죽는 대신 푸시가 영영 오지 않거나 지오펜스 진입 이벤트가 발화하지 않는 식의 조용한 실패로 나타난다.

## 우리 앱 기능을 GMS 의존성 기준으로 분해해 보니

현재 운영 중이거나 스펙에 포함된 기능들을 GMS 의존 여부로 표에 나열해 봤다.

| 기능 | 사용 API | GMS 의존 | GMS 없으면 |
|---|---|---|---|
| 지오펜스 인증 (헬스장 체류) | `GeofencingClient` (`play-services-location`) | 예 | 전환 이벤트가 오지 않아 위치 인증 불가 |
| 푸시 (고스트 푸시, 감시자 알림, 예정) | FCM (`firebase-messaging`) | 예 | 서버가 기기를 깨울 수 없고 알림이 도달하지 않음 |
| 기기 무결성 (어뷰징 방어, 스펙) | Play Integrity | 예 | verdict 획득 불가 |
| 30분 주기 sync | `WorkManager` | 아니오 (AOSP/Jetpack) | 정상 동작 |
| 인증 신호 버퍼 | `Room` | 아니오 | 정상 동작 |
| 지도 표시 | Kakao Maps SDK | 아니오 (자체 SDK) | 정상 동작 |
| 건강 데이터 | Health Connect | 부분적* | 14+ OS 내장, 이하는 provider 앱 필요 |

*Health Connect는 Android 14 이상에서는 OS 프레임워크에 내장돼 있지만, Android 13 이하 단말에서는 별도 provider APK를 Play 스토어로 내려받아야 해서 GMS 미탑재 기기에서는 함께 막히는 경우가 많다.

이렇게 갈라 놓고 보니 다행히 로컬 신호 버퍼링과 30분 주기 동기화 같은 핵심 코어는 AOSP만으로 돌아가고, 자동 위치 인증과 푸시, 무결성 검증 세 가지가 GMS에 걸려 있었다.

해외 시장에서 GMS가 빠지거나 무력화되는 단말 환경도 생각보다 다양하다. 2019년 미국 제재 이후 출시된 Huawei 단말은 GMS 대신 자체 HMS와 AppGallery를 탑재하고도 유럽, 중동, 남미에서 적지 않은 점유율을 유지하고 있다. 중국 본토에서는 GMS가 설치된 기기라도 구글 서버 대역 자체가 차단돼 FCM 연결이 맺어지지 않는다. 그 밖에도 Play 스토어 대신 자체 스토어와 ADM 푸시를 쓰는 Amazon Fire OS 태블릿, 프라이버시를 이유로 GMS를 제거하거나 샌드박스에 격리하는 GrapheneOS와 일부 LineageOS 사용자, 신흥 시장의 비인증 AOSP 저가 단말들이 존재한다. 국내 개발 기기에서는 영원히 재현되지 않지만 특정 국가 스토어 리뷰에만 '알림이 안 온다', '헬스장에 갔는데 인증이 안 찍힌다'는 불만이 쌓이는 전형적인 조건이다.

## 런타임 가용성 게이트와 기능별 폴백 설계

대응의 출발점은 GMS 의존 API를 부르기 전에 [`GoogleApiAvailability`](https://developers.google.com/android/reference/com/google/android/gms/common/GoogleApiAvailability)로 단말 상태부터 확인하는 게이트 함수 하나다.

```kotlin
import com.google.android.gms.common.ConnectionResult
import com.google.android.gms.common.GoogleApiAvailability

/** 이 기기에서 GMS 기능(FCM·지오펜스·Integrity)을 쓸 수 있는가. */
fun Context.isGmsAvailable(): Boolean =
    GoogleApiAvailability.getInstance()
        .isGooglePlayServicesAvailable(this) == ConnectionResult.SUCCESS

// 사용 예: 지오펜스 등록 전 게이트
if (!context.isGmsAvailable()) {
    // 위치 자동 인증 미지원 기기로 마킹하고, 아래 4-2의 폴백 경로로.
    return SetupResult.UnsupportedDevice(reason = "GMS_UNAVAILABLE")
}
```

반환 코드를 조금 더 세분화하면 아예 서비스가 없는 단말(`SERVICE_MISSING`)과 버전이 오래된 단말(`SERVICE_VERSION_UPDATE_REQUIRED`)도 가를 수 있다. 후자는 `makeGooglePlayServicesAvailable()`을 호출해 사용자에게 Play Services 업데이트 안내를 띄울 수 있으므로 영구 미지원 기기와 구분해 처리하는 편이 낫다.

게이트에서 미지원으로 판정됐을 때 앱 전체를 막지 않고 어떻게 폴백(degradation)할지는 기능마다 다르게 잡았다.

```mermaid
flowchart TD
    S[앱 시작 / 챌린지 셋업] --> C{GMS 가용?}
    C -- "예" --> FULL["풀 기능<br/>지오펜스 + FCM + Integrity"]
    C -- "아니오" --> D1["푸시: 고스트 푸시 불가<br/>→ 주기 폴링만으로 동작<br/>(폴링=기본, 푸시=복구 설계 덕분)"]
    C -- "아니오" --> D2["지오펜스: 자동 인증 불가<br/>→ 셋업 단계에서 미지원 안내<br/>+ 수동 인증 fallback"]
    C -- "아니오" --> D3["Integrity: verdict 없음<br/>→ 하드 차단 대신 신뢰도 하향(graded)"]
    D2 --> R["서버 보고: gaps[]<br/>SIGNAL_UNSUPPORTED_DEVICE"]
```

동기화 구조는 원래부터 클라이언트의 30분 주기 `WorkManager` 폴링을 기본 경로로 두고 서버의 고스트 FCM 푸시는 장기 미기동 단말을 깨우는 보조 복구 수단으로 설계해 두었다. 덕분에 FCM이 안 되는 기기에서도 Doze 상태에서 서버가 강제로 깨우지 못할 뿐 앱의 기본 동기화는 정상 작동한다. 만약 푸시를 유일한 트리거로 짰다면 GMS 미탑재 기기에서는 아예 동기화가 멈췄을 것이다.

대체 API가 없는 지오펜스는 챌린지 생성과 참여 셋업 단계에서 자동 위치 인증 미지원 단말임을 미리 알리고, 기존 스펙에 정의된 사진 촬영 및 방장 승인 기반의 수동 인증 경로로 유도한다. Play Integrity 역시 토큰을 못 받았다고 일괄 차단하는 대신 서버 어뷰징 판정 시 신뢰도 등급을 낮추는(graded) 방식으로 풀 수 있다.

무엇보다 중요한 건 GMS 부재를 클라이언트 혼자 삼키지 않고 서버로 보고하는 일이었다. 전송 스펙의 공백 사유(`gaps[]`)에 이미 정의돼 있는 `SIGNAL_UNSUPPORTED_DEVICE` 코드를 태워 보내면, 서버는 사용자가 습관을 안 지킨 것과 단말이 해당 센서를 지원하지 못하는 것을 구분할 수 있다. 운영 지표에 국가별, 단말별 GMS 미지원 비율이 실제로 얼마나 찍히는지를 먼저 데이터로 확인해야, 추후 Huawei HMS나 서드파티 푸시 SDK 포팅 같은 큰 공수를 들일 가치가 있는지도 판단할 수 있다. 당장 진행 중인 FCM 인프라 PR에 가용성 게이트를 함께 묶고, 지오펜스 셋업 화면에 미지원 안내 분기부터 추가하기로 했다.

## 참고 자료

- [Google Play services 개요](https://developers.google.com/android/guides/overview) : GMS와 Play Services 구조, 가용성 체크 공식 가이드
- [GoogleApiAvailability 레퍼런스](https://developers.google.com/android/reference/com/google/android/gms/common/GoogleApiAvailability) : `isGooglePlayServicesAvailable` 과 `makeGooglePlayServicesAvailable`
- [Android에서 FCM 메시지 수신](https://firebase.google.com/docs/cloud-messaging/android/receive)
- [Health Connect 가이드](https://developer.android.com/health-and-fitness/guides/health-connect) : provider 가용성 분기
