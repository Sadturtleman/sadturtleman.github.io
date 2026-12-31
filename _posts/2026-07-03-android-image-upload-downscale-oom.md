---
title: 안드로이드 이미지 업로드 OOM, 원본을 통째로 메모리에 올리지 마라
date: 2026-07-03 12:00:00 +0900
categories: [개발, 안드로이드]
tags: [android, image, oom, bitmap, exif, performance]
---

갤러리에서 고른 4MB짜리 JPEG 사진 한 장을 그대로 `Bitmap`으로 디코드하면 앱 힙 메모리는 4MB가 아니라 약 48MB가 한 번에 소모된다. 4,000×3,000 픽셀 해상도에 픽셀당 4바이트(`ARGB_8888`)가 곱해지기 때문이다. [RuleUp-ASM/Android](https://github.com/RuleUp-ASM/Android)의 인증 사진 업로드 경로를 점검하다가 원본 스트림을 통째로 메모리에 올리던 코드를 걷어내고, 해상도 선조회와 다운샘플링, EXIF 회전 보정, JPEG 재압축을 거치도록 다시 작성했다.

## `readBytes()`와 원본 디코딩이 저사양 기기를 죽이는 이유

`ContentResolver`에서 이미지 URI를 받아 멀티파트 업로드용 바이트 배열로 바꿀 때 가장 쉽게 짜는 코드는 아래와 같다.

```kotlin
// 안티패턴: 원본 바이트를 통째로 힙에 적재
suspend fun read(uri: Uri): ByteArray =
    withContext(Dispatchers.IO) {
        contentResolver.openInputStream(uri)?.use { it.readBytes() }
            ?: error("이미지를 읽을 수 없습니다")
    }
```

요즘 스마트폰 카메라 원본은 한 장에 4,000×3,000 픽셀, 파일 용량만 5~15MB에 달한다. `readBytes()`는 이 원본 파일 전체를 힙의 연속된 `ByteArray`로 올리고, 여기에 리사이즈나 가공을 하려고 원본 그대로 `Bitmap` 디코딩까지 거치면 파일 압축이 풀리면서 픽셀 수 × 4바이트만큼의 힙을 추가로 요구한다.

```text
4000 × 3000 × 4 byte ≈ 48 MB  (JPEG 파일은 4MB라도, 디코드된 비트맵은 48MB)
```

가용 힙 상한이 빡빡한 저사양 단말에서는 이미 떠 있는 이전 화면 비트맵들 위에 이 48MB 할당이 겹치는 순간 곧바로 `OutOfMemoryError`가 터진다. 습관 인증 사진이나 프로필 업로드에 4,000px 원본 해상도가 필요한 경우는 거의 없고 대개 긴 변 기준 1,080~1,920px이면 충분하다.

## `inJustDecodeBounds`로 크기만 먼저 읽고 다운샘플링하기

큰 비트맵을 일단 힙에 올린 뒤 `Bitmap.createScaledBitmap`으로 줄이면 피크 메모리는 하나도 줄지 않는다. 디코드 시점부터 축소된 픽셀만 메모리에 올리려면 `BitmapFactory.Options`의 두 옵션을 조합해야 한다.

먼저 `inJustDecodeBounds = true`로 픽셀 할당 없이 원본 가로세로 해상도만 읽어 온 뒤, 긴 변이 목표 크기 이하로 들어오는 2의 거듭제곱 배수(`inSampleSize`)를 계산한다.

```kotlin
// 긴 변이 target 이하가 되는 최소 2의 거듭제곱 배수
private fun computeInSampleSize(width: Int, height: Int, target: Int): Int {
    var sample = 1
    var longest = maxOf(width, height)
    while (longest / 2 >= target) {
        longest /= 2
        sample *= 2
    }
    return sample
}
```

`inSampleSize = 4`가 걸리면 가로와 세로가 각각 1/4로 줄어들어 총 픽셀 수는 1/16이 된다. 48MB가 필요하던 원본이 처음부터 3MB짜리 비트맵으로만 힙에 올라오는 셈이다.

## 직접 디코드할 때 따라오는 EXIF 사진 눕힘 문제

원본 바이트를 `readBytes()`로 그대로 서버에 던질 때는 느끼지 못하다가, 클라이언트에서 `BitmapFactory.decodeStream`으로 다시 디코딩해 올리는 순간 반드시 마주치는 부작용이 있다. 세로로 찍은 사진이 서버에 올라간 뒤 옆으로 90도 누워 버리는 현상이다.

대부분의 스마트폰 카메라 앱은 세로 촬영 시 픽셀 데이터 자체는 센서 방향 그대로(가로) 저장하고, 파일 헤더의 EXIF 메타데이터에만 '90도 회전해서 표시하라'는 방향 태그를 기록해 둔다. 원본 파일을 통째로 올릴 때는 그 태그가 살아 있어 뷰어가 알아서 돌려 보여 주지만, `BitmapFactory.decodeStream`은 EXIF 태그를 무시한 채 날것의 픽셀만 읽고 새로 `compress`할 때 기존 EXIF 헤더도 날아간다.

결국 디코딩을 클라이언트가 맡는 순간 EXIF 방향 태그를 직접 읽어 회전과 반전 행렬(`Matrix`)을 적용해 주어야 한다(표준 `android.media.ExifInterface`의 `InputStream` 생성자는 API 24부터 지원되므로 `minSdk`가 24 이상이면 별도 의존성 없이 바로 쓸 수 있다).

```kotlin
private fun Bitmap.applyExifOrientation(orientation: Int): Bitmap {
    val matrix = Matrix()
    when (orientation) {
        ExifInterface.ORIENTATION_ROTATE_90 -> matrix.postRotate(90f)
        ExifInterface.ORIENTATION_ROTATE_180 -> matrix.postRotate(180f)
        ExifInterface.ORIENTATION_ROTATE_270 -> matrix.postRotate(270f)
        ExifInterface.ORIENTATION_FLIP_HORIZONTAL -> matrix.postScale(-1f, 1f)
        ExifInterface.ORIENTATION_FLIP_VERTICAL -> matrix.postScale(1f, -1f)
        else -> return this
    }
    return Bitmap.createBitmap(this, 0, 0, width, height, matrix, true)
}
```

## 다섯 단계를 묶은 최종 업로드 읽기 함수

해상도 조회, 다운샘플 디코드, EXIF 방향 추출 및 회전, JPEG 압축과 비트맵 해제로 이어지는 전체 파이프라인은 다음과 같다.

<iframe src="/assets/diagrams/2026-07-03-android-image-upload-downscale-oom.html"
        title="업로드 전 이미지 읽기 파이프라인 다이어그램"
        loading="lazy" width="100%" height="620"
        style="border:1px solid var(--main-border-color); border-radius:6px;"></iframe>

> 잘려 보이면 [전체 화면으로 열기](/assets/diagrams/2026-07-03-android-image-upload-downscale-oom.html).
{: .prompt-tip }

`InputStream`은 한 번 읽으면 스트림 포인터가 끝으로 이동하므로, 크기 조회와 실제 픽셀 디코드, EXIF 헤더 파싱 단계마다 `openInputStream(uri)`을 새로 열어 `use` 블록으로 닫아 준다. 어느 단계에서도 4,000×3,000 원본 전체 픽셀이 힙에 올라가지 않는다.

```kotlin
suspend fun read(uri: Uri): ByteArray = withContext(Dispatchers.IO) {
    val resolver = context.contentResolver

    // 1) 크기만 먼저
    val bounds = BitmapFactory.Options().apply { inJustDecodeBounds = true }
    resolver.openInputStream(uri)?.use { BitmapFactory.decodeStream(it, null, bounds) }

    // 2~3) 다운샘플 디코드
    val opts = BitmapFactory.Options().apply {
        inSampleSize = computeInSampleSize(bounds.outWidth, bounds.outHeight, MAX_DIMENSION)
    }
    val decoded = resolver.openInputStream(uri)?.use { BitmapFactory.decodeStream(it, null, opts) }
        ?: error("이미지를 읽을 수 없습니다")

    // 4) EXIF 회전 보정
    val orientation = resolver.openInputStream(uri)?.use {
        ExifInterface(it).getAttributeInt(
            ExifInterface.TAG_ORIENTATION, ExifInterface.ORIENTATION_NORMAL,
        )
    } ?: ExifInterface.ORIENTATION_NORMAL
    val oriented = decoded.applyExifOrientation(orientation)

    // 5) JPEG 압축 + 정리
    val out = ByteArrayOutputStream()
    oriented.compress(Bitmap.CompressFormat.JPEG, JPEG_QUALITY, out)
    if (oriented !== decoded) decoded.recycle()
    oriented.recycle()
    out.toByteArray()
}
```

회전이 실제로 적용됐을 때는 `Bitmap.createBitmap`이 새 비트맵 인스턴스를 반환하므로(`oriented !== decoded`), 원본 다운샘플 비트맵(`decoded`)과 회전된 비트맵(`oriented`) 양쪽 모두 압축 직후 `recycle()`을 호출해 저사양 기기에서 네이티브와 힙 메모리가 빠르게 회수되도록 정리했다. 추후 이미지 크롭이나 복잡한 변환 요구사항이 더 붙는다면 Coil이나 Glide의 디코더 파이프라인을 재사용하거나 초고해상도 파노라마 이미지 대응용 `BitmapRegionDecoder` 도입을 검토할 수 있다.

## 참고 자료

- [Loading large bitmaps efficiently](https://developer.android.com/topic/performance/graphics/load-bitmap) : `inJustDecodeBounds` 와 `inSampleSize` 를 쓰는 공식 절차
- [BitmapFactory.Options](https://developer.android.com/reference/android/graphics/BitmapFactory.Options) : 디코드 옵션 레퍼런스
- [ExifInterface](https://developer.android.com/reference/android/media/ExifInterface) : 방향 태그를 포함한 EXIF 속성 읽기
