---
title: "S3 GetPart: 업로드가 끝나기 전에 멀티파트 파트를 읽는다"
description: "Amazon S3에 GetPart API가 추가돼 진행 중인 멀티파트 업로드의 파트를 업로드 완료 전에 읽을 수 있게 됐다. 필요한 권한, 응답의 상태 헤더, 지원되지 않는 조건을 공식 발표와 API 레퍼런스 기준으로 정리했다."
date: 2026-12-02T09:40:00
update: 2026-12-02T09:40:00
tags:
  - AWS
  - DevOps
---

Amazon S3에 `GetPart` API가 생겼다. 멀티파트 업로드 중인 객체의 파트를, `CompleteMultipartUpload`가 호출되기 전에 바로 읽을 수 있다. 지금까지는 업로드가 끝나야 `GetObject`로 읽을 수 있었다. 다만 조건이 꽤 붙어 있다. 11월 29일 이전에 시작한 업로드는 대상이 아니고, SSE-C나 디렉터리 버킷도 안 된다.

> 진행 중인 멀티파트 업로드를 파트 단위로 읽으려면 무엇이 필요하고, 어디서 막히는가?

> 이 글은 11월 29일 AWS What's New 발표, S3 사용자 가이드의 GetPart 절, GetPart API 레퍼런스를 읽고 정리했다.

## 1. 무엇이 추가됐나

발표에 따르면 멀티파트 업로드의 각 파트는 도착하는 즉시 읽을 수 있다. 추가된 건 두 가지다.

| 항목   | 이름                              | 역할                                          |
| ------ | --------------------------------- | --------------------------------------------- |
| API    | `GetPart`                         | 파트 하나 또는 파트 안의 바이트 범위를 읽는다 |
| 이벤트 | `s3:MultipartUpload:PartUploaded` | 파트가 읽을 수 있는 상태가 됐음을 알린다      |

업로드 쪽 흐름은 바뀌지 않는다. 기존 멀티파트 업로드 그대로 두고 읽는 쪽만 `GetPart`를 쓰면 된다. 범용(general purpose) 버킷 기준으로 모든 리전에서 쓸 수 있다. 발표가 든 사용 예는 미디어 수집, 트랜스코딩, 분석, AI 음성 전사다.

이벤트는 S3 Event Notifications나 EventBridge로 받는다. 소비자가 폴링하지 않고 이벤트를 받아 바로 `GetPart`를 부르면 된다.

## 2. 요청과 권한

REST로는 객체 키에 `part`, `partNumber`, `uploadId`를 붙인 GET이다.

```bash
aws s3api get-part \
  --bucket amzn-s3-demo-bucket1 \
  --key folder/my_data \
  --upload-id UploadId \
  --part-number 1 \
  my_downloaded_part
```

사용자 가이드의 CLI 예시 그대로다. 마지막 인자인 출력 파일은 필수다. 이 명령을 쓰려면 AWS CLI와 SDK를 최신 버전으로 올려야 한다. `partNumber`는 1부터 10,000까지다. `Range` 헤더로 파트 안의 일부만 받을 수 있는데, 한 요청에 여러 범위를 넣는 건 지원하지 않는다. 범위 요청이면 응답은 206과 `Content-Range`로 온다.

권한은 의외로 하나가 더 필요하다.

- 버전 관리를 안 하는 버킷은 `s3:GetObject`
- 버전 관리 중인 객체는 `s3:GetObjectVersion`
- 진행 중인 업로드를 읽는 모든 요청에는 추가로 `s3:GetIncompleteUpload`

개인적으로는 세 번째가 가장 걸렸다. 기존 읽기 전용 역할에 `s3:GetObject`만 있다면 완료된 업로드는 읽혀도 진행 중인 업로드에서는 막힌다. 소비자 역할의 IAM 정책부터 손봐야 한다.

## 3. 응답에서 봐야 할 헤더

가장 먼저 볼 건 `x-amz-multipart-upload-status`다.

| 값            | 의미              | 데이터 상태                                   |
| ------------- | ----------------- | --------------------------------------------- |
| `IN_PROGRESS` | 아직 완료 호출 전 | 같은 파트 번호로 다시 올리면 덮어써질 수 있다 |
| `COMPLETED`   | 업로드 완료       | 바뀌지 않고, 전체 객체가 존재한다             |

`IN_PROGRESS`일 때 읽은 데이터는 확정본이 아니다. 업로더가 재시도하면서 같은 파트를 다시 올리면 내용이 바뀔 수 있다. 소비자가 읽은 결과를 바로 최종본으로 저장하는 구조라면, 이 상태값과 `ETag`를 같이 남겨 두고 완료 후 한 번 더 맞춰 보는 편이 안전하다.

체크섬이 필요하면 요청에 `x-amz-checksum-mode: ENABLED`를 넣는다. 그래야 응답에 `x-amz-checksum-*` 헤더가 붙는다. CRC32, CRC32C, SHA-1, SHA-256은 업로드할 때 체크섬을 같이 보낸 경우에만 나온다.

## 4. 쓸 수 없는 경우

API 레퍼런스와 사용자 가이드에 적힌 제약을 모으면 이렇다.

- **2026년 11월 29일 00:00 UTC 이후 시작한 멀티파트 업로드만** 대상이다. 그 전에 시작해 아직 안 끝난 업로드는 읽을 수 없다.
- S3 on Outposts, 디렉터리 버킷, Access Point로는 호출할 수 없다.
- SSE-C로 암호화한 객체는 지원하지 않는다. SSE-S3, SSE-KMS, DSSE-KMS 객체에 `x-amz-server-side-encryption` 헤더를 넣어 요청하면 400이 난다.
- 파트 번호가 연속되지 않은 채로 완료된 업로드는 지원하지 않는다. 이 경우는 `GetObject`를 쓴다.
- 완료된 업로드가 GLACIER, DEEP_ARCHIVE, INTELLIGENT_TIERING 스토리지 클래스이면 지원하지 않는다.

`NoSuchPart`(404)는 아직 그 파트가 안 올라왔거나 번호가 범위를 넘은 경우다. `NoSuchUpload`(404)는 업로드 ID가 틀렸거나, 업로드가 중단 또는 완료된 경우다. 앞의 것은 잠시 뒤 재시도할 대상이고, 뒤의 것은 완료됐다면 `GetObject`로 넘어가야 하는 신호다.

### 점검 목록

- [ ] 소비자 IAM 역할에 `s3:GetIncompleteUpload`를 추가했는가
- [ ] CLI와 SDK를 `get-part`가 있는 버전으로 올렸는가
- [ ] 대상 버킷이 범용 버킷이고 SSE-C를 쓰지 않는가
- [ ] `IN_PROGRESS` 상태에서 읽은 파트가 덮어써질 수 있음을 처리하는가
- [ ] `NoSuchPart`와 `NoSuchUpload`를 다르게 다루는가

## 참고 자료

- [Amazon S3 now supports reading parts of multipart uploads in progress](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-s3-supports-reading-parts-multipart-uploads/)
- [Downloading objects: GetPart (Amazon S3 User Guide)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/download-objects.html#download-object-and-mpu-parts)
- [GetPart API Reference](https://docs.aws.amazon.com/AmazonS3/latest/API/API_GetPart.html)
