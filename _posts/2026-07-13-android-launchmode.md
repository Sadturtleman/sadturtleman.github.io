---
title: 딥링크가 화면을 안 바꾼다? Android launchMode의 필요성과 4가지 종류, 고려사항
date: 2026-07-13 16:50:00 +0900
categories: [개발, 안드로이드]
tags: [android, activity, launchmode, deeplink]
---

에뮬레이터에서 챌린지 생성 흐름을 검증하다가 기묘한 현상을 만났다. 생성 API는 200으로 성공했고 로그캣에는 홈 화면 조회 API까지 멀쩡히 찍히는데, 정작 눈앞의 화면은 생성 확인 페이지에서 꼼짝도 하지 않았다. `dumpsys activity`로 액티비티 스택을 열어 보고서야 원인을 알았다. 단일 액티비티 구조로 설계한 앱에 `MainActivity` 인스턴스가 두 개 떠 있었다.

범인은 비즈니스 로직이 아니라 매니페스트에 빠져 있던 `android:launchMode` 한 줄이었다.

> 실제 사례는 공개 저장소 [RuleUp-ASM/Android](https://github.com/RuleUp-ASM/Android)의 [이슈 #94](https://github.com/RuleUp-ASM/Android/issues/94) / [PR #95](https://github.com/RuleUp-ASM/Android/pull/95)에서 볼 수 있다.
{: .prompt-info }

## 단일 액티비티 앱에서 기본 `standard` 모드가 일으킨 사고

안드로이드에서 액티비티는 태스크(Task)라는 백스택에 쌓인다. 매니페스트에 `launchMode`를 따로 적지 않으면 기본값인 `standard`로 동작하는데, 이 모드는 같은 액티비티가 이미 스택에 떠 있든 말든 새 인텐트가 들어올 때마다 무조건 새 인스턴스를 만들어 위에 얹는다.

단일 액티비티 위에 Compose `NavHost`를 올리고 싱글톤 헬퍼로 화면 전환 이벤트를 흘리는 구조에서는 이 기본 동작이 곧장 버그로 이어진다. 당시 우리 앱에서 벌어진 순서는 이랬다.

- 평소에는 `MainActivity` 하나가 앱의 모든 화면을 Compose `NavHost`로 그린다.
- 화면 전환은 싱글톤인 `NavigationHelper`가 Flow로 라우트 신호를 내보내고 `NavHost`가 이를 구독해 처리한다.
- 앱이 이미 떠 있는 상태에서 카카오톡 초대 딥링크를 눌러 진입하자 기존 인스턴스 위로 두 번째 `MainActivity`가 새로 생성됐다.
- 프로세스 안에 `NavHost` 구독자가 두 개가 되면서 싱글톤이 흘린 이동 신호를 뒤쪽에 가려진 첫 번째 인스턴스가 가로채 소비했고, 사용자 눈에 보이는 앞쪽 인스턴스는 아무 반응도 하지 않았다.

겉으로 드러난 증상은 생성 완료 후 홈 이동 먹통, 웜 스타트 시 스플래시 화면 고착, 딥링크 클릭 후 화면 무반응처럼 제각각이었지만 뿌리는 전부 액티비티 인스턴스 중복 하나였다.

<iframe src="/assets/diagrams/2026-07-13-android-launchmode.html"
        title="인스턴스 중복 여부에 따른 딥링크 처리 비교 다이어그램"
        loading="lazy" width="100%" height="620"
        style="border:1px solid var(--main-border-color); border-radius:6px;"></iframe>

> 잘려 보이면 [전체 화면으로 열기](/assets/diagrams/2026-07-13-android-launchmode.html).
{: .prompt-tip }

## 네 가지 `launchMode` 비교와 함정

매니페스트에서 선택할 수 있는 대표적인 네 가지 모드의 재진입 동작은 아래와 같다(API 31부터 멀티 윈도우 대응용 `singleInstancePerTask`도 추가됐지만 일반 단일 창 앱에서 직접 쓸 일은 드물다).

| 모드 | 인스턴스 | 재진입 시 동작 | 대표 용도 |
|---|---|---|---|
| `standard` (기본) | 무제한 | 항상 새 인스턴스를 스택에 push | 문서 편집기처럼 같은 화면이 여러 장 필요할 때 |
| `singleTop` | 무제한 | 스택 맨 위에 있을 때만 재사용(`onNewIntent`), 아니면 새로 생성 | 알림 탭으로 같은 화면 연속 진입 |
| `singleTask` | 태스크당 1개 | 어디에 있든 재사용(`onNewIntent`), 그 위의 액티비티는 모두 제거 | 단일 액티비티 앱의 루트, 딥링크 진입점 |
| `singleInstance` | 시스템 전체 1개 | 전용 태스크에 홀로 존재, 다른 액티비티가 같은 태스크에 못 들어옴 | 전화 수신 화면 같은 극단적 특수 케이스 |

실제 적용할 때는 표의 한 줄 요약만 보고 고르기 쉬운 함정이 두 가지 있다.

먼저 `singleTop`은 대상 액티비티가 '스택 맨 위에 있을 때만' 재사용된다는 조건이 붙는다. 만약 앱 안에서 외부 웹뷰나 사진 선택기 같은 다른 액티비티가 위에 한 장이라도 올라와 있는 상태에서 딥링크가 들어오면 `MainActivity`가 최상단이 아니므로 여전히 두 번째 인스턴스가 생겨 버린다.

반대로 `singleTask`는 스택 어디에 있든 기존 인스턴스를 찾아 재사용하는 대신, 그 위에 쌓여 있던 다른 액티비티들을 전부 파괴(clear top)하면서 앞으로 올라온다. 다중 액티비티 앱이라면 사용자가 입력 중이던 상위 화면이 날아갈 수 있어 조심해야 하지만, 모든 화면을 `MainActivity` 하나의 Compose 그래프 안에서 처리하는 단일 액티비티 앱에서는 위에 날아갈 별도 액티비티가 없으므로 가장 깔끔하게 맞아떨어진다.

호출하는 쪽에서 `Intent.FLAG_ACTIVITY_NEW_TASK`, `FLAG_ACTIVITY_SINGLE_TOP`, `FLAG_ACTIVITY_CLEAR_TOP` 플래그를 조합해도 비슷한 제어가 가능하지만, 카카오톡이나 외부 브라우저가 어떤 인텐트 플래그를 실어서 딥링크를 쏠지는 우리 앱이 통제할 수 없다. 보통 외부 앱이 쏘는 `VIEW` 인텐트에는 `NEW_TASK` 플래그가 붙어 오는데, 우리 매니페스트가 `standard`면 그대로 인스턴스가 복제된다. 외부 진입점 액티비티는 매니페스트 수준에서 잠가 두어야 했다.

## `singleTask`와 `onNewIntent` 한 쌍으로 묶기

매니페스트의 `MainActivity` 선언에 `singleTask` 한 줄을 추가해 런처 재실행이든 외부 딥링크 진입이든 항상 기존 인스턴스 하나로 모이도록 고정했다.

```xml
<!-- singleTask: 딥링크(VIEW)·재실행이 항상 기존 인스턴스의 onNewIntent 로 들어오게 한다. -->
<activity
    android:name=".MainActivity"
    android:exported="true"
    android:launchMode="singleTask"
    android:theme="@style/Theme.AndroidRuleUp">
```

이때 꼭 같이 확인해야 할 짝이 `onNewIntent`다. 기존 인스턴스가 재사용될 때는 `onCreate`가 다시 호출되지 않고 `onNewIntent`로만 새 인텐트가 넘어온다. 어이없게도 우리 코드베이스에는 허용 경로 검증까지 마친 `onNewIntent` 핸들러가 이미 작성돼 있었는데, 매니페스트에 `launchMode`가 빠진 탓에 매번 새 액티비티의 `onCreate`만 돌고 이 코드는 한 번도 호출되지 않고 있었다.

```kotlin
// 앱이 떠 있는 동안 들어온 딥링크(ruleup://app/...) 처리. 미등록 path 는 무시된다.
override fun onNewIntent(intent: Intent) {
    super.onNewIntent(intent)
    setIntent(intent) // 이후 getIntent()가 최신 인텐트를 돌려주도록 갱신
    intent.data
        ?.let { resolveNewIntentRoute(it) } // 허용 목록 검증 + NavRoute 변환
        ?.let { navigationHelper.navigateByRoute(it) }
}
```

핸들러 안에서 `setIntent(intent)`까지 호출해 두어야 이후 화면 회전이나 구성 변경 시 `getIntent()`가 옛날 최초 실행 인텐트를 다시 꺼내 중복 이동하는 부작용을 막을 수 있다.

## 재현과 검증은 반드시 앱을 띄워 둔 상태에서

콜드 스타트 상태로만 딥링크를 눌러 보면 첫 인스턴스가 새로 뜨는 경로만 타기 때문에 중복 인스턴스 버그는 절대 잡히지 않는다. 수정 후에는 앱을 미리 실행해 다른 화면까지 이동시켜 둔 상태에서 `adb`로 딥링크 인텐트를 쏘고, 태스크 스택에 `MainActivity`가 정확히 1개만 유지되는지 확인했다.

```bash
# 앱 실행 중 딥링크 발사 후 인스턴스 수 확인
adb shell am start -a android.intent.action.VIEW -d "ruleup://app/watchers/invitation?token=..."
adb shell dumpsys activity activities | grep -c "Hist  #.*MainActivity"  # 1이어야 정상
```

`dumpsys` 카운트가 1로 유지되면서 기존 인스턴스 위에서 곧바로 초대 화면 전환이 일어났고, 웜 스타트 때 간헐적으로 스플래시에 멈춰 있던 현상도 함께 사라졌다. 동시에 이벤트 버스 성격의 싱글톤(`NavigationHelper`)이 다중 구독자 상황에서 신호를 나눠 먹던 구조적 취약점도 확인해 후속 점검 항목으로 챙겨 두었다.

## 참고 자료

- [Tasks and the back stack](https://developer.android.com/guide/components/activities/tasks-and-back-stack) : 태스크와 백스택, launchMode 네 종류의 공식 설명
- [\<activity\> manifest element](https://developer.android.com/guide/topics/manifest/activity-element) : `android:launchMode` 속성 레퍼런스
