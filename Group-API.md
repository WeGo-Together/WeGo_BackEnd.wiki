# 📘 Group API (Minimal Spec - v1)

## **1. 노출 모임 목록 조회**

### **GET /api/v1/groups**

노출된 모임 목록을 커서 기반 무한 스크롤로 조회합니다.

keyword에 포함하는 태그(tag), 제목(title), 장소(location)와 일치하는 모임을 OR 조건으로 검색합니다.

### **📥 Request**

**Query Parameters**

- keyword (optional, String)
  - 검색 키워드
  - tag, title, location 중 하나라도 일치하면 OR 조건으로 검색
- cursor (optional, Number)
  - 마지막으로 받은 아이템의 식별자
  - 첫 페이지 조회 시에는 생략
- size (required, Number)
  - 한 번에 조회할 최대 개수 (예: 20)

**Example Endpoint**

GET https://{baseUrl}/api/v1/groups?keyword=스터디&cursor=123&size=20


### 📤 Response (200 OK)

```java
{
  "success": true,
  "data": {
    "items": [
      {
        "id": 101,
        "title": "강남에서 하는 자바 스터디",
        "location": "서울 강남구",
        "locationDetail": "강남역 2번 출구 근처 카페",
        "startTime": "2025-12-10T19:00:00",
        "endTime": "2025-12-10T21:00:00",
        "images": [
          "https://cdn.example.com/groups/101/main.jpg",
          "https://cdn.example.com/groups/101/sub_1.jpg"
        ],
        "tags": [
          "자바",
          "백엔드",
          "스터디"
        ],
        "description": "자바 백엔드 신입 준비하는 분들을 위한 스터디입니다. 기본 문법부터 JPA, Spring까지 차근차근 진행해요.",
        "participantCount": 8,
        "maxParticipants": 10,
        "createdBy": {
          "userId": 1,
          "nickName": "코딩하는두더지",
          "profileImage": "https://cdn.example.com/profiles/1/profile.png"
        },
        "createdAt": "2025-11-20T15:30:00",
        "updatedAt": "2025-11-25T10:15:00",
        "joinedCount": 8
      },
      {
        "id": 100,
        "title": "Vue.js로 프론트엔드 입문하기",
        "location": "온라인",
        "locationDetail": "디스코드 음성 채널",
        "startTime": "2025-12-12T20:00:00",
        "endTime": "2025-12-12T22:00:00",
        "images": [
          "https://cdn.example.com/groups/100/main.jpg"
        ],
        "tags": [
          "Vue",
          "프론트엔드",
          "웹개발"
        ],
        "description": "Vue.js 공식 문서 기반으로 컴포넌트, 라우터, 상태관리까지 실습 위주로 진행합니다.",
        "participantCount": 5,
        "maxParticipants": 10,
        "createdBy": {
          "userId": 2,
          "nickName": "frontend_novice",
          "profileImage": null
        },
        "createdAt": "2025-11-18T09:00:00",
        "updatedAt": "2025-11-22T21:40:00",
        "joinedCount": 5
      }
    ],
    "nextCursor": 99
  }
}
```

- success : API 응답 성공 여부
- data.items : 모임 목록 데이터 배열
  - id : 모임 식별 번호
  - title : 모임 제목
  - location : 모임 기본 위치 정보
  - locationDetail : 모임 상세 위치 정보
  - startTime / endTime : 모임 시작/종료 일시 (ISO8601 형식, 예: 2025-12-10T19:00:00)
  - images : 모임 이미지 URL 목록 (첫 번째 이미지는 대표 이미지, 최대 3개)
  - tags : 모임 태그 목록
  - description : 모임 상세 설명
  - participantCount : 현재 참여 인원 수
  - maxParticipants : 최대 참여 인원 수 (예: 10)
  - createdBy : 모임 생성자 정보
    - userId : 생성자 식별 번호
    - nickName : 생성자 닉네임
    - profileImage : 프로필 이미지 URL, null이면 기본 이미지 사용
  - createdAt / updatedAt : 모임 생성/수정 일시 (ISO8601 형식 문자열)
  - joinedCount : 실제 참여 완료 인원 수
  - data.nextCursor : 다음 페이지 커서 값 (더 이상 데이터가 없으면 null)

## **2. 모임 생성**

 ### **POST /api/v1/groups**

새로운 모임을 생성합니다.
 로그인한 유저가 모임 생성자가 되며, 모임 정보와 함께 최대 3장의 이미지를 업로드할 수 있습니다

이 API는 **`multipart/form-data`** 형식으로 요청합니다.
 JSON만 보내는 방식이 아니라, **JSON + 파일을 하나의 요청으로 전송**합니다.

### **📥 Request**

**Headers**

- `Authorization: Bearer {accessToken}`
- `Content-Type: multipart/form-data`

**Body (multipart/form-data)**

요청은 `multipart/form-data` 형식이며, **두 종류의 파트**로 구성됩니다.

1. `request` (JSON, required)
   - 모임의 기본 정보(JSON 문자열)를 담는 파트
2. `images` (File[], optional)
   - 업로드할 이미지 파일들 (0개 ~ 최대 3개까지)
   - 같은 키 이름을 여러 번 사용하여 배열처럼 전송

### **Part 1: `request` (JSON)**

**Part name**: `request`
 **Content-Type**: `application/json`

```java
{
  "title": "강남에서 하는 자바 스터디",
  "location": "서울 강남구",
  "locationDetail": "강남역 2번 출구 근처 카페",
  "startTime": "2025-12-10T19:00:00",
  "endTime": "2025-12-10T21:00:00",
  "tags": [
    "자바",
    "백엔드",
    "스터디"
  ],
  "description": "자바 백엔드 신입 준비하는 분들을 위한 스터디입니다.",
  "maxParticipants": 10
}
```

- `title` (String, required) : 모임 제목
- `location` (String, required) : 모임 기본 위치 정보
- `locationDetail` (String, required) : 모임 상세 위치 정보
- `startTime` (String, required) : 모임 시작 일시, ISO 8601 형식 문자열 (예: `2025-12-10T19:00:00`)
- `endTime` (String, required) : 모임 종료 일시, ISO 8601 형식 문자열
- `tags` (String[], required) : 모임 태그 목록
- `description` (String, required) : 모임 상세 설명
- `maxParticipants` (Number, required) : 최대 참여 인원 (예: 10)

`request` JSON 안에는 더 이상 `images` 필드가 없습니다. 실제 이미지 파일은 **별도의 `images` 파트**로 전송합니다.

### **Part 2: `images` (File[])**

**Part name**: `images`
 **Type**: File (여러 개 가능, 최대 3장)

- `images`는 선택값입니다.
- 같은 이름(`images`)으로 여러 파일을 보내면 배열처럼 처리합니다.
- 허용 포맷 예: `image/jpeg`, `image/png`
- 서버는
  - 업로드된 파일을 저장소(S3 등)에 저장하고
  - 그 경로로부터 이미지 URL을 생성한 뒤
  - 응답의 `data.images` 필드에 URL 목록으로 내려줍니다.
- 첫 번째 이미지는 대표 이미지로 사용합니다.

**Example Endpoint**

```http
POST https://{baseUrl}/api/v1/groups
Authorization: Bearer {accessToken}
Content-Type: multipart/form-data
```

### 📤 Response (201 Created)

```java
{
  "success": true,
  "data": {
    "id": 6,
    "title": "강남에서 하는 자바 스터디",
    "location": "서울 강남구",
    "locationDetail": "강남역 2번 출구 근처 카페",
    "startTime": "2025-12-10T19:00:00",
    "endTime": "2025-12-10T21:00:00",
    "images": [
      "https://bucket-codeit-igo.s3.ap-northeast-2.amazonaws.com/groups/6/20251202142906_0_48da8d14-3bab-46c1-bee1-8431617f6238.jpg",
      "https://bucket-codeit-igo.s3.ap-northeast-2.amazonaws.com/groups/6/20251202142906_1_723e97f3-4fc3-4b27-9eea-cb9f2baa9e39.jpg"
    ],
    "tags": [
      "자바",
      "백엔드",
      "스터디"
    ],
    "description": "자바 백엔드 신입 준비하는 분들을 위한 스터디입니다.",
    "participantCount": 1,
    "maxParticipants": 10,
    "createdBy": {
      "userId": 1,
      "nickName": "test",
      "profileImage": null
    },
    "createdAt": "2025-12-02T14:29:06.3271965",
    "updatedAt": "2025-12-02T14:29:06.3271965",
    "joinedCount": 1
  }
}
```

- `success` : API 응답 성공 여부
- `data.id` : 모임 식별 번호
- `data.title` : 모임 제목
- `data.location` / `data.locationDetail` : 모임 기본/상세 위치 정보
- `data.startTime` / `data.endTime` : 모임 시작/종료 일시 (ISO 8601 형식 문자열)
- `data.images` : 모임 이미지 URL 목록 (첫 번째 이미지는 대표 이미지, 최대 3장)
- `data.tags` : 모임 태그 목록
- `data.description` : 모임 상세 설명
- `data.participantCount` : 현재 참여 인원 수 (생성 시 기본 1명 = 생성자)
- `data.maxParticipants` : 최대 참여 인원
- `data.createdBy` : 모임 생성자 정보
  - `userId` : 생성자 식별 번호
  - `nickName` : 생성자 닉네임
  - `profileImage` : 프로필 이미지 URL, `null`이면 이미지 없음 또는 기본 이미지 사용
- `data.createdAt` / `data.updatedAt` : 모임 생성/수정 일시 (ISO 8601 형식 문자열)
- `data.joinedCount` : 실제 참여 완료 인원 수

## 3. 모임 수정

 ### PATCH /api/v1/groups/{groupId}

기존 모임 정보를 수정합니다.
 로그인한 유저가 해당 모임의 생성자일 때만 수정할 수 있습니다.

모임 생성과 동일하게,
 **모임 기본 정보(JSON) + 이미지 파일들을 함께 수정할 수 있도록 `multipart/form-data` 형식**을 사용합니다.

### 📥 Request

**Path Parameter**

- `groupId` (Number, required) : 수정할 모임 ID

**Headers**

- `Authorization: Bearer {accessToken}`
- `Content-Type: multipart/form-data`

### Body (multipart/form-data)

모든 필드는 **선택(optional)**이며, **보낸 값만 수정**됩니다.

요청은 다음과 같은 **두 종류 파트**로 구성됩니다.

1. `request` (JSON, optional)
2. `images` (File[], optional)

둘 중 하나만 보내도 되고, 둘 다 보낼 수도 있습니다.

### **Part 1: `request` (JSON, optional)**

- **Part name**: `request`
-  **Content-Type**: `application/json`

```json
{
  "title": "강남에서 하는 자바 스터디 (리팩토링 버전)",
  "location": "서울 강남구",
  "locationDetail": "강남역 2번 출구 근처 카페",
  "startTime": "2025-12-10T19:30:00",
  "endTime": "2025-12-10T21:30:00",
  "tags": [
    "자바",
    "백엔드",
    "리팩토링"
  ],
  "description": "자바 백엔드 신입 준비하는 분들을 위한 스터디입니다. 리팩토링 세션이 추가되었습니다.",
  "maxParticipants": 12
}
```

- `title` (String, optional) : 수정할 모임 제목
- `location` (String, optional) : 수정할 모임 기본 위치 정보
- `locationDetail` (String, optional) : 수정할 모임 상세 위치 정보
- `startTime` (String, optional) : 수정할 모임 시작 일시 (ISO 8601)
- `endTime` (String, optional) : 수정할 모임 종료 일시 (ISO 8601)
- `tags` (String[], optional) : 새 태그 목록 (**전체 교체**)
- `description` (String, optional) : 수정할 상세 설명
- `maxParticipants` (Number, optional) : 수정할 최대 참여 인원

`request` 안에 `images` 필드는 없습니다. 이미지는 항상 `images` 파일 파트로만 관리합니다.

### **Part 2: `images` (File[], optional)**

**Part name**: `images`
**Type**: File (0개~최대 3개)

- `images` 파트를 **보내지 않으면 → 기존 이미지 그대로 유지**
- `images` 파트를 **1개 이상 보내면 → 기존 이미지 전체 삭제 후, 새로 업로드한 이미지 목록으로 교체**
- 첫 번째 이미지는 대표 이미지로 사용
- 허용 포맷 예: `image/jpeg`, `image/png`

**Example Endpoint**

```http
PATCH https://{baseUrl}/api/v1/groups/201
Authorization: Bearer {accessToken}
Content-Type: multipart/form-data
```


### 📤 Response (200 OK)

```json
{
  "success": true,
  "data": {
    "id": 201,
    "title": "강남에서 하는 자바 스터디 (리팩토링 버전)",
    "location": "서울 강남구",
    "locationDetail": "강남역 2번 출구 근처 카페",
    "startTime": "2025-12-10T19:30:00",
    "endTime": "2025-12-10T21:30:00",
    "images": [
      "https://cdn.example.com/groups/201/main.jpg"
    ],
    "tags": [
      "자바",
      "백엔드",
      "리팩토링"
    ],
    "description": "자바 백엔드 신입 준비하는 분들을 위한 스터디입니다. 리팩토링 세션이 추가되었습니다.",
    "participantCount": 8,
    "maxParticipants": 12,
    "createdBy": {
      "userId": 1,
      "nickName": "코딩하는두더지",
      "profileImage": "https://cdn.example.com/profiles/1/profile.png"
    },
    "createdAt": "2025-11-20T15:30:00",
    "updatedAt": "2025-11-25T12:00:00",
    "joinedCount": 8
  }
}
```

- `success` : API 응답 성공 여부
- `data.id` : 모임 식별 번호
- `data.title` : 모임 제목
- `data.location` / `data.locationDetail` : 모임 기본/상세 위치 정보
- `data.startTime` / `data.endTime` : 모임 시작/종료 일시 (ISO 8601 형식 문자열)
- `data.images` : 모임 이미지 URL 목록 (첫 번째 이미지는 대표 이미지, 최대 3장)
- `data.tags` : 모임 태그 목록
- `data.description` : 모임 상세 설명
- `data.participantCount` : 현재 참여 인원 수
- `data.maxParticipants` : 최대 참여 인원
- `data.createdBy` : 모임 생성자 정보
  - `userId` : 생성자 식별 번호
  - `nickName` : 생성자 닉네임
  - `profileImage` : 프로필 이미지 URL, `null`이면 기본 이미지 사용
- `data.createdAt` / `data.updatedAt` : 모임 생성/수정 일시 (ISO 8601 형식 문자열)
- `data.joinedCount` : 실제 참여 완료 인원 수

## 4.모임 삭제

 ### DELETE /api/v1/groups/{groupId}

 모임 생성자가 자신의 모임을 삭제합니다. 삭제된 모임은 더 이상 조회되지 않습니다.

### 📥 Request

**Path Parameter**

- `groupId` (Number, required) : 삭제할 모임 ID

**Headers**

- `Authorization: Bearer {accessToken}`

**Body**

- 없음

**Example Endpoint**

```http
DELETE https://{baseUrl}/api/v1/groups/201
Authorization: Bearer {accessToken}
```

### 📤 Response (200 OK)

```json
{
  "success": true,
  "data": {
    "message": "모임이 삭제되었습니다."
  }
}
```

- `success` : API 응답 성공 여부
- `data.message` : 삭제 성공 메시지

## 5. 모임 상세 조회

 ### GET /api/v1/groups/{groupId}

특정 모임의 상세 정보를 조회합니다.
현재 로그인한 유저 기준으로 `userStatus`(참여 여부/참여 시간)와 `joinedMembers`(참여자 목록)를 함께 제공합니다.

### 📥 Request

**Path Parameter**

- `groupId` (Number, required) : 상세 조회할 모임 ID

**Headers**

- `Authorization: Bearer {accessToken}` (선택, 비로그인 허용 시 미포함 가능)

**Body**

- 없음

**Example Endpoint**

```http
GET https://{baseUrl}/api/v1/groups/201
Authorization: Bearer {accessToken}
```

### 📤 Response (200 OK)

```json
{
  "success": true,
  "data": {
    "id": 201,
    "title": "강남에서 하는 자바 스터디",
    "location": "서울 강남구",
    "locationDetail": "강남역 2번 출구 근처 카페",
    "startTime": "2025-12-10T19:00:00",
    "endTime": "2025-12-10T21:00:00",
    "images": [
      "https://cdn.example.com/groups/201/main.jpg",
      "https://cdn.example.com/groups/201/sub_1.jpg",
      "https://cdn.example.com/groups/201/sub_2.jpg"
    ],
    "tags": [
      "자바",
      "백엔드",
      "스터디"
    ],
    "description": "자바 백엔드 신입 준비하는 분들을 위한 스터디입니다.",
    "participantCount": 8,
    "maxParticipants": 10,
    "createdBy": {
      "userId": 1,
      "nickName": "코딩하는두더지",
      "profileImage": "https://cdn.example.com/profiles/1/profile.png"
    },
    "createdAt": "2025-11-20T15:30:00",
    "updatedAt": "2025-11-25T10:15:00",
    "userStatus": {
      "isJoined": true,
      "joinedAt": "2025-11-21T09:00:00"
    },
    "joinedMembers": [
      {
        "userId": 1,
        "nickName": "코딩하는두더지",
        "profileImage": "https://cdn.example.com/profiles/1/profile.png",
        "joinedAt": "2025-11-20T15:30:00"
      },
      {
        "userId": 3,
        "nickName": "backend_hopeful",
        "profileImage": null,
        "joinedAt": "2025-11-21T09:00:00"
      }
    ]
  }
}
```

- `success` : API 응답 성공 여부
- `data.id` : 모임 식별 번호
- `data.title` : 모임 제목
- `data.location` / `data.locationDetail` : 모임 기본/상세 위치 정보
- `data.startTime` / `data.endTime` : 모임 시작/종료 일시 (ISO8601 형식 문자열)
- `data.images` : 모임 이미지 URL 목록 (첫 번째 이미지는 대표 이미지, 최대 3장)
- `data.tags` : 모임 태그 목록
- `data.description` : 모임 상세 설명
- `data.participantCount` : 현재 참여 인원 수
- `data.maxParticipants` : 최대 참여 인원 수
- `data.createdBy` : 모임 생성자 정보
  - `userId` : 생성자 식별 번호
  - `nickName` : 생성자 닉네임
  - `profileImage` : 프로필 이미지 URL, `null`이면 기본 이미지 또는 없음
- `data.createdAt` / `data.updatedAt` : 모임 생성/수정 일시 (ISO8601 형식 문자열)
- `data.userStatus` : 현재 로그인 유저의 모임 참여 상태
  - `isJoined` : 모임 참여 여부
  - `joinedAt` : 참여 시각 (미참여 시 `null`)
- `data.joinedMembers` : 모임 참여자 목록
  - `userId` : 참여자 유저 ID
  - `nickName` : 참여자 닉네임
  - `profileImage` : 참여자 프로필 이미지 URL (`null` 가능)
  - `joinedAt` : 해당 유저의 참여 시각

## 6. 내 모임 목록 조회

 ### GET /api/v1/groups/me

현재 로그인한 유저 기준으로 다음 세 가지 종류의 모임 목록을 조회합니다.

- `current` : 현재 참여 중인 모임
- `myPost` : 내가 생성한 모임
- `past` : 과거에 참여했던 모임

커서 기반 무한 스크롤 방식으로 `cursor`를 사용합니다.

### 📥 Request

**Query Parameterss**

- `type` (String, required) : 조회할 모임 타입
  - `current` : 현재 참여 중인 모임
  - `myPost` : 내가 만든 모임
  - `past` : 과거 참여 모임
- `cursor` (Number, optional) : 마지막으로 받은 아이템 기준 커서 (첫 페이지 조회 시 생략)
- `size` (Number, required) : 한 번에 조회할 최대 개수 (예: 20)

**Headers**

- `Authorization: Bearer {accessToken}`

**Body**

- 없음

**Example Endpoint**

```http
GET https://{baseUrl}/api/v1/groups/me?type=current&size=20
Authorization: Bearer {accessToken}
```

### 📤 Response (200 OK)

```json
{
  "success": true,
  "data": {
    "items": [
      {
        "id": 201,
        "title": "강남에서 하는 자바 스터디",
        "location": "서울 강남구",
        "locationDetail": "강남역 2번 출구 근처 카페",
        "startTime": "2025-12-10T19:00:00",
        "endTime": "2025-12-10T21:00:00",
        "images": [
          "https://cdn.example.com/groups/201/main.jpg"
        ],
        "tags": [
          "자바",
          "백엔드",
          "스터디"
        ],
        "description": "자바 백엔드 신입 준비하는 분들을 위한 스터디입니다.",
        "participantCount": 8,
        "maxParticipants": 10,
        "createdBy": {
          "userId": 1,
          "nickName": "코딩하는두더지",
          "profileImage": "https://cdn.example.com/profiles/1/profile.png"
        },
        "createdAt": "2025-11-20T15:30:00",
        "updatedAt": "2025-11-25T10:15:00",
        "joinedCount": 8
      }
    ],
    "nextCursor": null
  }
}
```

- `success` : API 응답 성공 여부
- `data.items` : 모임 목록 데이터 배열
  - `id` : 모임 식별 번호
  - `title` : 모임 제목
  - `location` / `locationDetail` : 모임 기본/상세 위치 정보
  - `startTime` / `endTime` : 모임 시작/종료 일시 (ISO8601 형식 문자열)
  - `images` : 모임 이미지 URL 목록 (첫 번째 이미지는 대표 이미지, 최대 3장)
  - `tags` : 모임 태그 목록
  - `description` : 모임 상세 설명
  - `participantCount` : 현재 참여 인원 수
  - `maxParticipants` : 최대 참여 인원 수
  - `createdBy` : 모임 생성자 정보
    - `userId` : 생성자 식별 번호
    - `nickName` : 생성자 닉네임
    - `profileImage` : 프로필 이미지 URL (`null`이면 기본 이미지 또는 없음)
  - `createdAt` / `updatedAt` : 모임 생성/수정 일시 (ISO8601 형식 문자열)
  - `joinedCount` : 모임 참여 완료 인원 수
- `data.nextCursor` : 다음 페이지 커서 값 (더 이상 데이터가 없으면 `null`)