---
title: "썸네일로 바꿨는데 70ms밖에 안 줄었다"
date: 2026-09-30 13:30:00 +0900
categories: [개발, 성능]
tags: [performance, android, network, profiling, coil]
mermaid: true
---

[RuleUp-ASM/Android](https://github.com/RuleUp-ASM/Android) 마이페이지의 로딩 구성을 뜯어보니 화면이 쓸 수 있게 되기까지(TTI) 걸리는 시간의 78%를 프로필 사진 한 장이 차지하고 있었다. 서버에서 내려받는 파일은 1500×2000 해상도의 454KB 촬영 원본이었다. 화면의 48dp짜리 작은 원 하나를 채우려고 필요한 픽셀의 100배가 넘는 원본을 받고 있었으니, 썸네일로 줄이는 게 1순위 해법이라고 확신했다.

막상 256px(20KB)짜리 썸네일을 내려준다고 가정하고 다시 측정해 보니 p95는 1,135ms에서 1,065ms로 70ms, 비율로는 6%밖에 줄지 않았다. 반대로 454KB 원본 크기는 그대로 둔 채 요청이 오가는 경로만 바꿨을 때는 35%가 단축됐다. 이미지 용량만 의심하다가 놓쳤던 네트워크 왕복 비용과 측정 방식의 함정을 기록해 둔다.

## 이미지 로딩까지 포함해 TTI 구간 다시 자르기

기존 앱의 TTI 계측은 API 데이터가 도착하고 두 프레임 뒤를 완료 시점으로 잡고 있어서, 정작 가장 늦게 뜨는 프로필 이미지는 측정에서 빠져 있었다. 화면 진입부터 실제 사용 가능 시점까지를 네 구간의 합으로 다시 정의했다.

```mermaid
flowchart LR
    A[화면 진입] -->|VIEW_CREATE| B[첫 그리기 준비 끝]
    B -->|BACKEND| C[서버 응답 도착]
    C -->|VIEW_BINDING| D[데이터가 실제로 그려짐]
    C -->|BIG_PART_LOADING| E[프로필 사진 로딩 끝]
```

서버 응답 구간(`BACKEND`)은 로딩 상태 플래그가 `false`로 바뀐 리컴포지션 시점에 닫고, 데이터 렌더링 구간(`VIEW_BINDING`)은 실제 데이터 영역의 첫 `draw` 시점에 닫도록 Compose의 [Modifier.Node](https://developer.android.com/develop/ui/compose/custom-modifiers)로 구현했다. `drawContent()` 직후에 콜백을 호출해 UI 스레드가 첫 프레임을 그린 시각을 정확히 찍는다.

```kotlin
// 데이터 영역에 붙이면 첫 draw 에서 "그려짐" 구간을 닫는다
fun Modifier.ttiContentDrawn(): Modifier = this then TtiContentDrawnElement

private class TtiContentDrawnNode :
    Modifier.Node(),
    DrawModifierNode,
    CompositionLocalConsumerModifierNode {
    override fun ContentDrawScope.draw() {
        drawContent()
        currentValueOf(LocalTtiPage)?.contentDrawn()
    }
}
```

큰 이미지 구간(`BIG_PART_LOADING`)은 이미지 컴포넌트가 마운트될 때 스스로 구간을 열고, 이미지 로더의 성공과 실패 콜백에서 닫게 했다. 이미지가 없는 화면에서는 등록 자체가 일어나지 않으니 0ms로 통과한다.

```kotlin
val onImageSettled = rememberTtiLargeContent()
AsyncImage(
    model = home.profileImageUrl,
    contentDescription = "프로필 이미지",
    onSuccess = { onImageSettled() },
    onError = { onImageSettled() },
)
```

이 계측을 심고 콜드 스타트(앱 프로세스를 완전히 종료해 메모리 캐시도 기존 HTTP 연결도 없는 상태)를 30회 반복했다. 사진을 처음 보는 사용자 조건에 맞추려고 매 회차마다 디스크 이미지 캐시도 함께 지웠고, 평균 대신 느린 쪽 체감에 가까운 p95(30회 측정값을 느린 순으로 세웠을 때 뒤에서 두 번째 값)를 기준으로 삼았다. 첫 측정에서 전체 TTI p95는 1,496ms였고 그중 사진 구간이 78%를 먹었다.

반면 디스크 캐시를 지우지 않고 재측정하면 사진 구간은 22~30ms로 뚝 떨어졌다. 로컬 파일을 읽어 비트맵으로 디코딩하는 비용은 미미하고, 수백 ms가 전부 네트워크 구간에서 새고 있다는 뜻이었다.

## 썸네일 가설이 빗나간 순간과 시간대 노이즈

원인이 네트워크라는 걸 확인한 직후 파일을 열어 봤더니 1500×2000, 454KB였다. 볼 것도 없이 파일 용량 탓이라고 단정하고 개선 우선순위 맨 위에 썸네일 생성을 올려 뒀다.

검증용으로 같은 이미지를 가로세로 256px(20KB)로 줄여 동일 경로에 올린 뒤 임시 빌드로 30번을 다시 돌렸다. 용량을 20분의 1로 깎았는데도 전체 p95는 1,135ms에서 1,065ms로 70ms 줄어드는 데 그쳤고, 사진 구간의 최솟값은 단 한 번도 354ms 아래로 내려가지 않았다. 바이트 크기와 무관하게 요청마다 고정으로 붙는 바닥 비용이 있었다.

여기서 측정 방법의 허점도 하나 드러났다. 아무것도 바꾸지 않은 같은 454KB 원본 시나리오를 40분 간격으로 두 번 쟀더니 p95가 첫 번엔 1,496ms, 두 번째엔 1,135ms로 360ms 넘게 흔들렸다. 시간대에 따른 망 상태 변동 폭이 내가 검증하려는 개선 폭(70ms)보다 훨씬 컸다. A 시나리오를 30번 몰아서 재고 그다음 B를 30번 몰아서 재는 방식으로는 코드가 만든 차이인지 그 시간대 네트워크 사정인지 가려낼 수가 없었다.

## 다섯 가지 시나리오를 한 바퀴씩 번갈아 재기

시간대 편차를 상쇄하려고 측정 스크립트부터 고쳤다. 하나의 빌드에 외부 제어 파일로 이미지 경로와 클라이언트 설정을 바꾸는 스위치를 심고, 한 라운드 안에서 시나리오 다섯 개를 한 번씩 교차 실행하는 루프를 30바퀴(총 150회) 돌렸다. 특정 시점에 망이 느려지면 다섯 시나리오가 공평하게 같이 영향을 받는다.

```bash
# 한 바퀴에 시나리오 A~E 를 한 번씩, 30바퀴. 매 회 콜드 스타트 + 이미지 캐시 삭제
for round in $(seq 1 30); do
  for s in A B C D E; do
    adb shell am force-stop "$PKG"
    adb shell run-as "$PKG" rm -rf cache/coil3_disk_cache
    set_scenario "$s"          # 앱 전용 폴더의 제어 파일로 이미지 주소·연결 방식을 바꾼다
    adb logcat -c
    adb shell am start -n "$PKG/.MainActivity" --es deeplink "app://me"
    wait_for_tti_log "$s" "$round"   # 로그캣에서 이번 회차 TTI 한 줄을 받아 적는다
  done
done
```

비교 테이블에 올린 다섯 시나리오는 다음과 같다.

| 시나리오 | 사진을 받는 방식 | 파일 |
|---|---|---|
| 기준 | API 주소 → 302 리다이렉트 → 파일 저장소 | 454KB |
| ② 리다이렉트 제거 | 서명된 저장소 주소로 바로 | 454KB |
| ③ CDN | 서울 엣지 캐시에서 바로 | 446KB |
| ④ 연결 공유 | 기준과 같은 주소, 이미지 로더가 앱의 HTTP 연결을 같이 씀 | 454KB |
| ①+③ | CDN 에서 썸네일 | 17KB |

③과 ①+③ 시나리오는 실제 사용자 프로필 사진을 퍼블릭 CDN에 올릴 수 없어 용량이 비슷한 공개 풍경 이미지로 대체해 측정했다.

## 실측 결과: 용량 대신 왕복을 줄이자 35%가 깎였다

총 150회 실행 중 149회가 유효하게 수집됐다(④ 시나리오 1회는 20초 타임아웃 안에 로그가 찍히지 않아 제외했다).

| 시나리오 | 사진 구간 p50 | 전체 p95 | 기준 대비 |
|---|---|---|---|
| 기준 | 534ms | 955ms | |
| ② 리다이렉트 제거 | 201ms | 617ms | −338ms (35%) |
| ③ CDN | 147ms | 634ms | −321ms (34%) |
| ④ 연결 공유 | 369ms | 801ms | −154ms (16%) |
| ①+③ CDN 썸네일 | 88ms | 441ms | −514ms (54%) |

②번 시나리오는 454KB 원본을 그대로 받으면서도 중간 경로만 줄였는데 사진 구간 p50이 534ms에서 201ms로 줄고 전체 p95가 338ms(35%) 내려갔다. 기존 구조에서 어디에 시간을 뺏기고 있었는지는 요청 시퀀스를 펼쳐 보면 바로 드러난다.

<iframe src="/assets/diagrams/2026-09-30-image-latency-is-round-trips-1.html"
        title="지금 경로: 사진 한 장에 왕복 두 번이 드는 시퀀스 다이어그램"
        loading="lazy" width="100%" height="520"
        style="border:1px solid var(--main-border-color); border-radius:6px;"></iframe>

> 잘려 보이면 [전체 화면으로 열기](/assets/diagrams/2026-09-30-image-latency-is-round-trips-1.html).
{: .prompt-tip }

마이페이지 API 응답에 담긴 이미지 URL로 요청을 보내면 이미지 바이트가 바로 내려오지 않고 `302 Found` 응답이 먼저 온다. API 서버가 요청을 받을 때마다 오브젝트 스토리지용 [서명된 임시 URL(Presigned URL)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/ShareObjectPreSignedURL.html)을 새로 발급해 리다이렉트시키는 구조였다. 이 302 응답에는 `cache-control: no-store` 헤더가 붙어 있어 앞단 Cloudflare도 캐시를 건너뛰고(`cf-cache-status: BYPASS`, [원본 헤더에 의한 캐시 우회](https://developers.cloudflare.com/cache/concepts/cache-responses/)), 클라이언트는 302를 받아 든 뒤에야 스토리지 호스트와 새 TLS 연결을 맺어 사진을 받아 오고 있었다.

②번(API 응답 시점에 미리 서명된 스토리지 URL을 내려줌)과 ③번(고정 URL을 서울 CDN 엣지 캐시에서 바로 서빙)은 모두 이 두 번의 호스트 왕복을 한 번으로 합친다.

<iframe src="/assets/diagrams/2026-09-30-image-latency-is-round-trips-2.html"
        title="개선 경로: 저장소 직접 요청과 CDN 캐시 히트 시퀀스 다이어그램"
        loading="lazy" width="100%" height="520"
        style="border:1px solid var(--main-border-color); border-radius:6px;"></iframe>

> 잘려 보이면 [전체 화면으로 열기](/assets/diagrams/2026-09-30-image-latency-is-round-trips-2.html).
{: .prompt-tip }

로컬 맥북에서 curl의 [`-w` 포맷](https://everything.curl.dev/usingcurl/verbose/writeout.html)으로 찍어 봐도 똑같은 숫자가 확인됐다.

```bash
# 리다이렉트 한 번에 걸리는 시간과 전체 시간을 따로 본다
curl -sL -o /dev/null \
  -w "redirect=%{time_redirect} total=%{time_total} size=%{size_download}\n" \
  "https://api.example.com/files/<id>.jpg"
# redirect=0.279215 total=0.541683 size=453665
```

파일이 454KB든 20KB든 앞단의 302 리다이렉트 한 번에만 매번 250~280ms가 고정으로 소모되고 있었다.

헤더를 뜯어보다가 예상치 못한 병목도 하나 더 찾았다. Cloudflare의 [`/cdn-cgi/trace`](https://developers.cloudflare.com/fundamentals/reference/cdn-cgi-endpoint/)로 접속 엣지를 조회해 보니 한국에서 보낸 API 요청이 `colo=HKG`, 즉 홍콩 엣지로 라우팅되고 있었다. 서울 리전에 있는 스토리지나 이미지 CDN과는 연결 수립에 약 15ms면 끝나는데, API 앞단 호스트와는 핸드셰이크 한 번에 46~70ms가 걸렸다. 사진뿐 아니라 앱의 모든 일반 API 요청이 매번 치르고 있던 비용이었다.

결국 썸네일이 무의미했던 게 아니라 적용 순서가 뒤바뀌어 있었다. CDN으로 수백 ms짜리 왕복 고정비를 걷어 낸 뒤 17KB 썸네일을 얹은 ①+③ 시나리오에서는 사진 구간 p50이 147ms에서 88ms로 한 번 더 반토막 나며 전체 p95가 441ms(−54%)까지 내려왔다. 빠른 Wi-Fi 환경에서 측정한 값이라 전송 시간 비중이 작았지만, 대역폭이 좁은 셀룰러 음영 지역이나 한 화면에 수십 장을 띄우는 피드 목록에서는 왕복을 줄인 뒤 썸네일 용량 절감 폭이 훨씬 크게 체감될 것이다.

## 서버 변경 없이 클라이언트 단독으로 먼저 깎은 154ms

②번과 ③번은 백엔드 응답 스펙이나 인프라 구성을 함께 손봐야 한다. 당장 안드로이드 앱 단독으로 배포할 수 있는 개선은 ④번(커넥션 풀 공유)이었다.

이미지 로더인 [Coil](https://coil-kt.github.io/coil/network/)은 별도 설정을 주지 않으면 내부에서 자체 `OkHttpClient`를 새로 생성한다. 마이페이지 진입 직후 앱의 기본 `OkHttpClient`가 이미 API 서버(홍콩 엣지)와 TLS 연결을 맺어 두었는데도, 바로 이어지는 프로필 이미지 302 요청 때 Coil이 홍콩 엣지와 처음부터 새 핸드셰이크를 맺고 있었던 셈이다.

```kotlin
// 앱의 OkHttpClient 에서 연결 풀만 공유하는 이미지 전용 클라이언트
val imageClient = appOkHttpClient.newBuilder()
    .apply { interceptors().clear() }     // 인증·로깅 인터셉터는 이미지 요청에 필요 없다
    .authenticator(Authenticator.NONE)
    .build()

SingletonImageLoader.setSafe { context ->
    ImageLoader.Builder(context)
        .components { add(OkHttpNetworkFetcherFactory(callFactory = { imageClient })) }
        .build()
}
```

`newBuilder()`로 커넥션 풀만 공유하고 불필요한 인증과 로깅 인터셉터를 비운 전용 클라이언트를 Coil에 물려 주자 전체 p95가 154ms(16%) 줄었다. 애초엔 수십 ms 정도만 아낄 줄 알았는데, 재사용하게 된 연결이 하필 지연이 큰 홍콩 엣지 구간이라 체감 이득이 컸다.

> Coil 3은 기본적으로 응답의 `Cache-Control` 헤더를 따르지 않고 [내려받은 이미지를 항상 디스크 캐시에 적재한다](https://coil-kt.github.io/coil/network/). 302 응답이 `no-store`인데도 두 번째 방문부터 사진이 25ms 안팎으로 떴던 이유다. 즉 이번 병목은 신규 진입, 캐시 만료나 삭제 직후, 프로필 사진을 막 변경한 직후에 집중된다.
{: .prompt-info }

지난번 웹뷰 앱에서 겪었던 [느릴 때는 코드보다 네트워크를 먼저 갈라 봐라](/posts/measure-network-before-blaming-code/)의 연장선에 있는 삽질이었다. 그때는 코드 시간과 네트워크 시간을 가르는 데서 멈췄다면, 이번에는 네트워크 시간 안에서도 페이로드 전송 시간보다 리다이렉트나 핸드셰이크 같은 왕복 횟수를 먼저 세어 봐야 한다는 점을 숫자로 확인했다.

## 참고 자료

- [Compose: Create custom modifiers (Modifier.Node, DrawModifierNode)](https://developer.android.com/develop/ui/compose/custom-modifiers)
- [Coil: Network images (custom OkHttpClient, Cache-Control)](https://coil-kt.github.io/coil/network/)
- [Coil: Image Loaders](https://coil-kt.github.io/coil/image_loaders/)
- [Amazon S3: Sharing objects with presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/ShareObjectPreSignedURL.html)
- [Cloudflare: Cache responses (cf-cache-status)](https://developers.cloudflare.com/cache/concepts/cache-responses/)
- [Cloudflare: /cdn-cgi/ endpoint](https://developers.cloudflare.com/fundamentals/reference/cdn-cgi-endpoint/)
- [Everything curl: --write-out](https://everything.curl.dev/usingcurl/verbose/writeout.html)
- [Android: App startup time](https://developer.android.com/topic/performance/vitals/launch-time)
