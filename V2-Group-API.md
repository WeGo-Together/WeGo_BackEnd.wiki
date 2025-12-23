## 📘 Group API (V2) 명세서

## 1. 모임 이미지 사전 업로드 (Pre-upload)

### **POST /api/v2/groups/images/upload**

모임 생성 또는 수정 전에 **이미지를 사전 업로드**하는 API입니다. <br />
 업로드된 파일은 즉시 저장소(S3)에 업로드되며, 서버는 업로드 결과로 **imageKey + 리사이즈된 URL 세트(440x240, 100x100)** 를 반환합니다. <br />

이 API에서 발급된 `imageKey`는 이후 **모임 생성 / 모임 수정에서만 1회 사용 가능(consumed)합니다.**

------

### 📥 Request

**Headers**

| 이름          | 값                  |
| ------------- | ------------------- |
| Authorization | Bearer {JWT}        |
| Content-Type  | multipart/form-data |

**Body (multipart/form-data)**

| 필드명 | 타입   | 필수 | 설명                                 |
| ------ | ------ | ---- | ------------------------------------ |
| images | File[] | O    | 업로드할 이미지 파일 목록 (최대 3장) |

**업로드 정책**

- 이미지 개수는 **최대 3장**
- 업로드된 이미지는 서버에서 **WEBP 포맷**으로 변환됩니다.
- 서버는 업로드된 이미지 1장당 아래 2가지 변형(Variant)을 생성합니다.
  - **CARD**: 440x240 (WEBP)
  - **THUMBNAIL**: 100x100 (WEBP)

**Example Request**

```json
POST /api/v2/groups/images/upload
Content-Type: multipart/form-data
Authorization: Bearer {JWT}

images: [file1, file2]
```

------

### 📤 Response (201 Created)

```json
{
  "status": 201,
  "success": true,
  "data": {
    "images": [
      {
        "imageKey": "8f982cf4-42a3-4bad-b1d8-e870026bd013",
        "sortOrder": 0,
        "imageUrl440x240": "https://we-go-bucket.s3.ap-northeast-2.amazonaws.com/20251222141747_0_8f982cf4-42a3-4bad-b1d8-e870026bd013_440x240.webp",
        "imageUrl100x100": "https://we-go-bucket.s3.ap-northeast-2.amazonaws.com/20251222141747_0_8f982cf4-42a3-4bad-b1d8-e870026bd013_100x100.webp"
      },
      {
        "imageKey": "e7e36318-b34d-41d4-aaed-c200e0db6fc4",
        "sortOrder": 1,
        "imageUrl440x240": "https://we-go-bucket.s3.ap-northeast-2.amazonaws.com/20251222141748_1_e7e36318-b34d-41d4-aaed-c200e0db6fc4_440x240.webp",
        "imageUrl100x100": "https://we-go-bucket.s3.ap-northeast-2.amazonaws.com/20251222141748_1_e7e36318-b34d-41d4-aaed-c200e0db6fc4_100x100.webp"
      }
    ]
  }
}
```

------

**📌 Response 모델**

**PreUploadGroupImageV2Response**

| 필드   | 타입                        | 설명                    |
| ------ | --------------------------- | ----------------------- |
| images | PreUploadGroupImageV2Item[] | 업로드 결과 이미지 목록 |

**PreUploadGroupImageV2Item**

| 필드            | 타입    | 설명                               |
| --------------- | ------- | ---------------------------------- |
| imageKey        | String  | 이후 create/update에서 사용하는 키 |
| sortOrder       | Integer | 업로드 요청 내 이미지 순서(0부터)  |
| imageUrl440x240 | String  | 카드용 이미지 URL                  |
| imageUrl100x100 | String  | 썸네일 이미지 URL                  |

------

**🧾 정책 및 주의사항 (필독)**

1. **imageKey는 “사전 업로드 결과 키”입니다.**

- 모임 생성/수정 시 서버는 imageKey를 통해 “서버가 보증한 URL 세트”를 확정 등록합니다.

1. **유효기간(TTL)은 2시간입니다.**

- 2시간이 지나면 해당 imageKey는 서버에서 찾을 수 없어 사용 불가합니다.

1. **업로더만 사용할 수 있습니다.**

- imageKey에는 uploaderId가 저장됩니다.
- 모임 생성/수정 요청자와 uploaderId가 다르면 오류가 발생합니다.

1. **imageKey는 1회성(consumed)입니다.**

- 모임 생성/수정에서 사용되는 순간 Redis에서 **조회 후 삭제(getAndDelete)** 됩니다.
- 같은 imageKey를 여러 번 사용하거나, 다른 모임에 재사용할 수 없습니다.

1. **최대 업로드 3장 제한**

- 4장 이상 업로드 요청 시 오류로 처리됩니다.

------

**❗ 오류 케이스 (예상 시나리오)**

> 아래 항목은 “정책상 반드시 실패해야 하는 경우”를 정리한 것입니다.
> (에러코드/응답 포맷은 프로젝트 공통 규격에 맞춰 통일합니다.)

- **401 Unauthorized**: JWT가 없거나 유효하지 않은 경우
- **400 Bad Request**: multipart 요청 형식이 올바르지 않은 경우
- **409 Conflict 또는 400 정책 오류**: 이미지가 3장을 초과한 경우 (예: `IMAGE_UPLOAD_EXCEED`)



## 2. 모임 생성

### **POST /api/v2/groups/create**

사전 업로드된 이미지(`imageKey`)를 사용하여 **새로운 모임을 생성**하는 API입니다. <br />
 모임 생성에 성공하면, 요청자는 자동으로 **HOST 역할 + ATTEND 상태**로 모임에 참여합니다. <br />

또한 운영 안정성을 위해, 같은 사용자가 연속으로 모임을 생성하지 못하도록 **생성 쿨다운 정책**이 적용됩니다.

------

### 📥 Request

**Headers**

| 이름          | 값               |
| ------------- | ---------------- |
| Authorization | Bearer {JWT}     |
| Content-Type  | application/json |

**Body – CreateGroupV2Request (Example)**

```json
{
  "title": "강남에서 하는 자바 스터디 - PNG/JPG 테스트",
  "location": "서울 강남구",
  "joinPolicy": "FREE",
  "locationDetail": "강남역 2번 출구 근처 카페",
  "startTime": "2026-12-10T19:00:00",
  "endTime": "2026-12-10T21:00:00",
  "tags": [
    "자바",
    "백엔드",
    "스터디"
  ],
  "description": "PNG/JPG 업로드 후 imageKey를 이용해서 모임을 생성하는 테스트입니다.",
  "maxParticipants": 12,
  "images": [
    {
      "sortOrder": 1,
      "imageKey": "{{img0_key}}"
    },
    {
      "sortOrder": 2,
      "imageKey": "{{img1_key}}"
    }
  ]
}
```

------

**✅ 요청 필드 설명**

| 필드            | 타입                        | 필수 | 설명                                 |
| --------------- | --------------------------- | ---- | ------------------------------------ |
| title           | String                      | O    | 모임 제목 (1~50자)                   |
| location        | String                      | O    | 모임 위치(필수)                      |
| joinPolicy      | String                      | O    | 모임 정책                            |
| locationDetail  | String                      | X    | 상세 위치                            |
| startTime       | LocalDateTime               | O    | 시작 시간(현재 이후)                 |
| endTime         | LocalDateTime               | X    | 종료 시간(현재 이후, startTime 이후) |
| tags            | String[]                    | X    | 태그(최대 10개, 중복 불가)           |
| description     | String                      | O    | 모임 설명(1~300자)                   |
| maxParticipants | Integer                     | O    | 최대 인원(2~12)                      |
| images          | CreateGroupImageV2Request[] | X    | 사전 업로드 이미지 목록(최대 3장)    |

**CreateGroupImageV2Request**

| 필드      | 타입    | 필수 | 설명                                                        |
| --------- | ------- | ---- | ----------------------------------------------------------- |
| imageKey  | String  | O    | 사전 업로드로 발급된 imageKey                               |
| sortOrder | Integer | X    | 이미지 순서(0 이상). 없으면 서버가 요청 순서대로 0부터 부여 |

------

**🧾 이미지 등록 정책 (생성 시)**

- `images`는 **선택**입니다. (없어도 모임 생성 가능)
- 이미지가 있다면 최대 **3장**까지 가능
- 각 이미지 항목은 반드시 `imageKey`가 필요
- `sortOrder`는 선택이며,
  - 값이 오면 해당 값을 사용
  - 없으면 서버가 요청 순서대로 **0,1,2… 자동 부여**
- `imageKey`는 사전 업로드에서 발급된 값이어야 하며,
  - **업로더(uploaderId)가 요청자와 동일**해야 함
  - 생성 과정에서 **consume(1회 사용 후 삭제)** 됨

------

**🧾 태그 정책 (생성 시)**

- `tags`는 선택입니다.
- 전달된 태그는 “찾거나 없으면 생성(findOrCreate)”되어 모임에 연결됩니다.
- 정책상 문서에서 강제해야 하는 기준(추천):
  - 최대 10개
  - 중복 금지
  - 공백 문자열 제외 및 trim 처리

------

### **📤 Response (201 Created)**

```json
{
  "status": 201,
  "success": true,
  "data": {
    "id": 2,
    "title": "A,B 이미지 모임",
    "joinPolicy": "FREE",
    "status": "RECRUITING",
    "address": {
      "location": "서울 강남구",
      "locationDetail": "어딘가"
    },
    "startTime": "2026-12-10T19:00:00",
    "endTime": "2026-12-10T21:00:00",
    "tags": [
      "스터디",
      "자바"
    ],
    "description": "A 대표, B 보조",
    "participantCount": 1,
    "maxParticipants": 12,
    "createdBy": {
      "userId": 102,
      "nickName": "Beemo",
      "profileImage": null,
      "profileMessage": null
    },
    "myMembership": {
      "groupUserId": 2,
      "userId": 102,
      "role": "HOST",
      "status": "ATTEND",
      "joinedAt": "2025-12-23T17:07:35.269796",
      "leftAt": null
    },
    "createdAt": "2025-12-23T17:07:35.2783251",
    "updatedAt": "2025-12-23T17:07:35.2783251",
    "images": [
      {
        "groupImageId": 5,
        "imageKey": "1624e5ec-843d-477d-afb0-9bea75a4f9d3",
        "sortOrder": 0,
        "variants": [
          {
            "variantId": 9,
            "type": "CARD_440_240",
            "width": 440,
            "height": 240,
            "format": "WEBP",
            "imageUrl": "https://we-go-bucket.s3.ap-northeast-2.amazonaws.com/20251223170731_0_1624e5ec-843d-477d-afb0-9bea75a4f9d3_440x240.webp"
          },
          {
            "variantId": 10,
            "type": "THUMBNAIL_100_100",
            "width": 100,
            "height": 100,
            "format": "WEBP",
            "imageUrl": "https://we-go-bucket.s3.ap-northeast-2.amazonaws.com/20251223170731_0_1624e5ec-843d-477d-afb0-9bea75a4f9d3_100x100.webp"
          }
        ]
      },
      {
        "groupImageId": 6,
        "imageKey": "61ea9088-596d-415e-9ba4-8f0a3bf69e3f",
        "sortOrder": 1,
        "variants": [
          {
            "variantId": 11,
            "type": "CARD_440_240",
            "width": 440,
            "height": 240,
            "format": "WEBP",
            "imageUrl": "https://we-go-bucket.s3.ap-northeast-2.amazonaws.com/20251223170731_1_61ea9088-596d-415e-9ba4-8f0a3bf69e3f_440x240.webp"
          },
          {
            "variantId": 12,
            "type": "THUMBNAIL_100_100",
            "width": 100,
            "height": 100,
            "format": "WEBP",
            "imageUrl": "https://we-go-bucket.s3.ap-northeast-2.amazonaws.com/20251223170731_1_61ea9088-596d-415e-9ba4-8f0a3bf69e3f_100x100.webp"
          }
        ]
      }
    ]
  }
}
```

------

**📌 Response 모델 요약**

- 생성 성공 시 모임은 기본적으로 `status = RECRUITING`
- `participantCount`는 생성자(HOST) 1명 포함
- `myMembership`는 항상 HOST/ATTEND로 내려감
- `images`는 등록한 이미지가 있으면 variants 포함으로 반환됨

------

**🧾 특징 및 주의사항**

1. **생성 쿨다운 정책**

- 같은 사용자는 연속으로 모임을 만들 수 없습니다.
- 쿨다운 중 재시도하면 오류가 발생합니다.
- **모임 생성 트랜잭션이 실패(롤백)되면 쿨다운도 해제**됩니다.

1. **이미지 pre-upload는 생성 시 consume됩니다**

- 같은 `imageKey`는 재사용 불가합니다.
- 이미 사용된 key거나 만료된 key는 등록할 수 없습니다.

1. **호스트 자동 참여**

- 모임 생성자는 자동으로 `GroupUser(HOST, ATTEND)`로 생성됩니다.

------

**❗ 오류 케이스 (대표 시나리오)**

- **401 Unauthorized**: 인증 실패

- **400 Bad Request**: 유효성 검증 실패 (예: title 공백, maxParticipants 범위 초과 등)

- **404 Not Found**: 사용자(호스트) 조회 실패

- **409 Conflict**: 생성 쿨다운 활성화

- **409/400 정책 오류**:

  - pre-upload 이미지 키를 찾을 수 없음(만료/이미 사용됨 포함)
  - 업로더 불일치(다른 사람이 올린 imageKey 사용)
  - 이미지 3장 초과

  

## 3. 모임 상세 조회

### **GET /api/v2/groups/{groupId}**

특정 모임의 **상세 정보**를 조회하는 API입니다. <br />
 비로그인 사용자도 조회할 수 있으며, 로그인 여부/조회자 권한(호스트 여부)에 따라 응답의 일부 정책이 달라집니다.

- **로그인 사용자**: `myMembership`(내 참여 정보) 제공
- **호스트(HOST)**: `joinedMembers`에 **모든 멤버(ATTEND, LEFT, KICKED, BANNED)** 노출
- **호스트가 아닌 사용자/비로그인**: `joinedMembers`에 **ATTEND 상태만** 노출

------

### **📥 Request**

### **GET /api/v2/groups/{groupId}**

**Headers (선택)**

> 비로그인 조회도 가능하므로 Authorization은 선택입니다.

| 이름          | 값           | 필수 |
| ------------- | ------------ | ---- |
| Authorization | Bearer {JWT} | X    |

**Path Variables**

| 이름    | 타입 | 필수 | 설명           |
| ------- | ---- | ---- | -------------- |
| groupId | Long | O    | 조회할 모임 ID |

**Example Request**

```json
GET /api/v2/groups/10
Authorization: Bearer {JWT}   // 로그인 시에만
```

------

### **📤 Response (200 OK)**

```json
{
  "status": 200,
  "success": true,
  "data": {
    "id": 1,
    "title": "참여 취소 테스트용 자바 스터디",
    "joinPolicy": "FREE",
    "status": "RECRUITING",
    "address": {
      "location": "서울 서초구",
      "locationDetail": "교대역 1번 출구 근처 카페"
    },
    "startTime": "2026-12-20T19:00:00",
    "endTime": "2026-12-20T21:00:00",
    "images": [
      {
        "groupImageId": 1,
        "imageKey": "12a420df-708e-43d3-8689-8b92b5b99419",
        "sortOrder": 0,
        "variants": [
          {
            "variantId": 1,
            "type": "CARD_440_240",
            "width": 440,
            "height": 240,
            "format": "WEBP",
            "imageUrl": "https://we-go-bucket.s3.ap-northeast-2.amazonaws.com/20251223172948_0_12a420df-708e-43d3-8689-8b92b5b99419_440x240.webp"
          },
          {
            "variantId": 2,
            "type": "THUMBNAIL_100_100",
            "width": 100,
            "height": 100,
            "format": "WEBP",
            "imageUrl": "https://we-go-bucket.s3.ap-northeast-2.amazonaws.com/20251223172948_0_12a420df-708e-43d3-8689-8b92b5b99419_100x100.webp"
          }
        ]
      },
      {
        "groupImageId": 2,
        "imageKey": "bc663675-9986-4a67-8dc6-8fa69e730ef3",
        "sortOrder": 1,
        "variants": [
          {
            "variantId": 3,
            "type": "CARD_440_240",
            "width": 440,
            "height": 240,
            "format": "WEBP",
            "imageUrl": "https://we-go-bucket.s3.ap-northeast-2.amazonaws.com/20251223172949_1_bc663675-9986-4a67-8dc6-8fa69e730ef3_440x240.webp"
          },
          {
            "variantId": 4,
            "type": "THUMBNAIL_100_100",
            "width": 100,
            "height": 100,
            "format": "WEBP",
            "imageUrl": "https://we-go-bucket.s3.ap-northeast-2.amazonaws.com/20251223172949_1_bc663675-9986-4a67-8dc6-8fa69e730ef3_100x100.webp"
          }
        ]
      }
    ],
    "tags": [
      "참여취소테스트",
      "자바"
    ],
    "description": "참여 취소/중복 취소/HOST 취소 예외를 테스트하는 모임입니다.",
    "participantCount": 3,
    "maxParticipants": 5,
    "createdBy": {
      "userId": 102,
      "nickName": "HostTwo",
      "profileImage": null,
      "profileMessage": null
    },
    "createdAt": "2025-12-23T17:29:52.273873",
    "updatedAt": "2025-12-23T17:29:52.273873",
    "myMembership": {
      "groupUserId": 3,
      "role": "MEMBER",
      "status": "ATTEND",
      "joinedAt": "2025-12-23T17:30:09.180863",
      "leftAt": null
    },
    "joinedMembers": [
      {
        "userId": 102,
        "groupUserId": 1,
        "role": "HOST",
        "status": "ATTEND",
        "nickName": "HostTwo",
        "profileImage": null,
        "joinedAt": "2025-12-23T17:29:52.255956",
        "leftAt": null
      },
      {
        "userId": 103,
        "groupUserId": 2,
        "role": "MEMBER",
        "status": "ATTEND",
        "nickName": "CancelMember1",
        "profileImage": null,
        "joinedAt": "2025-12-23T17:30:07.159424",
        "leftAt": null
      },
      {
        "userId": 104,
        "groupUserId": 3,
        "role": "MEMBER",
        "status": "ATTEND",
        "nickName": "CancelMember2",
        "profileImage": null,
        "joinedAt": "2025-12-23T17:30:09.180863",
        "leftAt": null
      }
    ]
  }
}
```

------

**✅ 응답 필드 설명 (핵심)**

| 필드             | 타입             | 설명                                                 |
| ---------------- | ---------------- | ---------------------------------------------------- |
| id               | Long             | 모임 ID                                              |
| title            | String           | 모임 제목                                            |
| joinPolicy       | String           | 모임 정책                                            |
| status           | GroupV2Status    | 모임 상태(RECRUITING/FULL/CLOSED/CANCELLED/FINISHED) |
| address          | Address          | 위치 정보(location, locationDetail)                  |
| startTime        | LocalDateTime    | 시작 시간                                            |
| endTime          | LocalDateTime    | 종료 시간(없을 수 있음)                              |
| images           | GroupImageItem[] | 이미지 목록(variants 포함)                           |
| tags             | String[]         | 태그 이름 목록                                       |
| description      | String           | 설명                                                 |
| participantCount | long             | 현재 참가자 수(ATTEND만 카운트)                      |
| maxParticipants  | int              | 최대 인원                                            |
| createdBy        | CreatedBy        | 호스트 정보                                          |
| createdAt        | LocalDateTime    | 생성 시각                                            |
| updatedAt        | LocalDateTime    | 수정 시각                                            |
| myMembership     | MyMembership     | 내 참여 정보(로그인 시에만 의미 있음)                |
| joinedMembers    | JoinedMember[]   | 참여자 목록(정책에 따라 노출 범위 다름)              |

------

**🧾 정책 및 주의사항 (필독)**

**1) 로그인 여부에 따른 `myMembership` 정책**

- **비로그인**이면 `myMembership`는 **null**로 내려갑니다.
- **로그인**이면 내 참여 정보를 내려줍니다. <br />
   (내가 해당 모임에 참여한 적이 없으면 내부적으로는 값이 비어있을 수 있으며, 문서에서는 “미참여 상태 표현”을 프론트와 합의하는 것을 권장합니다.)

**2) 참여자 목록(`joinedMembers`) 노출 정책**

이 API는 “누가 참여 중인지”를 보여주지만, **호스트 여부에 따라 개인정보/운영정보 노출 범위를 제한**합니다.

- **호스트(HOST)가 조회하면**
  - 모든 멤버를 보여줍니다: `ATTEND`, `LEFT`, `KICKED`, `BANNED` 포함
  - `status`, `leftAt` 같은 운영 정보도 확인 가능합니다.
- **호스트가 아닌 일반 사용자 또는 비로그인이 조회하면**
  - `ATTEND` 상태만 보여줍니다.
  - 즉, 이미 나간 사람(LEFT)이나 강퇴/차단(KICKED/BANNED)은 목록에서 노출되지 않습니다.

**3) 참가자 수(`participantCount`)는 ATTEND만 카운트**

- `participantCount`는 “현재 참여 중인 사람 수”이므로 `ATTEND`만 집계합니다.

**4) 이미지 응답은 variants 포함**

- 모임 상세는 `GroupImageItem` 단위로 내려가며, 각 이미지에는 다음 변형이 포함됩니다.
  - CARD_440_240 (WEBP)
  - THUMBNAIL_100_100 (WEBP)
- 노출 순서는 `sortOrder` 오름차순(0번이 대표) 기준으로 해석합니다.

------

**❗ 오류 케이스**

- **404 Not Found**: 존재하지 않는 groupId

- **401 Unauthorized**: (선택) 인증 토큰이 잘못된 경우

  > 이 API는 비로그인도 가능하므로, “토큰이 없으면 그냥 비로그인 처리” / “토큰이 틀리면 401” 중 무엇을 채택했는지 공통 정책에 맞춥니다.

## 4. 모임 목록 조회/검색

### **GET /api/v2/groups**

사용자에게 노출되는 **모임 목록을 조회**하는 API입니다. <br />
 키워드 검색(제목/위치/설명 등)과 커서 기반 페이징을 지원하며, `filter / includeStatuses / excludeStatuses` 조합으로 **노출할 상태 범위**를 제어할 수 있습니다.

또한 목록 응답에는 프론트가 별도 계산하지 않도록,

- `remainingSeats`(남은 자리)
- `joinable`(참여 버튼 활성화 여부)

를 서버가 함께 내려줍니다.

------

### 📥 Request

### **GET /api/v2/groups**

**Headers**

| 이름         | 값               | 필수 |
| ------------ | ---------------- | ---- |
| Content-Type | application/json | X    |

> 목록 조회는 인증 없이도 가능하도록 설계되어 있습니다. (필요 시 Authorization을 선택으로 둘 수 있어요)

**Query Parameters**

| 이름            | 타입            | 필수 | 기본값 | 설명                                                      |
| --------------- | --------------- | ---- | ------ | --------------------------------------------------------- |
| keyword         | String          | X    | -      | 검색 키워드(제목/위치/상세위치/설명 포함 검색)            |
| cursor          | Long            | X    | -      | 커서 페이징 기준(groupId). 값이 있으면 `id < cursor` 조건 |
| size            | int             | X    | 20     | 페이지 크기(1~50 권장, 서버에서 최대 50으로 제한)         |
| filter          | GroupListFilter | X    | ACTIVE | 상태 필터 프리셋(ACTIVE / ARCHIVED / ALL)                 |
| includeStatuses | GroupV2Status[] | X    | -      | 포함할 상태 목록(명시 시 filter 기본 포함값 무시)         |
| excludeStatuses | GroupV2Status[] | X    | -      | 제외할 상태 목록                                          |

------

**✅ 상태 필터 동작 규칙(중요)**

이 API는 “필터 프리셋 + 직접 상태 지정”이 섞일 수 있어서, 문서에서 규칙을 명확히 해야 합니다.

**1) filter 기본값**

- `filter`가 없으면 기본은 `ACTIVE`

**2) filter 프리셋 의미**

- `ACTIVE`: 기본 노출(진행중/모집중 성격)
  - 기본 포함 상태: `RECRUITING`, `FULL`, `CLOSED`
- `ARCHIVED`: 아카이브(종료/취소)
  - 기본 포함 상태: `CANCELLED`, `FINISHED`
- `ALL`: 전체
  - 포함 조건을 적용하지 않음(= 전체 조회 의미)

**3) includeStatuses가 오면 include가 최우선**

- includeStatuses가 **비어있지 않게** 들어오면:
  - filter의 include는 무시하고 includeStatuses만 사용합니다.
  - 이때 혼선을 줄이기 위해 exclude는 기본적으로 초기화(비움) 후, excludeStatuses가 들어오면 그 값만 적용됩니다.

**4) excludeStatuses가 오면 해당 상태는 제외**

- excludeStatuses가 있으면 해당 상태는 결과에서 제외합니다.

**5) include와 exclude가 충돌하면 exclude 우선**

- includeStatuses에 들어있어도 excludeStatuses에 있으면 최종 결과에서 제외됩니다.

------

**🔎 검색 범위(keyword)**

keyword가 있을 경우 아래 필드에 대해 부분검색(대소문자 무시)합니다.

- title
- address.location
- address.locationDetail
- description

------

**📌 페이징 방식(cursor)**

- 기본 정렬: `groupId desc` (최신 생성 모임 먼저)
- cursor가 주어지면: `groupId < cursor` 조건으로 다음 페이지 조회
- 응답의 `nextCursor`는 “다음 요청에 넣을 cursor”이며, 더 이상 데이터가 없으면 null 입니다.

------

### **Example Request**

**1) 기본 목록(ACTIVE, 20개)**

```json
GET /api/v2/groups
```

**2) 키워드 검색 + 페이지 사이즈 10**

```json
GET /api/v2/groups?keyword=강남&size=10
```

**3) 커서 기반 다음 페이지**

```json
GET /api/v2/groups?cursor=120&size=20
```

**4) 아카이브 탭(취소/종료)**

```json
GET /api/v2/groups?filter=ARCHIVED
```

**5) 상태 직접 지정(예: RECRUITING만)**

```json
GET /api/v2/groups?includeStatuses=RECRUITING
```

------

### **📤 Response (200 OK)**

**모임 목록 첫 페이지(`GET http://localhost:8080/api/v2/groups?size=5`)**

- 기본 필터: filter=ACTIVE
- keyword 없음

```json
{
  "status": 200,
  "success": true,
  "data": {
    "items": [
      {
        "id": 6,
        "title": "참여 취소 테스트용 자바 스터디",
        "joinPolicy": "FREE",
        "status": "RECRUITING",
        "location": "서울 서초구",
        "locationDetail": "교대역 1번 출구 근처 카페",
        "startTime": "2026-12-20T19:00:00",
        "endTime": "2026-12-20T21:00:00",
        "images": [
          "https://we-go-bucket.s3.ap-northeast-2.amazonaws.com/20251222142732_0_9b5dad8f-70b1-46e6-9f4f-43fc936e4221_440x240.webp",
          "https://we-go-bucket.s3.ap-northeast-2.amazonaws.com/20251222142732_1_500b75f0-ffaf-477a-8d6a-fb6810a71f3c_440x240.webp"
        ],
        "tags": [
          "참여취소테스트",
          "자바"
        ],
        "description": "참여 취소/중복 취소/HOST 취소 예외를 테스트하는 모임입니다.",
        "participantCount": 1,
        "maxParticipants": 5,
        "remainingSeats": 4,
        "joinable": true,
        "createdBy": {
          "userId": 102,
          "nickName": "HostTwo",
          "profileImage": null
        },
        "createdAt": "2025-12-22T14:27:50.696442",
        "updatedAt": "2025-12-22T14:27:50.696442"
      },
      {
        "id": 5,
        "title": "참여 취소 테스트용 자바 스터디",
        "joinPolicy": "FREE",
			 "status": "RECRUITING",
        "location": "서울 서초구",
        "locationDetail": "교대역 1번 출구 근처 카페",
        "startTime": "2026-12-20T19:00:00",
        "endTime": "2026-12-20T21:00:00",
        "images": [
          "https://we-go-bucket.s3.ap-northeast-2.amazonaws.com/20251222142721_0_a00d42f0-5358-4f0c-9f45-018c0951ec25_440x240.webp",
          "https://we-go-bucket.s3.ap-northeast-2.amazonaws.com/20251222142721_1_3335cd89-2665-4d9d-8dcb-ae4e6a1c5384_440x240.webp"
        ],
        "tags": [
          "참여취소테스트",
          "자바"
        ],
        "description": "참여 취소/중복 취소/HOST 취소 예외를 테스트하는 모임입니다.",
        "participantCount": 1,
        "maxParticipants": 5,
        "remainingSeats": 4,
        "joinable": true,
        "createdBy": {
          "userId": 102,
          "nickName": "HostTwo",
          "profileImage": null
        },
        "createdAt": "2025-12-22T14:27:30.163353",
        "updatedAt": "2025-12-22T14:27:30.163353"
      },
      {
        "id": 4,
        "title": "참여 취소 테스트용 자바 스터디",
        "status": "RECRUITING",
        "joinPolicy": "FREE",
        "location": "서울 서초구",
        "locationDetail": "교대역 1번 출구 근처 카페",
        "startTime": "2026-12-20T19:00:00",
        "endTime": "2026-12-20T21:00:00",
        "images": [
          "https://we-go-bucket.s3.ap-northeast-2.amazonaws.com/20251222142658_0_7d48e046-44e2-4592-82a4-0f5c80bd91ad_440x240.webp",
          "https://we-go-bucket.s3.ap-northeast-2.amazonaws.com/20251222142658_1_4fc0bc1b-7e52-4a22-9057-b599c92fb51a_440x240.webp"
        ],
        "tags": [
          "참여취소테스트",
          "자바"
        ],
        "description": "참여 취소/중복 취소/HOST 취소 예외를 테스트하는 모임입니다.",
        "participantCount": 1,
        "maxParticipants": 5,
        "remainingSeats": 4,
        "joinable": true,
        "createdBy": {
          "userId": 102,
          "nickName": "HostTwo",
          "profileImage": null
        },
        "createdAt": "2025-12-22T14:27:18.301596",
        "updatedAt": "2025-12-22T14:27:18.301596"
      },
      {
        "id": 3,
        "title": "참여 취소 테스트용 자바 스터디",
        "status": "RECRUITING",
        "joinPolicy": "FREE",
        "location": "서울 서초구",
        "locationDetail": "교대역 1번 출구 근처 카페",
        "startTime": "2026-12-20T19:00:00",
        "endTime": "2026-12-20T21:00:00",
        "images": [
          "https://we-go-bucket.s3.ap-northeast-2.amazonaws.com/20251222142647_0_60349a07-0a41-47c4-a490-8c4b0094a182_440x240.webp",
          "https://we-go-bucket.s3.ap-northeast-2.amazonaws.com/20251222142647_1_a8ef687d-cb33-46bc-89bd-51651b5c5587_440x240.webp"
        ],
        "tags": [
          "참여취소테스트",
          "자바"
        ],
        "description": "참여 취소/중복 취소/HOST 취소 예외를 테스트하는 모임입니다.",
        "participantCount": 1,
        "maxParticipants": 5,
        "remainingSeats": 4,
        "joinable": true,
        "createdBy": {
          "userId": 102,
          "nickName": "HostTwo",
          "profileImage": null
        },
        "createdAt": "2025-12-22T14:26:53.04472",
        "updatedAt": "2025-12-22T14:26:53.04472"
      },
      {
        "id": 2,
        "title": "참여 취소 테스트용 자바 스터디",
        "joinPolicy": "FREE",
        "status": "RECRUITING",
        "location": "서울 서초구",
        "locationDetail": "교대역 1번 출구 근처 카페",
        "startTime": "2026-12-20T19:00:00",
        "endTime": "2026-12-20T21:00:00",
        "images": [],
        "tags": [
          "참여취소테스트",
          "자바"
        ],
        "description": "참여 취소/중복 취소/HOST 취소 예외를 테스트하는 모임입니다.",
        "participantCount": 1,
        "maxParticipants": 5,
        "remainingSeats": 4,
        "joinable": true,
        "createdBy": {
          "userId": 102,
          "nickName": "HostTwo",
          "profileImage": null
        },
        "createdAt": "2025-12-22T14:26:43.250672",
        "updatedAt": "2025-12-22T14:26:43.250672"
      }
    ],
    "nextCursor": 2
  }
}
```

**모임 목록 두 페이지(`GET http://localhost:8080/api/v2/groups?size=5&cursor=2`)**

```json
{
  "status": 200,
  "success": true,
  "data": {
    "items": [
      {
        "id": 1,
        "title": "참여 취소 테스트용 자바 스터디",
        "status": "RECRUITING",
        "joinPolicy": "FREE",
        "location": "서울 서초구",
        "locationDetail": "교대역 1번 출구 근처 카페",
        "startTime": "2026-12-20T19:00:00",
        "endTime": "2026-12-20T21:00:00",
        "images": [
          "https://we-go-bucket.s3.ap-northeast-2.amazonaws.com/20251222142603_0_dac5d0a6-4a0e-4b57-972a-2485fc5d8587_440x240.webp",
          "https://we-go-bucket.s3.ap-northeast-2.amazonaws.com/20251222142605_1_9415f59d-eec3-44b2-8329-4d8808852f09_440x240.webp"
        ],
        "tags": [
          "참여취소테스트",
          "자바"
        ],
        "description": "참여 취소/중복 취소/HOST 취소 예외를 테스트하는 모임입니다.",
        "participantCount": 2,
        "maxParticipants": 5,
        "remainingSeats": 3,
        "joinable": true,
        "createdBy": {
          "userId": 102,
          "nickName": "HostTwo",
          "profileImage": null
        },
        "createdAt": "2025-12-22T14:26:07.391",
        "updatedAt": "2025-12-22T14:26:07.391"
      }
    ],
    "nextCursor": null
  }
}
```

------

### 🧩 GroupListItemV2Response 필드

| 필드             | 타입                | 설명                                               |
| ---------------- | ------------------- | -------------------------------------------------- |
| id               | Long                | 모임 ID                                            |
| title            | String              | 제목                                               |
| joinPolicy       | String              | 모임 정책                                          |
| status           | GroupV2Status       | 상태(뱃지/표시용)                                  |
| location         | String              | 위치                                               |
| locationDetail   | String              | 상세 위치                                          |
| startTime        | LocalDateTime       | 시작 시간                                          |
| endTime          | LocalDateTime       | 종료 시간(없을 수 있음)                            |
| images           | String[]            | 목록용 메인 이미지 URL들(CARD_440_240만, 최대 3개) |
| tags             | String[]            | 태그 이름 목록                                     |
| description      | String              | 설명                                               |
| participantCount | int                 | 참가자 수(ATTEND만)                                |
| maxParticipants  | int                 | 최대 인원                                          |
| remainingSeats   | int                 | 남은 자리(서버 계산: `max - participant`)          |
| joinable         | boolean             | 참여 버튼 활성화 여부(서버 계산)                   |
| createdBy        | CreatedByV2Response | 작성자(호스트) 정보                                |
| createdAt        | LocalDateTime       | 생성 시각                                          |
| updatedAt        | LocalDateTime       | 수정 시각                                          |
| nextCursor       | Long                | 다음 페이지 커서(없으면 null)                      |

------

### 📝 joinable 계산 규칙(정책)

- `RECRUITING` 이면서 `remainingSeats > 0` → `joinable = true`
- 그 외 상태(`FULL`, `CLOSED`, `CANCELLED`, `FINISHED`) → `joinable = false`

------

### 📝 이미지 노출 정책(목록)

- 목록에서는 variants 전체가 아니라 **CARD_440_240 URL만** 내려갑니다.
- 모임별 최대 `3개`까지 내려갑니다.
- 이미지가 없으면 `images: []` 로 내려갈 수 있습니다. 

(상세에서는 기본 이미지 제공 정책이 있을 수 있으니, “목록에서 기본 이미지를 강제할지”는 UX 기준으로 별도 결정 가능합니다.)

------

### ❗ 오류 케이스

- 파라미터 타입 오류(예: size에 문자) → 400
- size가 너무 큰 경우 → 서버에서 최대값으로 보정(혹은 400 처리) 중 정책에 맞춰 통일 권장

## 5. 내 모임 목록 조회 (내가 참여한 모임 / 내가 만든 모임)

### **GET /api/v2/groups/me**

로그인한 사용자가 **내 모임 목록**을 조회하는 API입니다. <br />
 여기서 “내 모임”은 상황에 따라 의미가 달라져서, `type` 파라미터로 탭(필터)을 구분합니다.  

- `current` : 내가 **참여중(기본 ATTEND)** 인 모임(진행/모집 중심)
- `past` : 내가 참여했던 모임(종료/취소 중심)
- `myPost` : 내가 **직접 만든 모임(호스트)** 목록

또한 이 API는 “프론트 탭 의미가 흔들리지 않게” `type`에 따라 기본 `filter`가 자동으로 맞춰집니다.

------

### 📥 Request

### **GET /api/v2/groups/me**

**Headers**

| 이름          | 값           | 필수 |
| ------------- | ------------ | ---- |
| Authorization | Bearer {JWT} | O    |

**Query Parameters**

| 이름            | 타입                | 필수 | 기본값                    | 설명                                                 |
| --------------- | ------------------- | ---- | ------------------------- | ---------------------------------------------------- |
| type            | String              | X    | current                   | 탭 구분 (`current`, `past`, `myPost`)                |
| cursor          | Long                | X    | -                         | 커서 페이징 기준(groupId). 값이 있으면 `id < cursor` |
| size            | int                 | X    | 20                        | 페이지 크기(최대 50)                                 |
| filter          | GroupListFilter     | X    | type에 따라 자동          | 상태 프리셋(ACTIVE/ARCHIVED/ALL)                     |
| includeStatuses | GroupV2Status[]     | X    | -                         | 포함할 상태(명시 시 filter 기본 include 무시)        |
| excludeStatuses | GroupV2Status[]     | X    | -                         | 제외할 상태                                          |
| myStatuses      | GroupUserV2Status[] | X    | (current/past에서만 의미) | “내 멤버십 상태” 필터                                |

------

**✅ type(탭) 정책 (매우 중요)**

**1) type 기본값**

- type이 없으면 기본 `current`

**2) type 값 정의**

- `current` : 내가 “현재 참여중인 모임” 탭
- `past` : 내가 “지난 모임(종료/취소)” 탭
- `myPost` : 내가 “내가 만든 모임” 탭

> type 값이 잘못되면 오류 처리합니다. (`current`, `past`, `myPost` 외 값 금지)

------

**✅ filter 기본값이 type에 따라 자동 결정됨**

`filter`를 요청에서 보내지 않으면 서버가 type에 맞춰 자동으로 설정합니다.

- type = `current` → filter = `ACTIVE`
- type = `myPost` → filter = `ACTIVE`
- type = `past` → filter = `ARCHIVED`

즉, 프론트는 탭만 넘겨도 “기본 상태 범위”가 흔들리지 않습니다.

------

**✅ myStatuses 정책 (내 멤버십 상태 필터)**

`myStatuses`는 “내가 그 모임에서 어떤 상태인지”로 목록을 거르는 용도입니다.

- type이 `current` 또는 `past`일 때만 의미가 있습니다.
- type이 `myPost`일 때는 “내가 만든 모임”이므로, myStatuses는 사실상 필요하지 않습니다(요청이 와도 무시/무의미).

**기본값 규칙**

- myStatuses가 없으면 기본은 `ATTEND` 입니다.
  - `/me?type=current` 기본은 “내가 ATTEND인 모임”만 나옵니다.
  - `/me?type=past` 도 기본은 ATTEND이지만, filter=ARCHIVED가 기본이라 “종료/취소된 모임 중 내가 ATTEND인 것”이 기본값이 됩니다.
     (원하면 past 탭에서 `myStatuses=LEFT,KICKED` 등을 함께 써서 과거 이탈 내역도 볼 수 있게 확장 가능합니다.)

------

**✅ 상태 필터(include/exclude/filter) 동작 규칙**

`GET /api/v2/groups`(전체 목록)과 동일한 규칙을 따릅니다.

- filter 기본 include 세트 존재(ACTIVE/ARCHIVED/ALL)
- includeStatuses가 오면 include가 최우선
- excludeStatuses가 오면 제외
- include/exclude 충돌 시 exclude 우선

------

**📌 페이징 방식(cursor)**

- 정렬: `groupId desc`
- cursor 있으면: `groupId < cursor`
- 응답의 `nextCursor`는 다음 요청에 사용

------

### Example Request

**1) 내 현재 참여 모임(기본)**

```json
GET /api/v2/groups/me
Authorization: Bearer {JWT}
```

**2) 내 지난 모임 탭**

```json
GET /api/v2/groups/me?type=past
Authorization: Bearer {JWT}
```

**3) 내가 만든 모임**

```json
GET /api/v2/groups/me?type=myPost
Authorization: Bearer {JWT}
```

**4) 내가 LEFT까지 포함해서 보고 싶을 때(확장 필터)**

```json
GET /api/v2/groups/me?type=current&myStatuses=ATTEND,LEFT
Authorization: Bearer {JWT}
```

**5) 커서 기반 다음 페이지**

```json
GET /api/v2/groups/me?cursor=120&size=20
Authorization: Bearer {JWT}
```

------

### 📤 Response (200 OK)

**내 모임 목록(current, 기본) `GET http://localhost:8080/api/v2/groups/me?size=5`**

```json
{
  "status": 200,
  "success": true,
  "data": {
    "items": [
      {
        "id": 1,
        "title": "참여 취소 테스트용 자바 스터디",
        "status": "RECRUITING",
        "joinPolicy": "FREE",
        "location": "서울 서초구",
        "locationDetail": "교대역 1번 출구 근처 카페",
        "startTime": "2026-12-20T19:00:00",
        "endTime": "2026-12-20T21:00:00",
        "images": [
          "https://we-go-bucket.s3.ap-northeast-2.amazonaws.com/20251222142603_0_dac5d0a6-4a0e-4b57-972a-2485fc5d8587_440x240.webp",
          "https://we-go-bucket.s3.ap-northeast-2.amazonaws.com/20251222142605_1_9415f59d-eec3-44b2-8329-4d8808852f09_440x240.webp"
        ],
        "tags": [
          "참여취소테스트",
          "자바"
        ],
        "description": "참여 취소/중복 취소/HOST 취소 예외를 테스트하는 모임입니다.",
        "participantCount": 2,
        "maxParticipants": 5,
        "remainingSeats": 3,
        "joinable": true,
        "createdBy": {
          "userId": 102,
          "nickName": "HostTwo",
          "profileImage": null,
          "profileMessage": null
        },
        "createdAt": "2025-12-22T14:26:07.391",
        "updatedAt": "2025-12-22T14:26:07.391",
        "myMembership": {
          "groupUserId": 3,
          "role": "MEMBER",
          "status": "ATTEND",
          "joinedAt": "2025-12-22T14:26:18.020136",
          "leftAt": null
        }
      }
    ],
    "nextCursor": null
  }
}
```

------

**🧩 Item 필드(내 모임 목록)**

| 필드                      | 타입          | 설명                                |
| ------------------------- | ------------- | ----------------------------------- |
| id                        | Long          | 모임 ID                             |
| title                     | String        | 제목                                |
| status                    | GroupV2Status | 모임 상태                           |
| location / locationDetail | String        | 위치                                |
| startTime / endTime       | LocalDateTime | 시간                                |
| images                    | String[]      | 목록용 CARD_440_240 URL들(최대 3개) |
| tags                      | String[]      | 태그 이름                           |
| description               | String        | 설명                                |
| participantCount          | int           | 참가자 수(ATTEND만)                 |
| maxParticipants           | int           | 최대 인원                           |
| remainingSeats            | int           | 남은 자리                           |
| joinable                  | boolean       | 참여 가능 여부                      |
| createdBy                 | CreatedBy     | 작성자(호스트)                      |
| createdAt / updatedAt     | LocalDateTime | 생성/수정 시각                      |
| myMembership              | MyMembership  | 내가 이 모임에서 어떤 상태/역할인지 |

------

**📝 특징 및 주의사항**

- 이 API는 반드시 로그인 필요(JWT 필수)
- `type`이 들어오면 프론트 탭 의미를 지키기 위해 filter 기본값이 자동으로 맞춰집니다.
- `myStatuses`를 쓰면 “내 상태 기반 목록 필터링”이 가능합니다(기본은 ATTEND)

## **6. 모임 수정**

### **PATCH /api/v2/groups/{groupId}**

모임 정보를 **부분 수정(Partial Update)** 하는 API입니다. <br />
 단, “부분 수정”이더라도 내부 정책(시간 범위, 상태 전이, 태그/이미지 교체 규칙 등)을 반드시 만족해야 하며, **호스트(HOST)만 수정 가능**합니다. <br />

또한 다음 상태의 모임은 수정할 수 없습니다.

- `CANCELLED(취소)` / `FINISHED(종료)` 상태는 수정 불가
- `deletedAt`이 존재(삭제 처리된 모임)하면 수정 불가

------

### **📥 Request**

### **PATCH /api/v2/groups/{groupId}**

**Headers**

| 이름          | 값               | 필수 | 설명        |
| ------------- | ---------------- | ---- | ----------- |
| Authorization | Bearer {JWT}     | O    | 로그인 필수 |
| Content-Type  | application/json | O    | JSON 요청   |

**Path Variables**

| 이름    | 타입 | 필수 | 설명           |
| ------- | ---- | ---- | -------------- |
| groupId | Long | O    | 수정할 모임 ID |

------

**Request Body – UpdateGroupV2Request**

> **images 필드는 생성(create)과 동일한 구조로 요청**합니다.
>
> - `images = null(생략)` → **이미지 변경 없음**
> - `images = []` → **이미지 전체 삭제**
> - `images = [{sortOrder, imageKey}, ...]` → **최종 상태(final state)** 로 교체/재정렬

```json
{
  "title": "모임 제목 수정",
  "description": "설명 수정 - 일정/장소/참여 조건을 업데이트했습니다.",
  "joinPolicy": "FREE",
  "location": "서울 강남구",
  "locationDetail": "역삼역 2번 출구",
  "startTime": "2025-12-30T19:00:00",
  "endTime": "2025-12-30T21:00:00",
  "maxParticipants": 10,
  "status": "CLOSED",
  "tags": ["러닝", "주말"],
  "images": [
    { "sortOrder": 0, "imageKey": "preUploadedKey_or_existingKey_1" },
    { "sortOrder": 1, "imageKey": "preUploadedKey_or_existingKey_2" }
  ]
}
```

------

**수정 정책(핵심)**

**1) 권한 정책: 호스트만 수정 가능**

- 요청자가 해당 모임의 `hostId`가 아니면 **수정 불가(권한 오류)** 입니다.

------

**2) 수정 불가 상태 정책**

다음 조건이면 어떤 필드도 수정할 수 없습니다.

- `CANCELLED` 또는 `FINISHED` 상태
- `deletedAt != null` (삭제 처리된 모임)

------

**3) 필드별 “부분 수정” 규칙 (null 처리)**

Update 요청은 **null이면 변경하지 않음**이 기본입니다.

- `title = null` → 제목 변경 없음
- `description = null` → 설명 변경 없음
- `maxParticipants = null` → 정원 변경 없음
- `status = null` → 상태 변경 없음
- `tags = null` → 태그 변경 없음
- `images = null` → 이미지 변경 없음

------

**4) 제목(title) 정책**

- null이면 변경 없음
- 공백/빈 문자열 불가
- 최대 50자 제한
- 양끝 공백 trim 후 저장

------

**5) 설명(description) 정책**

- null이면 변경 없음
- 공백/빈 문자열 불가
- 최대 300자 제한
- trim 후 저장

------

**6) 주소(location/locationDetail) 정책**

주소는 **부분 수정 지원**합니다.

- `location` 또는 `locationDetail` 둘 중 하나라도 오면 “주소 변경 시도”로 판단합니다.
- `location`이 null이면 기존 location 유지
- `locationDetail`이 null이면 기존 detail 유지
- 단, 최종적으로 location은 필수(빈 값 불가)

------

**7) 시간(startTime/endTime) 정책**

시간은 “부분 수정”이 가능하지만, 최종 상태에서 정책을 만족해야 합니다.

- `startTime`만 수정: `startTime < 기존 endTime` 만족해야 함
- `endTime`만 수정: `기존 startTime < endTime` 만족해야 함
- 둘 다 수정: `startTime < endTime` 만족해야 함

> 문서에서는 endTime이 선택이더라도, 들어온다면 반드시 `startTime 이후`여야 합니다.

------

**8) 정원(maxParticipants) 정책**

- null이면 변경 없음
- 0 이하 불가(엔티티 레벨)
- **현재 ATTEND 인원보다 작게 줄일 수 없습니다.**

예) 현재 ATTEND 7명인데 maxParticipants를 6으로 수정 요청 → 오류

------

**9) 상태(status) 변경 정책 (전이 규칙)**

status가 들어오면 상태 전이를 수행합니다.

상태 종류

- RECRUITING(모집중)
- FULL(정원마감)
- CLOSED(모집마감)
- CANCELLED(취소)
- FINISHED(종료)

허용되는 전이 규칙

- RECRUITING → FULL / CLOSED / CANCELLED / FINISHED
- FULL → RECRUITING / CLOSED / CANCELLED / FINISHED
- CLOSED → CANCELLED / FINISHED
- CANCELLED / FINISHED → (전이 불가)

즉, **CANCELLED 또는 FINISHED로 바뀐 순간 이후에는 다시 변경 불가**입니다.

------

**10) 태그(tags) 수정 정책 (교체 방식)**

`tags`가 null이면 변경 없음
 `tags`가 들어오면 “전체 교체”입니다.

- 태그 최대 10개
- 빈 문자열/공백 태그 제거 후 처리
- 중복 태그 금지(중복이면 오류)
- 서버는 태그를 “찾거나 생성(findOrCreateAll)” 후 연결을 교체합니다.

------

**11) 이미지(images) 수정 정책 (최종 상태 방식)**

`images`는 “부분 수정”이 아니라 **최종 상태(final state)** 입니다.

**11-1) images = null(생략)**

- 이미지 변경 없음

**11-2) images = []**

- 이미지 전체 삭제(모임에 연결된 이미지 모두 제거)

**11-3) images = [..] (1~3개)**

- 리스트에 있는 imageKey만 남습니다.
- 리스트에 없는 기존 이미지는 삭제됩니다.
- 리스트에 있고 기존에 없던 key는 **사전 업로드(pre-upload)된 imageKey**여야 하며,
   Redis에서 consume 후 신규 이미지로 생성됩니다.
- 최종 정렬은 **sortOrder 기반으로 결정**됩니다.
  - 모든 item의 `sortOrder`가 null이면 → **요청 배열 순서가 최종 순서(0번이 대표)**
  - 하나라도 `sortOrder`가 존재하면 → **sortOrder 오름차순 정렬**(동일값 금지)
  - `sortOrder = null`인 항목은 0..2 중 **비어있는 순번으로 자동 배정**

**11-4) 제한/검증**

- 최대 3개 제한
- 요청 내 **중복 imageKey 금지**(중복이면 오류)
- 요청 내 **중복 sortOrder 금지**(중복이면 오류)
- sortOrder 범위: **0 이상**, 그리고 정책상 3장 제한이면 **0~2 범위 권장/강제**
- 신규 key는 “업로더 = 요청자”여야 함(소유권 검증)
- item이 null이거나 imageKey가 null/blank면 **400**

------

**11-5) 정렬 충돌 방지(내부 구현 정책)**

DB 유니크 제약 `(group_id, sort_order)` 때문에, 수정 시 안전하게 재정렬하기 위해 다음 순서로 처리합니다.

1. 요청에 없는 기존 이미지 삭제
2. 남은 이미지를 임시 음수 sortOrder로 이동(충돌 방지)
3. Redis pre-upload key를 consume하여 신규 이미지 생성(임시 큰 값 sortOrder)
4. 최종적으로 결정된 순서대로 sortOrder 0.. 부여

### **📤 Response (200 OK)**

(기존 응답 구조 동일 — 변경 없음)

```json
{
  "status": 200,
  "success": true,
  "data": {
    "id": 2,
    "title": "모임 제목 수정",
    "joinPolicy": "FREE",
    "status": "CLOSED",
    "address": {
      "location": "서울 강남구",
      "locationDetail": "역삼역 2번 출구"
    },
    "startTime": "2025-12-30T19:00:00",
    "endTime": "2025-12-30T21:00:00",
    "images": [
      {
        "groupImageId": 7,
        "imageKey": "168ffae5-533d-4438-8724-ffc908c76d44",
        "sortOrder": 0,
        "variants": [
          {
            "variantId": 13,
            "type": "CARD_440_240",
            "width": 440,
            "height": 240,
            "format": "WEBP",
            "imageUrl": "https://we-go-bucket.s3.ap-northeast-2.amazonaws.com/20251222143949_0_168ffae5-533d-4438-8724-ffc908c76d44_440x240.webp"
          },
          {
            "variantId": 14,
            "type": "THUMBNAIL_100_100",
            "width": 100,
            "height": 100,
            "format": "WEBP",
            "imageUrl": "https://we-go-bucket.s3.ap-northeast-2.amazonaws.com/20251222143949_0_168ffae5-533d-4438-8724-ffc908c76d44_100x100.webp"
          }
        ]
      }
    ],
    "tags": ["러닝", "주말"],
    "description": "설명 수정 - 일정/장소/참여 조건을 업데이트했습니다.",
    "maxParticipants": 10,
    "updatedAt": "2025-12-22T14:40:07.41714"
  }
}
```

**📝 특징 및 주의사항(최신)**

- 호스트만 수정 가능
- CANCELLED, FINISHED는 수정 불가
- tags는 “교체”
- **images는 create와 동일 스펙**이며 “최종 상태”로 동작
- 신규 이미지 추가는 반드시 **사전 업로드 imageKey**를 사용해야 하며 **consume(1회성)** 됩니다.
- 정원은 현재 ATTEND 인원보다 작게 줄일 수 없습니다.

## 7. 모임 삭제 (Hard Delete)

### **DELETE /api/v2/groups/{groupId}**

특정 모임을 **완전히 삭제(하드 삭제)** 하는 API입니다. <br />
 삭제는 **HOST만 가능**하며, 모임과 관련된 데이터(참가자, 태그 연결, 이미지/이미지 변형)도 함께 정리됩니다. <br />

또한 이미지 파일(S3)은 **DB 삭제가 커밋으로 확정된 이후**에 삭제됩니다. <br />
 즉, “DB가 먼저 삭제 확정 → 그 다음 파일 삭제” 순서를 지켜 데이터 정합성을 우선합니다.

------

### 📥 Request

### **DELETE /api/v2/groups/{groupId}**

**Headers**

| 이름          | 값           | 필수 | 설명                          |
| ------------- | ------------ | ---- | ----------------------------- |
| Authorization | Bearer {JWT} | O    | 로그인 필수(호스트 권한 확인) |

**Path Variables**

| 이름    | 타입 | 필수 | 설명           |
| ------- | ---- | ---- | -------------- |
| groupId | Long | O    | 삭제할 모임 ID |

**Example Request**

```json
DELETE /api/v2/groups/10
Authorization: Bearer {JWT}
```

------

**✅ 모임 삭제 정책(핵심)**

**1. 삭제는 HOST만 가능합니다.**

- 요청한 사용자가 해당 모임의 hostId와 다르면 삭제할 수 없습니다.
- 즉, “내가 만든 모임만 삭제 가능”합니다.

**2. 삭제는 “하드 삭제”입니다.(데이터가 DB에서 완전히 제거됩니다)**

이 API는 soft delete가 아니라 hard delete로 동작합니다.

- groups(v2_groups) 레코드가 DB에서 제거됩니다.
- 연결된 관계 데이터도 함께 정리됩니다.

**3. 삭제 시 DB 정리 순서는 명시적으로 관리됩니다.**

연관관계가 여러 개 얽혀 있기 때문에, 삭제 순서를 명시적으로 지킵니다.

1. 모임 참가자(v2_group_users) 삭제
2. 모임-태그 연결(v2_group_tags) 삭제 (Tag 테이블 자체는 삭제하지 않음)
3. 이미지 변형(v2_group_image_variants) 삭제
4. 이미지(v2_group_images) 삭제
5. 모임(v2_groups) 삭제

이 순서를 지키면 FK 충돌이나 orphan 이슈 없이 안정적으로 정리할 수 있습니다.

**4. 이미지 파일(S3)은 “커밋 이후(afterCommit)”에 삭제됩니다.**

이미지 파일은 DB 삭제가 성공적으로 끝났을 때만 삭제해야 합니다.

- 삭제할 URL 목록(variants의 imageUrl들)을 먼저 조회해 확보합니다.
- DB 삭제가 트랜잭션 커밋으로 확정된 다음에, 확보해 둔 URL들을 기반으로 S3 파일을 삭제합니다.

📌 이 방식의 장점

- DB 삭제가 롤백되면 파일도 삭제되지 않습니다.
- 즉 “DB는 남아있는데 파일만 없어지는 사고”를 예방합니다.

**5. 파일 삭제가 실패해도 DB는 이미 삭제된 상태일 수 있습니다.**

afterCommit에서 파일 삭제를 수행하기 때문에, 파일 삭제 단계에서 장애가 나면 DB는 이미 삭제된 상태일 수 있습니다.

따라서 운영 관점에서는 다음 확장 포인트를 고려할 수 있습니다.

1. 소프트 삭제
1. 파일 삭제 실패 시 재시도(outbox 등)
1. 실패 URL 로깅 및 배치 정리

------

## 📤 Response

**✅ Response (204 No Content)**

삭제가 성공하면 응답 바디 없이 `204 No Content`를 반환합니다.

```json
HTTP/1.1 204 No Content
```

------

**❌ 주요 오류 케이스 예시(설명용)**

문서에서 코드/에러 응답 포맷이 이미 정해져 있다면 그 규격에 맞춰 붙이면 됩니다.
 (아래는 “정책 이해를 위한 대표 케이스”예요.)

| 상황         | 예시 HTTP | 의미                          |
| ------------ | --------- | ----------------------------- |
| 로그인 안함  | 401       | 인증 필요                     |
| HOST가 아님  | 403       | 권한 없음(호스트만 삭제 가능) |
| groupId 없음 | 404       | 모임을 찾을 수 없음           |

------

**📝 특징 및 주의사항**

- 모임 삭제는 **HOST만 가능**
- 연관 데이터는 **명시적인 순서로 DB에서 제거**
- 이미지 파일은 **커밋 이후(afterCommit)** URL 기반으로 삭제
- 파일 삭제 실패는 DB 롤백과 무관할 수 있으므로, 운영 확장(outbox/재시도)을 고려할 수 있음

## 8. 모임 참여

### **POST /api/v2/groups/{groupId}/attend**

특정 모임에 **참여(Attend)** 하는 API입니다. <br />
 참여는 **모집중(RECRUITING)** 상태에서만 가능하며, 참여 처리 후 **정원이 꽉 차면 자동으로 FULL(정원마감)** 으로 전환됩니다. <br />

또한 과거에 나갔거나(LEFT) 강퇴(KICKED)된 사용자는 **재참여(reAttend)** 가 가능하지만, **차단(BANNED)** 된 사용자는 참여할 수 없습니다.

------

### 📥 Request

### **POST /api/v2/groups/{groupId}/attend**

**Headers**

| 이름          | 값               | 필수 | 설명        |
| ------------- | ---------------- | ---- | ----------- |
| Authorization | Bearer {JWT}     | O    | 로그인 필수 |
| Content-Type  | application/json | X    | 바디 없음   |

**Path Variables**

| 이름    | 타입 | 필수 | 설명           |
| ------- | ---- | ---- | -------------- |
| groupId | Long | O    | 참여할 모임 ID |

**Body**

- 없음

**Example Request**

```json
POST /api/v2/groups/10/attend
Authorization: Bearer {JWT}
```

------

**✅ 참여 정책(핵심)**

**로그인 사용자만 참여할 수 있습니다.**

- Authorization(JWT)이 필수입니다.
- userId가 없으면 서버는 참여 처리를 할 수 없으므로 오류가 발생합니다.

**2. 호스트(HOST)는 자신의 모임에 참여할 수 없습니다.**

- 모임 생성 시 호스트는 이미 `HOST + ATTEND` 상태로 참가자로 등록됩니다.
- 따라서 호스트가 다시 attend를 호출하는 것은 허용하지 않습니다.

**3. 참여는 RECRUITING(모집중) 상태에서만 가능합니다.**

- 모임 상태가 `RECRUITING`이 아니면 참여할 수 없습니다.
- 즉, 다음 상태에서는 참여 불가입니다.
  - FULL(정원마감)
  - CLOSED(모집마감)
  - CANCELLED(취소)
  - FINISHED(종료)

**4. 기존 멤버십이 있으면 상태에 따라 처리 방식이 달라집니다.**

서버는 (groupId, userId)로 기존 멤버십(GroupUserV2)을 조회합니다.

- **BANNED(차단)**
  - 참여 불가(즉시 오류)
- **ATTEND(이미 참여 중)**
  - 중복 참여로 간주 → 오류
- **LEFT(나감) / KICKED(강퇴)**
  - 재참여 허용 → 상태를 ATTEND로 복구(reAttend)
- **멤버십이 아예 없다면**
  - 최초 참여 생성 → role=MEMBER, status=ATTEND로 생성

**5. 정원(maxParticipants) 초과는 허용하지 않습니다.**

참여 처리 후 서버는 “현재 ATTEND 인원 수”를 다시 카운트합니다.

- attendCount가 `maxParticipants`를 초과하면 → 참여 처리 전체를 롤백시키기 위해 오류를 발생시킵니다.
- 즉, 참여 요청이 성공 응답을 받았다면, 그 시점에는 정원 정책을 만족한다고 볼 수 있습니다.

**6. 정원이 꽉 차면 자동으로 FULL로 전환됩니다.**

참여 처리 후:

- attendCount == maxParticipants 이면
  - 모임 상태가 RECRUITING일 때 자동으로 `FULL`로 변경됩니다.

즉, “정원이 찼는지”는 프론트가 계산해서 판단하는 것이 아니라, <br />
 서버가 상태를 FULL로 바꿔서 사용자에게 명확하게 보여주는 구조입니다.

------

## **📤 Response (200 OK)**

참여 성공 시, 서버는 다음 정보를 반환합니다.

- groupStatus (참여 후 모임 상태: RECRUITING 또는 FULL일 수 있음)
- participantCount (ATTEND 인원 수)
- myMembership (내 역할/상태/시간)
- serverTime (서버 기준 시간)

```json
{
  "status": 200,
  "success": true,
  "data": {
    "groupId": 10,
    "groupStatus": "RECRUITING",
    "participantCount": 5,
    "maxParticipants": 8,
    "myMembership": {
      "groupUserId": 44,
      "role": "MEMBER",
      "status": "ATTEND",
      "joinedAt": "2025-12-19T16:10:20.1234567",
      "leftAt": null
    },
    "serverTime": "2025-12-19T16:10:20.1239999"
  }
}
```

------

**🧩 응답 필드 설명 (AttendGroupV2Response)**

| 필드             | 타입          | 설명                           |
| ---------------- | ------------- | ------------------------------ |
| groupId          | Long          | 모임 ID                        |
| groupStatus      | String        | 참여 처리 후 모임 상태         |
| participantCount | Long          | 현재 ATTEND 인원 수            |
| maxParticipants  | Integer       | 모임 정원                      |
| myMembership     | Object        | 내 멤버십 정보(역할/상태/시간) |
| serverTime       | LocalDateTime | 서버 기준 응답 시간            |

**myMembership**

| 필드        | 타입          | 설명                            |
| ----------- | ------------- | ------------------------------- |
| groupUserId | Long          | 멤버십 ID                       |
| role        | String        | HOST / MANAGER / MEMBER         |
| status      | String        | ATTEND / LEFT / KICKED / BANNED |
| joinedAt    | LocalDateTime | 참가(또는 재참가) 시간          |
| leftAt      | LocalDateTime | 나간 시간(ATTEND면 null)        |

------

**📝 특징 및 주의사항**

- 참여 가능 상태: **RECRUITING만**
- 호스트는 참여 API를 호출할 수 없음
- BANNED는 참여 불가
- LEFT/KICKED는 재참여 가능
- 참여 직후 정원이 꽉 차면 서버가 자동으로 FULL로 변경
- 동시 참여 상황에서는 향후 동시성 보강이 필요(TODO)



## 9. 모임 나가기

### **POST /api/v2/groups/{groupId}/left**

특정 모임에서 **나가기(LEFT)** 처리하는 API입니다. <br />
 나가기는 **현재 ATTEND(참여 중)** 상태인 사용자만 가능하며, 나간 시점에 `leftAt`이 기록됩니다. <br />

또한 모임이 **FULL(정원마감)** 상태였는데 누군가 나가서 자리가 생기면, 서버는 선택 정책으로 **RECRUITING(모집중)으로 자동 복귀**시킵니다.

------

### 📥 Request

### **POST /api/v2/groups/{groupId}/left**

**Headers**

| 이름          | 값               | 필수 | 설명        |
| ------------- | ---------------- | ---- | ----------- |
| Authorization | Bearer {JWT}     | O    | 로그인 필수 |
| Content-Type  | application/json | X    | 바디 없음   |

**Path Variables**

| 이름    | 타입 | 필수 | 설명         |
| ------- | ---- | ---- | ------------ |
| groupId | Long | O    | 나갈 모임 ID |

**Body**

- 없음

**Example Request**

```json
POST /api/v2/groups/10/left
Authorization: Bearer {JWT}
```

------

**✅ 나가기 정책**

**1. 로그인 사용자만 나갈 수 있습니다.**

- Authorization(JWT)이 필수입니다.
- userId가 없으면 나가기 처리를 할 수 없으므로 오류가 발생합니다.

**2. 호스트(HOST)는 모임에서 나갈 수 없습니다.**

- 호스트는 모임의 “주최자”이므로 leave를 호출할 수 없습니다.
- 호스트가 모임에서 빠지는 정책이 필요하다면, 별도 기능(모임 위임/폐쇄/삭제 등)로 정의해야 합니다.

**3. 멤버십이 존재해야 하며, ATTEND 상태에서만 나갈 수 있습니다.**

서버는 (groupId, userId)로 멤버십을 조회합니다.

- 멤버십이 없다면 → “참여 기록이 없음”으로 오류 처리
- 멤버십이 있어도 `status != ATTEND`이면 나가기 불가
  - 예: 이미 LEFT / KICKED / BANNED 상태인 사용자는 나가기 요청을 허용하지 않습니다.

**4. 나가면 status=LEFT, leftAt=현재시간으로 기록됩니다.**

- 상태는 `LEFT`로 변경됩니다.
- `leftAt`이 서버 현재시간으로 기록됩니다.
- joinedAt은 변경되지 않습니다(최초 참가 시간 유지).

**5. FULL 상태였던 모임은 “자리 생김” 시 RECRUITING으로 자동 복귀합니다.**

나가기 처리 후 서버는 다시 ATTEND 인원을 카운트합니다.

- 모임 상태가 FULL 이고
- attendCount < maxParticipants 라면
   → 모임 상태를 `RECRUITING`으로 자동 변경합니다.

즉, “누군가 나가서 자리가 생기면 다시 모집 가능해진다”는 흐름을 서버 상태로 명확히 보장합니다.

------

## 📤 Response (200 OK)

나가기 성공 시, **참여(attend)와 동일한 형태**로 응답합니다.

```json
{
  "status": 200,
  "success": true,
  "data": {
    "groupId": 10,
    "groupStatus": "RECRUITING",
    "participantCount": 4,
    "maxParticipants": 8,
    "myMembership": {
      "groupUserId": 44,
      "role": "MEMBER",
      "status": "LEFT",
      "joinedAt": "2025-12-19T16:10:20.1234567",
      "leftAt": "2025-12-19T18:20:10.5555555"
    },
    "serverTime": "2025-12-19T18:20:10.9999999"
  }
}
```

------

**🧩 응답 필드 설명 (AttendGroupV2Response 동일)**

| 필드             | 타입          | 설명                                                  |
| ---------------- | ------------- | ----------------------------------------------------- |
| groupId          | Long          | 모임 ID                                               |
| groupStatus      | String        | 나가기 처리 후 모임 상태(FULL→RECRUITING 복귀 가능)   |
| participantCount | Long          | 현재 ATTEND 인원 수                                   |
| maxParticipants  | Integer       | 모임 정원                                             |
| myMembership     | Object        | 내 멤버십 정보(나가기 반영: status=LEFT, leftAt 세팅) |
| serverTime       | LocalDateTime | 서버 기준 응답 시간                                   |

------

**📝 특징 및 주의사항**

- 나가기는 **ATTEND 상태에서만 가능**
- 호스트는 leave 불가
- 나가면 `LEFT + leftAt 기록`
- 나가기 이후 **FULL → RECRUITING 자동 복귀**(자리가 생기면 다시 모집 가능)
- 응답 포맷은 attend와 동일

## 10. 승인

### **POST /api/v2/groups/{groupId}/attendance/{targetUserId}/approve**

 Approval Required 모임 전용. `APPROVAL_REQUIRED` 모임에서 **호스트가 PENDING 사용자를 승인**하여 `ATTEND`로 전환합니다.

- **PENDING → ATTEND**
- 호스트만 가능

### 📥 Request

**Headers**

| 이름          | 값               | 필수          |
| ------------- | ---------------- | ------------- |
| Authorization | Bearer {JWT}     | O             |
| Content-Type  | application/json | X (바디 없음) |

**Path Variables**

| 이름         | 타입 | 필수 | 설명              |
| ------------ | ---- | ---- | ----------------- |
| groupId      | Long | O    | 모임 ID           |
| targetUserId | Long | O    | 승인 대상 유저 ID |

**Body**

- 없음 (`{}` 보내도 무방)

### 📤 Response (200 OK)

```json
{
  "status": 200,
  "success": true,
  "data": {
    "groupId": 1,
    "groupStatus": "RECRUITING",
    "joinPolicy": "APPROVAL_REQUIRED",
    "participantCount": 1,
    "maxParticipants": 5,
    "myMembership": {
      "groupUserId": 2,
      "role": "MEMBER",
      "status": "PENDING",
      "joinedAt": "2025-12-23T15:58:43.6054962",
      "leftAt": null
    },
    "serverTime": "2025-12-23T15:58:43.6155677"
  }
}
```

**❗ 오류 케이스(대표)**

- **401 Unauthorized**: 인증 실패
- **403 Forbidden**: 호스트가 아님
- **404 Not Found**: groupId 또는 targetUserId에 해당하는 리소스 없음
- **409 Conflict / 400 정책 오류**
  - 대상이 `PENDING`이 아님(이미 ATTEND/REJECTED/LEFT/KICKED/BANNED 등)
  - 모임 joinPolicy가 승인제가 아님

------

## 11. 거절

### **POST /api/v2/groups/{groupId}/attendance/{targetUserId}/reject**

 Approval Required 모임 전용. 호스트가 **PENDING 사용자를 거절**하여 `REJECTED`로 전환합니다.

- **PENDING → REJECTED**
- 호스트만 가능

### **📥 Request**

**Headers**

| 이름          | 값               | 필수          |
| ------------- | ---------------- | ------------- |
| Authorization | Bearer {JWT}     | O             |
| Content-Type  | application/json | X (바디 없음) |

**Path Variables**

| 이름         | 타입 | 필수 | 설명              |
| ------------ | ---- | ---- | ----------------- |
| groupId      | Long | O    | 모임 ID           |
| targetUserId | Long | O    | 승인 대상 유저 ID |

**Body**

- 없음 (`{}` 보내도 무방)

### 📤 Response (200 OK)

```json
{
  "status": 200,
  "success": true,
  "data": {
    "groupId": 1,
    "groupStatus": "RECRUITING",
    "joinPolicy": "APPROVAL_REQUIRED",
    "participantCount": 2,
    "maxParticipants": 5,
    "targetMembership": {
      "userId": 104,
      "groupUserId": 3,
      "status": "REJECTED"
    },
    "serverTime": "2025-12-23T16:00:53.9521493"
  }
}
```

`targetMembership.status = "REJECTED"` 로 내려옵니다.

**❗ 오류 케이스(대표)**

approve와 동일 (PENDING이 아닌 경우 등)

------

## 12. 강퇴

### **POST /api/v2/groups/{groupId}/attendance/{targetUserId}/kick**

호스트가 모임 참여자를 **강퇴**하여 `KICKED`로 전환합니다.

- 일반적으로 **ATTEND → KICKED**
- 호스트만 가능
- 강퇴 후 `participantCount(ATTEND)`가 줄어들 수 있으며, FULL이면 RECRUITING 복귀 같은 후처리가 있을 수 있습니다(내부 정책에 맞춤)

### **📥 Request**

**Headers**

| 이름          | 값               | 필수 |
| ------------- | ---------------- | ---- |
| Authorization | Bearer {JWT}     | O    |
| Content-Type  | application/json | X    |

**Path Variables**

| 이름         | 타입 | 필수 | 설명              |
| ------------ | ---- | ---- | ----------------- |
| groupId      | Long | O    | 모임 ID           |
| targetUserId | Long | O    | 강퇴 대상 유저 ID |

**Body**

- 없음

### **📤 Response (200 OK)**

```json
{
  "status": 200,
  "success": true,
  "data": {
    "groupId": 1,
    "groupStatus": "RECRUITING",
    "joinPolicy": "FREE",
    "participantCount": 2,
    "maxParticipants": 5,
    "targetMembership": {
      "userId": 103,
      "groupUserId": 3,
      "status": "KICKED"
    },
    "serverTime": "2025-12-23T16:06:47.8129076"
  }
}
```

**❗ 오류 케이스(대표)**

- **403 Forbidden**: 호스트가 아님
- **409 Conflict / 400 정책 오류**
  - 대상이 ATTEND가 아니라 강퇴 불가(예: 이미 LEFT/KICKED/BANNED/REJECTED/PENDING 등)
  - 호스트 자신을 kick 시도

------

## 13. 차단

### **POST /api/v2/groups/{groupId}/attendance/{targetUserId}/ban**

호스트가 특정 유저를 **차단**하여 `BANNED` 상태로 전환합니다.

- ATTEND 사용자라면 **ATTEND → BANNED** (즉시 참여 불가 처리)
- 과거 멤버십이 없더라도, 정책에 따라 차단 “기록”을 만들 수 있습니다(프로젝트 정책에 맞춤)
- 호스트만 가능

### **📤 Response (200 OK)**

```json
{
  "status": 200,
  "success": true,
  "data": {
    "groupId": 1,
    "groupStatus": "RECRUITING",
    "joinPolicy": "FREE",
    "participantCount": 2,
    "maxParticipants": 5,
    "targetMembership": {
      "userId": 103,
      "groupUserId": 2,
      "status": "BANNED"
    },
    "serverTime": "2025-12-23T16:08:07.5338729"
  }
}
```

**❗ 오류 케이스(대표)**

- **403 Forbidden**: 호스트가 아님
- **409 Conflict / 400 정책 오류**
  - 이미 BANNED인 유저를 다시 ban
  - 호스트 자신을 ban 시도
  - 정책상 ban 불가 상태

------

## 14. 차단 해제

### **POST /api/v2/groups/{groupId}/attendance/{targetUserId}/unban**

호스트가 **차단된 유저를 차단 해제**합니다.

- **BANNED → (차단 해제 상태로 복귀)**
- “복귀 상태”는 프로젝트 정책에 따라 다를 수 있습니다.
  - 예: `LEFT`로 돌리거나, “일반 상태(LEFT)”로 두고 재참여는 attend에서 처리
- 호스트만 가능

### **📤 Response (200 OK)**

```json
{
  "status": 200,
  "success": true,
  "data": {
    "groupId": 1,
    "groupStatus": "RECRUITING",
    "joinPolicy": "FREE",
    "participantCount": 2,
    "maxParticipants": 5,
    "targetMembership": {
      "userId": 103,
      "groupUserId": 2,
      "status": "KICKED"
    },
    "serverTime": "2025-12-23T16:08:43.0092063"
  }
}
```

`targetMembership.status`가 “차단 해제 후 KICKED 상태”로 내려옵니다.

**❗ 오류 케이스(대표)**

- **403 Forbidden**: 호스트가 아님
- **409 Conflict / 400 정책 오류**
  - 대상이 BANNED가 아닌데 unban 시도

------

## 15. 강퇴 대상 조회

### **GET /api/v2/groups/{groupId}/attendance/kick-targets**

호스트가 **현재 강퇴 가능한 대상 목록**을 조회합니다.

- 일반적으로 `ATTEND` 상태 중 **HOST 본인을 제외한 대상**
- 정책에 따라 MANAGER 제외 등 확장 가능

### **📥 Request**

**Headers**

| 이름          | 값           | 필수 |
| ------------- | ------------ | ---- |
| Authorization | Bearer {JWT} | O    |

**Path Variables**

| 이름    | 타입 | 필수 |
| ------- | ---- | ---- |
| groupId | Long | O    |

### **📤 Response (200 OK) `**

```json
{
  "status": 200,
  "success": true,
  "data": {
    "groupId": 1,
    "targets": [
      {
        "userId": 103,
        "nickName": "KickMember1",
        "profileImage": null,
        "groupUserId": 3,
        "status": "ATTEND",
        "joinedAt": "2025-12-23T16:06:20.216063"
      },
      {
        "userId": 104,
        "nickName": "KickMember2",
        "profileImage": null,
        "groupUserId": 2,
        "status": "ATTEND",
        "joinedAt": "2025-12-23T16:04:16.415618"
      }
    ],
    "serverTime": "2025-12-23T16:06:26.3672819"
  }
}
```

**❗ 오류 케이스**

- 401, 403(호스트 아님), 404(group 없음)

------

## 16. 차단 대상 조회

### **GET /api/v2/groups/{groupId}/attendance/ban-targets**

호스트가 **차단 가능한 대상 목록**을 조회합니다.

- 일반적으로 “현재 모임에 관여한 유저 중 BANNED가 아닌 사용자” 혹은 “ATTEND/LEFT/KICKED 등”

요청은 kick-targets와 동일

### 📤 Response (200 OK) 

```json
{
  "status": 200,
  "success": true,
  "data": {
    "groupId": 1,
    "targets": [
      {
        "userId": 103,
        "nickName": "BanMembers1",
        "profileImage": null,
        "groupUserId": 2,
        "status": "ATTEND",
        "joinedAt": "2025-12-23T16:09:32.24421"
      },
      {
        "userId": 104,
        "nickName": "BanMembers2",
        "profileImage": null,
        "groupUserId": 3,
        "status": "ATTEND",
        "joinedAt": "2025-12-23T16:07:49.3982"
      }
    ],
    "serverTime": "2025-12-23T16:10:10.6443403"
  }
}
```

응답 구조는 kick-targets와 유사하게 `targets` 배열을 포함합니다.

------

## 17. 차단된 유저 목록 조회

### **GET /api/v2/groups/{groupId}/attendance/banned-targets**

호스트가 **현재 BANNED 상태인 유저 목록**을 조회합니다.

### **📥 Request**

- Authorization 필수
- groupId path variable

### **📤 Response (200 OK) **

```json
{
  "status": 200,
  "success": true,
  "data": {
    "groupId": 1,
    "targets": [
      {
        "userId": 103,
        "nickName": "BanMembers1",
        "profileImage": null,
        "groupUserId": 2,
        "status": "BANNED",
        "joinedAt": "2025-12-23T16:09:32.24421"
      }
    ],
    "serverTime": "2025-12-23T16:11:00.8673094"
  }
}
```