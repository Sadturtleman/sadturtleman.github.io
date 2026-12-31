---
title: 온보딩에서 유저 정보와 버전 체크가 꼭 필요한 이유
date: 2026-06-26 20:00:00 +0900
categories: [개발, 설계]
tags: [온보딩, 앱설계, 버전관리, ux]
---

앱 아이콘을 눌렀을 때 곧장 홈 화면부터 그리면 첫 진입은 빨라 보이지만, 실제 운영에 들어가면 뒤따르는 모든 화면이 예외 처리를 떠안게 된다. 이미 서버 스펙이 바뀐 구버전 앱의 API 호출을 입구에서 막을 길이 없고, 약관 재동의나 필수 프로필 입력이 덜 끝난 계정이 메인 화면으로 흘러들어가 화면마다 방어 분기를 중복으로 붙여야 하기 때문이다.

스플래시와 초기 진입 게이트에서 앱 버전과 유저 상태 두 가지를 어떤 순서로 확인하고 왜 기기 정보까지 함께 다루는지 설계 기준을 정리해 둔다.

## 버전 체크를 유저 조회보다 앞단에 두는 이유

모바일 앱은 웹과 달라서 새 버전을 스토어에 배포해도 사용자 기기마다 제각기 다른 구버전이 오랫동안 살아남는다. 보안 취약점이나 결제 버그가 발견된 버전을 즉시 차단해야 할 때도 있고, 하위 호환이 깨진 구버전 API 호출을 막아야 할 때도 있다. 그래서 보통 서버가 내려주는 버전 정책을 세 단계로 나눠 다룬다.

| 구분 | 의미 | 동작 |
|------|------|------|
| `force` | 최소 지원 버전 미만 | 업데이트 전까지 진입 차단 |
| `optional` | 권장 버전 미만 | 안내 후 계속 사용 가능 |
| `ok` | 최신/허용 버전 | 그대로 진입 |

진입 게이트에서는 이 버전 검사를 유저 프로필 조회보다 먼저 실행한다. 이미 `force` 업데이트 대상이라 진입을 막아야 할 구버전 앱이라면, 뒤이어 토큰을 검증하고 구버전 스펙으로 유저 프로필 API를 호출해 봐야 불필요한 에러만 만들 뿐이기 때문이다.

<iframe src="/assets/diagrams/2026-06-26-onboarding-user-version-check.html"
        title="온보딩 진입 게이트 흐름 다이어그램"
        loading="lazy" width="100%" height="600"
        style="border:1px solid var(--main-border-color); border-radius:6px;"></iframe>

> 잘려 보이면 [전체 화면으로 열기](/assets/diagrams/2026-06-26-onboarding-user-version-check.html).
{: .prompt-tip }

## 유저 상태 검증과 기기 정보를 함께 동기화하는 목적

버전 관문을 통과하면 저장된 인증 토큰의 유효성과 유저 상태를 확인한다. 비로그인 사용자에게 마이페이지를 열어 주거나 이미 가입을 마친 사용자에게 가입 화면을 다시 띄우는 잘못된 라우팅을 막고, 필수 약관 동의 여부와 프로필 완성 여부, 권한 등급을 홈 진입 전에 확정하는 단계다.

실제 서비스에서는 이때 계정 ID와 토큰뿐 아니라 국가 코드, 유심(USIM) 기반 통신사 정보, 기기 식별자, OS 버전과 단말 모델 같은 기기 메타데이터를 함께 서버에 동기화하는 경우가 많다.

- 국가 및 통신사 코드(MCC와 MNC, USIM): 기기의 단순 언어(Locale) 설정은 사용자가 임의로 바꿀 수 있어, 유심에서 읽은 국가와 통신사 코드가 서비스 허용 지역 분기나 현지 규제 적용의 더 확실한 근거가 된다.
- 기기 식별자(MAC, 기기 고유 ID 등): 한 계정에 연결된 다중 기기 로그인 관리, 평소와 다른 새 단말 접속 시 추가 인증 요구, 다계정 생성을 통한 이벤트 보상 어뷰징 탐지에 쓰인다.
- 단말 사양(OS 버전, 모델, 해상도): 푸시 토큰 매핑이나 기기 성능에 맞춘 리소스나 폴링 주기 정책을 내려줄 때 활용한다.

다만 이 값들은 개인정보이거나 단말을 특정할 수 있는 민감 데이터에 해당한다. 수집 항목과 목적을 개인정보 처리방침에 명시해 동의를 받아야 하고, 최신 모바일 OS는 하드웨어 MAC 주소를 무작위화하거나 접근 자체를 차단하므로 [플랫폼이 공식 허용하는 범위의 식별자](https://developer.android.com/training/articles/user-data-ids)만 최소한으로 수집해야 GDPR이나 국내 개인정보보호법 위반을 피할 수 있다.

## 진입 게이트 판정 흐름 의사코드

버전 정책 조회부터 유저 검증, 기기 정보 동기화, 권장 업데이트 안내까지의 우선순위를 의사코드로 옮기면 아래와 같다.

```typescript
type GateResult =
  | { type: "force_update" }
  | { type: "optional_update" }
  | { type: "need_login" }
  | { type: "need_onboarding" }
  | { type: "enter_home" };

async function resolveOnboarding(): Promise<GateResult> {
  // 1) 버전 체크가 가장 먼저
  const { minVersion, latestVersion } = await fetchVersionPolicy();
  const current = getAppVersion();

  if (isLower(current, minVersion)) {
    return { type: "force_update" }; // 진입 차단
  }

  // 2) 유저 정보 체크
  const token = await loadAuthToken();
  if (!token || !(await isTokenValid(token))) {
    return { type: "need_login" };
  }

  const user = await fetchUserProfile(token);
  if (!user.agreedTerms || !user.profileCompleted) {
    return { type: "need_onboarding" };
  }

  // 2-1) 기기 정보 수집 후 서버에 동기화 (어뷰징·지역 분기·이상 접속 탐지용)
  const device = {
    deviceId: getDeviceId(),       // 플랫폼 허용 식별자
    countryCode: getSimCountry(),  // 유심 기반 국가 코드 (MCC)
    carrier: getCarrierName(),     // 통신사 (MNC)
    osVersion: getOsVersion(),
    model: getDeviceModel(),
  };
  await syncDeviceInfo(token, device);

  // 3) optional 업데이트는 막지 않고 안내만
  if (isLower(current, latestVersion)) {
    return { type: "optional_update" };
  }

  return { type: "enter_home" };
}
```

주의할 점은 최소 지원 버전(`minVersion`)이나 약관 동의 상태를 클라이언트에 하드코딩한 상수나 로컬 캐시만 믿고 판정해서는 안 된다는 것이다. 클라이언트 상수는 앱을 재배포하기 전까지 긴급 변경이 불가능하고 로컬 값은 위변조될 수 있으므로, 입구 판정은 항상 서버 응답을 기준으로 내려야 운영 중에 강제 업데이트 스위치나 약관 재동의를 즉시 걸 수 있다.

## 참고 자료

- [Version your app](https://developer.android.com/studio/publish/versioning) : 버전 코드와 버전 이름을 나누는 기준
- [In-app updates](https://developer.android.com/guide/playcore/in-app-updates) : Google Play가 제공하는 즉시 및 유연 업데이트 흐름
- [Best practices for unique identifiers](https://developer.android.com/training/articles/user-data-ids) : 용도별로 어떤 기기 식별자를 써야 하는지
