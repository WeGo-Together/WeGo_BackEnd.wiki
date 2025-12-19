# 모임 도메인

## 1️⃣1단계: 프로젝트 킥오프 V2.0

🗣 기획자 : 이번 모임 서비스는 “사람들이 약속을 더 쉽게 만들고, 더 가볍게 참여할 수 있게” 만드는 것이 목표예요. 사용자는 모임을 직접 개설할 수 있고, 모임에는 언제(startTime), 어디서(location), 어떤 모임인지(description)가 명확하게 담겨야 합니다. 참여자는 모임을 찾아보고(목록/검색), 참여하거나(attend), 상황에 따라 나갈 수도(left) 있어야 해요.

모임은 항상 같은 흐름으로만 움직이도록, 모집 상태를 체계적으로 관리하려고 합니다. 기본은 `RECRUITING(모집중)`이고, 사람이 꽉 차면 `FULL(정원마감)`이 되며, 모집을 닫으면 `CLOSED(모집마감)`이 됩니다. 운영자가 모임을 취소하면 `CANCELLED(취소)`가 되고, 모임 시간이 지나면 `FINISHED(종료)`로 전환되는 흐름이에요. 이 상태는 아무렇게나 바뀌면 사용자 경험이 무너지기 때문에, 허용된 전이 규칙 안에서만 변경되도록 설계합니다.

모임은 “보기 좋은 모임”이 되어야 해서 이미지도 중요해요. 사용자는 이미지를 최대 3장까지 올릴 수 있고, 서버는 업로드된 이미지를 자동으로 **카드용(440x240)**과 **썸네일용(100x100)** 두 가지 버전으로 변환해서 관리합니다. 그래서 프론트는 화면에 맞게 이미지를 안정적으로 보여줄 수 있어요. 만약 이미지를 하나도 등록하지 않더라도, 서비스는 기본 이미지를 제공해서 빈 화면이 나오지 않게 합니다.

태그도 붙일 수 있어요. 태그는 “이 모임이 어떤 분위기인지”를 빠르게 전달하는 장치입니다. 사용자는 태그를 최대 10개까지 등록할 수 있고, 같은 태그를 중복 등록할 수는 없어요. 태그는 검색/목록에서도 함께 노출되어, 사용자가 원하는 모임을 더 쉽게 찾도록 도와줍니다.

마지막으로 운영 안정성도 챙겨야 합니다. 모임 생성은 스팸처럼 반복되지 않도록, 같은 사용자가 너무 자주 만들지 못하게 30초 쿨다운을 적용합니다. 또한 모임 참여는 모집중(`RECRUITING`)일 때만 가능하고, 정원이 차면 자동으로 `FULL`로 바뀌어 “참여 가능한지”가 한눈에 명확해집니다. 운영자(HOST)는 모임을 수정할 수 있지만, 취소되거나 종료된 모임은 더 이상 변경할 수 없도록 해서 데이터 일관성을 지킵니다.

## 2️⃣2단계: 요구사항 확인 V2.0

## 2-1. 모임 도메인 핵심 개념/정책 (코드에서 확정되는 부분)

### 1. 모임 상태(모집 상태) 정책

모임 상태는 `RECRUITING`(기본), `FULL`, `CLOSED`, `CANCELLED`, `FINISHED`로 관리합니다.

| 상태       | 의미                          |
| ---------- | ----------------------------- |
| RECRUITING | 모집중(기본값)                |
| FULL       | 정원마감(자동/수동 모두 가능) |
| CLOSED     | 모집마감 (더 이상 참가 불가)  |
| CANCELLED  | 모임취소(모임삭제)            |
| FINISHED   | 모임종료                      |

상태 전이(Transition)는 허용된 흐름만 가능합니다.

| 현재 상태           | 전이 가능한 상태                        |
| ------------------- | --------------------------------------- |
| RECRUITING          | FULL, CLOSED, CANCELLED, FINISHED       |
| FULL                | RECRUITING, CLOSED, CANCELLED, FINISHED |
| CLOSED              | CANCELLED, FINISHED                     |
| CANCELLED, FINISHED | 다른 상태로 전이 불가능                 |

- 모임을 생성하면 자동으로 RECRUITING 입니다.
- 최대 참가자 수에 도달하면 FULL 입니다.
- 더이상 모임 모집을 안하는 경우 CLOSED 입니다.
- 모임을 삭제하면 CANCELLED 입니다.(현재 삭제 정책과 다르므로 현재 사용 안한다고 봐도 됩니다.)
- 현재 시각이 모임 시작일자을 넘어서면 FINISHED 입니다.

### 2.시간 정책

- `startTime`은 필수이고, `endTime`은 선택(nullable)입니다.
- `endTime`이 존재할 경우 항상 `startTime < endTime`을 만족해야 합니다.
- 모임 시간 변경은 부분 수정도 허용합니다.

### 3. 수정 가능 상태(업데이트 제한)

- 모임이 삭제된 경우 수정은 불가능합니다.(= CANCELLED)
- 모임 상태가 CANCELLED 또는 FINISHED이면 수정 불가능합니다.
- RECRUITING, FULL, CLOSED 상태에서는 수정 가능합니다.

### 4. 모임 참가자 수 정책

- 모임 참가자 수는 필수로 최대 12명 이하로 모임 참가자를 모집할 수 있니다.
- 최초로 모임을 생성하면 생성자는 자동으로 해당 모임에 참여됩니다.

### 5. 모임 참석/탈퇴(멤버십) 정책

참가자 역할은 HOST, MEMBER 두 가지가 존재합니다.

| 참가자 역할 | 의미        |
| ----------- | ----------- |
| HOST        | 모임 운영자 |
| MEMBER      | 모임 참여자 |

| 참가자 상태 | 의미      |
| ----------- | --------- |
| ATTEND      | 모임 참여 |
| LEFT        | 모임 탈퇴 |

- 모임 상태 변화 규칙
  - 모임 탈퇴하는 경우: ATTEND → LEFT + 모임 참여 시각을 NULL로 갱신
  - 모임 재참여하는 경우: ATTEND로 복귀 + 모임 참여 시각을 현재 시간으로 갱신

### 6. 이미지 정책

- 모임의 이미지는 최대 3장 이미지를 등록할 수 있습니다.
- 대표 이미지는 한 개이며, 같은 모임 내 이미지 순서는 중복 불가능합니다.
- 0번째 인덱스로 전달된 이미지가 대표 이미지입니다.
- 이미지 생성 시 반드시 아래 2개 variant URL이 필요합니다.
  - `CARD_440_240` (필수)
  - `THUMBNAIL_100_100` (필수)
- variant 타입은 이미지별로 중복 불가능합니다.
- 이미지 업로드는 별도 API로 multipart 업로드가 존재합니다.
- 모임에 이미지가 존재하지 않으면 기본 이미지를 제공합니다.

### 7. 태그 정책

- 같은 모임에 같은 태그는 중복 불가능합니다.
- 태그는 최대 10개의 태그를 포함할 수 있고 각 태그 문자 길이는 8글자 이하입니다. 

## 2-2. 기능 요구사항  v2.0

### 1. 모임 이미지 사전 업로드 (Pre-upload)

모임 생성/수정에서 이미지를 바로 저장하지 않고, 먼저 이미지를 업로드한 뒤 **imageKey**를 발급받아 모임에 연결하는 방식입니다.

- 로그인된 사용자만 업로드할 수 있습니다.
- 한 번에 업로드할 수 있는 이미지는 최대 3장입니다.
- 업로드한 이미지는 서버에서 자동으로 2가지 크기로 변환되어 저장됩니다.
  - 카드용: 440x240 (CARD_440_240)
  - 썸네일: 100x100 (THUMBNAIL_100_100)
- 업로드가 완료되면 각 이미지마다 `imageKey`가 발급됩니다.
- `imageKey`는 **모임 생성/수정 시 images 또는 imageKeys로 전달하여 모임에 연결**할 수 있습니다.
- 업로드한 이미지의 소유자는 업로드한 사용자이며, 다른 사용자가 해당 `imageKey`로 모임에 이미지를 연결할 수 없습니다. (소유자 불일치 시 오류)

### 2. 모임 생성

- 로그인된 사용자만 생성할 수 있습니다.
- 같은 사용자는 모임 생성 요청을 너무 자주 할 수 없습니다.
  - 생성 후 **30초 동안 다시 생성할 수 없는 쿨다운 정책**이 적용됩니다.
- 모임 생성 시 기본 상태는 `RECRUITING`(모집중) 입니다.
- 모임 생성자는 자동으로 해당 모임의 `HOST`(운영자)로 참여됩니다.

**입력 항목(요청값) 정책**

- title: 모임 제목, 필수, 50자 이하
- location: 모임 위치(주소의 큰 범위), 필수, 100자 이하
- locationDetail: 모임 위치 상세(예: 몇 층/몇 호), 선택
- startTime: 모임 시작 시간, 필수, 현재 시각 이후여야 함
- endTime: 모임 종료 시간, 선택, 현재 시각 이후여야 함
  - 단, endTime이 있다면 `startTime < endTime`을 만족해야 함
- description: 모임 설명, 필수
- maxParticipants: 최대 인원, 필수, 최소 2명 이상 ~ 최대 12명 이하
- tags: 태그 목록, 선택
- images: 이미지 목록, 선택
  - images는 `imageKey`를 포함해야 하며, 이 `imageKey`는 “사전 업로드”를 통해 발급된 값이어야 함
  - 이미지 소유자가 모임 생성자와 다르면 등록 불가

**이미지 등록 규칙(생성 시)**

- 이미지가 전달되면 서버는 해당 `imageKey`를 Redis에서 확인(consume)하여 모임에 저장합니다.
- 정렬 순서(sortOrder)는
  - 요청에 sortOrder가 있으면 그 값을 사용하고,
  - 없으면 전달된 순서대로 0부터 자동 부여됩니다.
- (참고) “대표 이미지”는 일반적으로 `sortOrder=0`을 의미합니다.

### 3. 모임 상세 조회

- 로그인하지 않은 사용자도 모임 상세 조회가 가능합니다.
- 로그인한 사용자의 경우, 응답에 **내 참여 상태(myMembership)**가 포함됩니다.
- 모임 참가자 목록(joinedMembers)은 조회하는 사용자의 권한에 따라 노출 범위가 다릅니다.

**참가자 목록 노출 정책**

- 모임 운영자(HOST)가 조회하는 경우:
  - 모든 참가자(ATTEND/LEFT/KICKED/BANNED)를 볼 수 있습니다.
  - 각 참가자의 상태(status)와 탈퇴/강퇴 시각(leftAt)도 확인할 수 있습니다.
- 운영자가 아닌 사용자(또는 비로그인)가 조회하는 경우:
  - 현재 참여 중인 사용자(ATTEND)만 볼 수 있습니다.

### 4. 모임 목록 조회 (검색 및 필터)

- 모임 목록은 누구나 조회할 수 있습니다.
- 목록은 검색/필터 조건을 적용할 수 있습니다.
- 목록 조회는 “페이지 번호” 방식이 아니라 **커서 기반 방식**입니다.
  - 예: 이전 요청에서 받은 nextCursor를 다음 요청의 cursor로 전달하여 다음 목록을 가져옵니다.

**조회 크기(size) 정책**

- 한 번에 가져올 수 있는 개수는 최소 1개, 최대 50개입니다.
- 요청 size가 50을 넘으면 50으로 제한됩니다.

**검색 조건**

- keyword: 키워드가 있으면 제목/설명 기반으로 검색됩니다. (구체 기준은 QueryRepository 정책)

**필터 정책 (filter)**

filter는 세 가지이며 기본값은 ACTIVE 입니다.

- ACTIVE: 기본적으로 사용자에게 노출되는 모임(모집중/정원마감/모집마감)
- ARCHIVED: 종료/취소된 모임
- ALL: 전체

| filter   | 기본 포함 상태(include)  |
| -------- | ------------------------ |
| ACTIVE   | RECRUITING, FULL, CLOSED |
| ARCHIVED | CANCELLED, FINISHED      |
| ALL      | 전체(조건 미적용)        |

추가로 includeStatuses / excludeStatuses를 직접 지정할 수도 있습니다.

- includeStatuses가 있으면 filter의 기본 include는 무시됩니다.
- excludeStatuses가 있으면 해당 상태는 제외됩니다.
- include와 exclude가 동시에 충돌하면 exclude가 우선됩니다.

**목록에서 제공되는 참여 가능 여부**

목록 응답에는 다음 정보가 포함됩니다.

- remainingSeats: 남은 자리 수 (maxParticipants - participantCount)
- joinable: “참여 버튼 활성화 여부”
  - RECRUITING 이면서 남은 자리가 1 이상이면 true
  - FULL/CLOSED/CANCELLED/FINISHED 는 false

### 5. 모임 참여(Attend)

- 로그인한 사용자만 참여할 수 있습니다.
- 모임 운영자(HOST)는 자기 모임에 참여 요청을 할 수 없습니다.
- 참여 가능한 모임 상태는 `RECRUITING`(모집중)만 허용합니다.
  - FULL/CLOSED/CANCELLED/FINISHED는 참여 불가

**참여 처리 규칙**

- 이전에 참여 기록이 없는 사용자:
  - `MEMBER` 역할로 새로 참가 기록을 생성합니다.
  - 상태는 `ATTEND`로 설정됩니다.
- 이전에 참여 기록이 있는 사용자:
  - BANNED면 참여 불가
  - 이미 ATTEND 상태면 “이미 참여 중” 오류
  - LEFT 또는 KICKED 상태면 재참여 가능
    - 상태를 ATTEND로 되돌리고 joinedAt을 현재 시각으로 갱신합니다.

**정원 초과 방지 및 상태 자동 변경**

- 참여 처리 후 현재 ATTEND 인원 수를 다시 계산합니다.
- ATTEND 인원 수가 maxParticipants를 초과하면 참여는 실패(롤백)됩니다.
- ATTEND 인원 수가 maxParticipants와 같아지는 순간,
  - 모임 상태가 RECRUITING이면 `FULL`로 자동 변경됩니다.

### 6. 모임 탈퇴(Left)

- 로그인한 사용자만 탈퇴할 수 있습니다.
- 모임 운영자(HOST)는 탈퇴할 수 없습니다.
- 탈퇴 가능한 상태는 `ATTEND`인 경우에만 허용합니다.
  - ATTEND가 아니면 “탈퇴할 수 없는 상태” 오류

**탈퇴 처리 규칙**

- 상태를 `LEFT`로 변경합니다.
- leftAt(탈퇴 시각)을 현재 시각으로 기록합니다.
- 탈퇴 후 현재 ATTEND 인원 수를 다시 계산합니다.

**상태 자동 복귀 (FULL → RECRUITING)**

- 모임 상태가 FULL인데, 탈퇴로 인해 남은 자리가 생기면
  - 모임 상태를 `RECRUITING`으로 자동 복귀합니다.

------

### 7. 모임 수정 (부분 수정 지원)

- 로그인된 사용자만 수정할 수 있습니다.
- **모임 운영자(HOST)만 수정할 수 있습니다.**
  - 운영자가 아닌 사용자는 수정 불가

**수정 불가능한 경우**

- 모임이 삭제된 경우(deletedAt이 존재) 수정 불가
- 모임 상태가 CANCELLED 또는 FINISHED인 경우 수정 불가

**수정 가능한 항목**

요청에서 값이 **null이 아니면 해당 값만 변경**됩니다. (부분 수정)

- title (50자 이하)
- description (300자 이하)
- location / locationDetail
  - 둘 중 하나만 넘어와도 나머지는 기존 값을 유지한 채로 업데이트됩니다.
- startTime / endTime
  - 하나만 수정도 가능하며, 최종적으로 `startTime < endTime` 조건을 만족해야 합니다.
  - endTime은 null 허용 정책이 아니라, 들어오면 검증합니다.
- maxParticipants
  - 변경하려는 maxParticipants가 현재 참석자 수(ATTEND)보다 작으면 변경 불가
- status
  - 상태 변경은 허용된 상태 전이 규칙을 만족해야 합니다.
- tags
  - null이면 변경 없음
  - 빈 리스트([])면 “태그 전부 제거”로 처리됩니다.
- imageKeys
  - null이면 변경 없음
  - 빈 리스트([])면 “이미지 전부 제거”로 처리됩니다.
  - 리스트는 “최종 이미지 순서”를 의미하며 0번이 대표 이미지가 됩니다.

**태그 변경 규칙**

- 최대 10개까지 허용됩니다.
- 중복 태그는 허용되지 않습니다(중복이면 오류).
- 서버는 태그를 “찾거나 없으면 생성”하여 모임에 연결합니다.
- 수정 요청이 들어오면 기존 태그는 전부 제거하고, 요청값으로 교체됩니다.

**이미지 변경 규칙**

- 최대 3장까지 허용됩니다.
- 중복 imageKey는 허용되지 않습니다(중복이면 오류).
- 요청한 imageKeys는 “최종 상태(최종 순서)”로 해석됩니다.
  - 요청에 없는 기존 이미지는 삭제됩니다.
  - 요청에 있고 기존에 없으면, 해당 imageKey를 Redis에서 조회하여(consume) 새 이미지를 생성합니다.
  - 새 이미지 등록 시, imageKey의 업로더가 수정 요청자와 같아야 합니다(소유자 검증).
- DB 제약(같은 모임 내 sortOrder 중복 불가)을 피하기 위해 서버에서 안전한 재정렬 로직을 사용합니다.

**기본 이미지 제공 정책 (중요)**

- 모임에 이미지가 0개인 경우,
  - 응답에서는 기본 이미지 1장을 내려줍니다. (440x240 + 100x100 변형 포함)

---

## 3️⃣3단계: 모임 V2.0 API 명세서

## 📘 Group API (V2) 명세서

## 1. 모임 이미지 사전 업로드 (Pre-upload)

### **POST /api/v2/groups/images/upload**

모임 생성 또는 수정 전에 **이미지를 사전 업로드**하는 API입니다.
 이미지는 즉시 S3에 업로드되며, 서버는 **imageKey + 리사이즈된 URL 세트(440x240, 100x100)** 를 반환합니다.
 이 API에서 반환된 `imageKey`는 이후 **모임 생성 / 수정 API에서만 1회 사용 가능**합니다.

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

- 이미지 개수는 **최대 3장**
- 업로드된 이미지는 **WEBP 포맷**으로 리사이즈됩니다. 
  - CARD: 440x240, THUMBNAIL: 100x100

**Example Request**

```json
POST /api/v2/groups/images/upload
Content-Type: multipart/form-data

images: [file1, file2]
```

### 📤 Response (201 Created)

```json
{
  "status": 201,
  "success": true,
  "data": {
    "images": [
      {
        "imageKey": "488dd929-4740-42a1-8657-3a3e2dd47078",
        "sortOrder": 0,
        "imageUrl440x240": "https://we-go-bucket.s3.ap-northeast-2.amazonaws.com/20251219135241_0_488dd929-4740-42a1-8657-3a3e2dd47078_440x240.webp",
        "imageUrl100x100": "https://we-go-bucket.s3.ap-northeast-2.amazonaws.com/20251219135241_0_488dd929-4740-42a1-8657-3a3e2dd47078_100x100.webp"
      },
      {
        "imageKey": "9fb49c06-3f77-4197-b41d-1397325a1356",
        "sortOrder": 1,
        "imageUrl440x240": "https://we-go-bucket.s3.ap-northeast-2.amazonaws.com/20251219135241_1_9fb49c06-3f77-4197-b41d-1397325a1356_440x240.webp",
        "imageUrl100x100": "https://we-go-bucket.s3.ap-northeast-2.amazonaws.com/20251219135241_1_9fb49c06-3f77-4197-b41d-1397325a1356_100x100.webp"
      }
    ]
  }
}
```

**PreUploadGroupImageV2Item**

| 필드            | 타입    | 설명                              |
| --------------- | ------- | --------------------------------- |
| imageKey        | String  | 이후 create/update 시 사용하는 키 |
| sortOrder       | Integer | 업로드 순서                       |
| imageUrl440x240 | String  | 카드용 이미지                     |
| imageUrl100x100 | String  | 썸네일 이미지                     |

**📝 특징 및 주의사항**

- 업로드된 이미지는 **Redis에 2시간 TTL**로 저장됨
- `imageKey`는 **1회성(consumed)** 이며, 사용 후 재사용 불가
- imageKey의 uploader와 요청 유저가 다르면 오류 발생

## 2. 모임 생성

### **POST /api/v2/groups/create**

사전 업로드된 이미지(imageKey)를 사용하여 **새로운 모임을 생성**합니다.
 모임 생성 시 요청자는 자동으로 **HOST + ATTEND 상태**로 참여합니다.

### 📥 Request

**Headers**

| 이름          | 값               |
| ------------- | ---------------- |
| Authorization | Bearer {JWT}     |
| Content-Type  | application/json |

**Body – CreateGroupV2Request**

```json
{
  "title": "러닝 크루 모집",
  "location": "서울 강남구",
  "locationDetail": "역삼역 2번 출구",
  "startTime": "2025-03-30T10:00:00",
  "endTime": "2025-03-30T12:00:00",
  "tags": ["러닝", "주말"],
  "description": "같이 달려요!",
  "maxParticipants": 8,
  "images": [
    {
      "imageKey": "550e8400-e29b-41d4-a716-446655440000",
      "sortOrder": 0
    }
  ]
}
```

**필드 설명**

| 필드            | 필수 | 설명                       |
| --------------- | ---- | -------------------------- |
| title           | O    | 모임 제목 (1~50자)         |
| location        | O    | 모임 위치                  |
| startTime       | O    | 시작 시간 (현재 이후)      |
| endTime         | X    | 종료 시간 (startTime 이후) |
| tags            | X    | 태그 목록                  |
| description     | O    | 모임 설명                  |
| maxParticipants | O    | 최대 인원 (2~12)           |
| images          | X    | 사전 업로드된 이미지 정보  |

### **📤 Response (201 Created)**

```json
{
  "status": 201,
  "success": true,
  "data": {
    "id": 2,
    "title": "강남에서 하는 자바 스터디 - PNG/JPG 테스트",
    "status": "RECRUITING",
    "address": {
      "location": "서울 강남구",
      "locationDetail": "강남역 2번 출구 근처 카페"
    },
    "startTime": "2026-12-10T19:00:00",
    "endTime": "2026-12-10T21:00:00",
    "tags": [
      "백엔드",
      "스터디",
      "자바"
    ],
    "description": "PNG/JPG 업로드 후 imageKey를 이용해서 모임을 생성하는 테스트입니다.",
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
      "joinedAt": "2025-12-19T13:52:43.3746777",
      "leftAt": null
    },
    "createdAt": "2025-12-19T13:52:43.3819025",
    "updatedAt": "2025-12-19T13:52:43.3819025",
    "images": [
      {
        "groupImageId": 3,
        "imageKey": "488dd929-4740-42a1-8657-3a3e2dd47078",
        "sortOrder": 0,
        "variants": [
          {
            "variantId": 5,
            "type": "CARD_440_240",
            "width": 440,
            "height": 240,
            "format": "WEBP",
            "imageUrl": "https://we-go-bucket.s3.ap-northeast-2.amazonaws.com/20251219135241_0_488dd929-4740-42a1-8657-3a3e2dd47078_440x240.webp"
          },
          {
            "variantId": 6,
            "type": "THUMBNAIL_100_100",
            "width": 100,
            "height": 100,
            "format": "WEBP",
            "imageUrl": "https://we-go-bucket.s3.ap-northeast-2.amazonaws.com/20251219135241_0_488dd929-4740-42a1-8657-3a3e2dd47078_100x100.webp"
          }
        ]
      },
      {
        "groupImageId": 4,
        "imageKey": "9fb49c06-3f77-4197-b41d-1397325a1356",
        "sortOrder": 1,
        "variants": [
          {
            "variantId": 7,
            "type": "CARD_440_240",
            "width": 440,
            "height": 240,
            "format": "WEBP",
            "imageUrl": "https://we-go-bucket.s3.ap-northeast-2.amazonaws.com/20251219135241_1_9fb49c06-3f77-4197-b41d-1397325a1356_440x240.webp"
          },
          {
            "variantId": 8,
            "type": "THUMBNAIL_100_100",
            "width": 100,
            "height": 100,
            "format": "WEBP",
            "imageUrl": "https://we-go-bucket.s3.ap-northeast-2.amazonaws.com/20251219135241_1_9fb49c06-3f77-4197-b41d-1397325a1356_100x100.webp"
          }
        ]
      }
    ]
  }
}
```

### **📝 특징**

- **30초 쿨다운**: 연속 생성 시 409 오류
- 이미지 imageKey는 생성 시 **consume**
- 실패 시 쿨다운은 롤백됨

## 3. 모임 상세 조회

### **GET /api/v2/groups/{groupId}**

모임 상세 정보를 조회합니다.
 비로그인 사용자도 조회 가능하나, **myMembership은 null**로 반환됩니다.

### 📥 Request

**Path Parameter**

| 이름    | 설명    |
| ------- | ------- |
| groupId | 모임 ID |

### **📤 Response (Authorization 포함, 200 OK)**

```json
{
  "status": 200,
  "success": true,
  "data": {
    "id": 1,
    "title": "강남에서 하는 자바 스터디 - endTime null 테스트",
    "status": "RECRUITING",
    "address": {
      "location": "서울 강남구",
      "locationDetail": "강남역 2번 출구 근처 카페"
    },
    "startTime": "2026-12-10T19:00:00",
    "endTime": null,
    "images": [
      {
        "groupImageId": 1,
        "imageKey": "91341407-177d-4411-946c-80bea755701c",
        "sortOrder": 0,
        "variants": [
          {
            "variantId": 1,
            "type": "CARD_440_240",
            "width": 440,
            "height": 240,
            "format": "WEBP",
            "imageUrl": "https://we-go-bucket.s3.ap-northeast-2.amazonaws.com/20251219135711_0_91341407-177d-4411-946c-80bea755701c_440x240.webp"
          },
          {
            "variantId": 2,
            "type": "THUMBNAIL_100_100",
            "width": 100,
            "height": 100,
            "format": "WEBP",
            "imageUrl": "https://we-go-bucket.s3.ap-northeast-2.amazonaws.com/20251219135711_0_91341407-177d-4411-946c-80bea755701c_100x100.webp"
          }
        ]
      },
      {
        "groupImageId": 2,
        "imageKey": "49895216-0428-4cc7-820c-8b089e37270b",
        "sortOrder": 1,
        "variants": [
          {
            "variantId": 3,
            "type": "CARD_440_240",
            "width": 440,
            "height": 240,
            "format": "WEBP",
            "imageUrl": "https://we-go-bucket.s3.ap-northeast-2.amazonaws.com/20251219135712_1_49895216-0428-4cc7-820c-8b089e37270b_440x240.webp"
          },
          {
            "variantId": 4,
            "type": "THUMBNAIL_100_100",
            "width": 100,
            "height": 100,
            "format": "WEBP",
            "imageUrl": "https://we-go-bucket.s3.ap-northeast-2.amazonaws.com/20251219135712_1_49895216-0428-4cc7-820c-8b089e37270b_100x100.webp"
          }
        ]
      }
    ],
    "tags": [
      "자바",
      "백엔드",
      "스터디"
    ],
    "description": "endTime = null 허용 테스트입니다.",
    "participantCount": 1,
    "maxParticipants": 12,
    "createdBy": {
      "userId": 102,
      "nickName": "Beemo",
      "profileImage": null,
      "profileMessage": null
    },
    "createdAt": "2025-12-19T13:57:15.591664",
    "updatedAt": "2025-12-19T13:57:15.591664",
    "myMembership": {
      "isJoined": true,
      "groupUserId": 1,
      "role": "HOST",
      "status": "ATTEND",
      "joinedAt": "2025-12-19T13:57:15.5738",
      "leftAt": null
    },
    "joinedMembers": [
      {
        "userId": 102,
        "groupUserId": 1,
        "role": "HOST",
        "status": "ATTEND",
        "nickName": "Beemo",
        "profileImage": null,
        "joinedAt": "2025-12-19T13:57:15.5738",
        "leftAt": null
      }
    ]
  }
}
```

### **📤 Response (Authorization 제외, 200 OK)**

```json
{
  "status": 200,
  "success": true,
  "data": {
    "id": 1,
    "title": "강남에서 하는 자바 스터디 - endTime null 테스트",
    "status": "RECRUITING",
    "address": {
      "location": "서울 강남구",
      "locationDetail": "강남역 2번 출구 근처 카페"
    },
    "startTime": "2026-12-10T19:00:00",
    "endTime": null,
    "images": [
      {
        "groupImageId": 1,
        "imageKey": "91341407-177d-4411-946c-80bea755701c",
        "sortOrder": 0,
        "variants": [
          {
            "variantId": 1,
            "type": "CARD_440_240",
            "width": 440,
            "height": 240,
            "format": "WEBP",
            "imageUrl": "https://we-go-bucket.s3.ap-northeast-2.amazonaws.com/20251219135711_0_91341407-177d-4411-946c-80bea755701c_440x240.webp"
          },
          {
            "variantId": 2,
            "type": "THUMBNAIL_100_100",
            "width": 100,
            "height": 100,
            "format": "WEBP",
            "imageUrl": "https://we-go-bucket.s3.ap-northeast-2.amazonaws.com/20251219135711_0_91341407-177d-4411-946c-80bea755701c_100x100.webp"
          }
        ]
      },
      {
        "groupImageId": 2,
        "imageKey": "49895216-0428-4cc7-820c-8b089e37270b",
        "sortOrder": 1,
        "variants": [
          {
            "variantId": 3,
            "type": "CARD_440_240",
            "width": 440,
            "height": 240,
            "format": "WEBP",
            "imageUrl": "https://we-go-bucket.s3.ap-northeast-2.amazonaws.com/20251219135712_1_49895216-0428-4cc7-820c-8b089e37270b_440x240.webp"
          },
          {
            "variantId": 4,
            "type": "THUMBNAIL_100_100",
            "width": 100,
            "height": 100,
            "format": "WEBP",
            "imageUrl": "https://we-go-bucket.s3.ap-northeast-2.amazonaws.com/20251219135712_1_49895216-0428-4cc7-820c-8b089e37270b_100x100.webp"
          }
        ]
      }
    ],
    "tags": [
      "자바",
      "백엔드",
      "스터디"
    ],
    "description": "endTime = null 허용 테스트입니다.",
    "participantCount": 1,
    "maxParticipants": 12,
    "createdBy": {
      "userId": 102,
      "nickName": "Beemo",
      "profileImage": null,
      "profileMessage": null
    },
    "createdAt": "2025-12-19T13:57:15.591664",
    "updatedAt": "2025-12-19T13:57:15.591664",
    "myMembership": null,
    "joinedMembers": [
      {
        "userId": 102,
        "groupUserId": 1,
        "role": "HOST",
        "status": "ATTEND",
        "nickName": "Beemo",
        "profileImage": null,
        "joinedAt": "2025-12-19T13:57:15.5738",
        "leftAt": null
      }
    ]
  }
}
```

### **📝 노출 정책**

- HOST: 모든 참가자 상태 조회 가능
- 일반 사용자: ATTEND 상태만 노출
- 비로그인: myMembership = null

## **4. 모임 목록 조회 (무한 스크롤)**

### **GET /api/v2/groups**

### **📥 Query Parameters**

| 이름            | 설명                           |
| --------------- | ------------------------------ |
| keyword         | 검색어                         |
| cursor          | 마지막 groupId                 |
| size            | 페이지 크기 (기본 20, 최대 50) |
| filter          | ACTIVE / ARCHIVED / ALL        |
| includeStatuses | 포함할 상태                    |
| excludeStatuses | 제외할 상태                    |

### **📤 Response (200 OK)**

```json
{
  "status": 200,
  "success": true,
  "data": {
    "items": [
      {
        "id": 3,
        "title": "참여 취소 테스트용 자바 스터디",
        "status": "RECRUITING",
        "location": "서울 서초구",
        "locationDetail": "교대역 1번 출구 근처 카페",
        "startTime": "2026-12-11T19:00:00",
        "endTime": "2026-12-11T21:00:00",
        "images": [
          "https://we-go-bucket.s3.ap-northeast-2.amazonaws.com/20251219140507_0_5135c3ca-a432-44d6-844f-e14c81da7c8d_440x240.webp",
          "https://we-go-bucket.s3.ap-northeast-2.amazonaws.com/20251219140508_1_589ece60-8d7d-4491-9e82-dc731bbb030b_440x240.webp"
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
        "createdAt": "2025-12-19T14:05:37.893016",
        "updatedAt": "2025-12-19T14:05:37.893016"
      },
      {
        "id": 2,
        "title": "참여 취소 테스트용 자바 스터디",
        "status": "RECRUITING",
        "location": "서울 서초구",
        "locationDetail": "교대역 1번 출구 근처 카페",
        "startTime": "2026-12-11T19:00:00",
        "endTime": "2026-12-11T21:00:00",
        "images": [
          "https://we-go-bucket.s3.ap-northeast-2.amazonaws.com/20251219140501_0_221f759d-917b-45e3-be8e-db7964b785b1_440x240.webp",
          "https://we-go-bucket.s3.ap-northeast-2.amazonaws.com/20251219140502_1_ab335494-d07b-4ad5-8330-91620ce8127f_440x240.webp"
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
        "createdAt": "2025-12-19T14:05:05.546819",
        "updatedAt": "2025-12-19T14:05:05.546819"
      },
      {
        "id": 1,
        "title": "참여 취소 테스트용 자바 스터디",
        "status": "RECRUITING",
        "location": "서울 서초구",
        "locationDetail": "교대역 1번 출구 근처 카페",
        "startTime": "2026-12-11T19:00:00",
        "endTime": "2026-12-11T21:00:00",
        "images": [
          "https://we-go-bucket.s3.ap-northeast-2.amazonaws.com/20251219140323_0_78500b84-a34c-44b2-8f24-ea81ed7431cb_440x240.webp",
          "https://we-go-bucket.s3.ap-northeast-2.amazonaws.com/20251219140324_1_3254fd28-5ec5-4626-814e-728386e605f2_440x240.webp"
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
        "createdAt": "2025-12-19T14:03:26.256839",
        "updatedAt": "2025-12-19T14:03:26.256839"
      }
    ],
    "nextCursor": null
  }
}
```

### **📝 특징**

- `nextCursor`가 null이면 마지막 페이지
- joinable은 서버 계산값

------

## 5. 모임 참가 / 탈퇴

### **POST /api/v2/groups/{groupId}/attend**

### **POST /api/v2/groups/{groupId}/left**

모임 참가 및 탈퇴를 처리합니다.

- No Required Request Body

### 📤 Response (모임 참가, 200 OK)

```json
{
  "status": 200,
  "success": true,
  "data": {
    "groupId": 1,
    "groupStatus": "RECRUITING",
    "participantCount": 3,
    "maxParticipants": 5,
    "myMembership": {
      "isJoined": true,
      "groupUserId": 3,
      "role": "MEMBER",
      "status": "ATTEND",
      "joinedAt": "2025-12-19T14:11:30.8618247",
      "leftAt": null
    },
    "serverTime": "2025-12-19T14:11:30.8668979"
  }
}
```

### **📤 Response (모임 취소, 200 OK)**

```json
{
  "status": 200,
  "success": true,
  "data": {
    "groupId": 1,
    "groupStatus": "RECRUITING",
    "participantCount": 2,
    "maxParticipants": 5,
    "myMembership": {
      "isJoined": false,
      "groupUserId": 2,
      "role": "MEMBER",
      "status": "LEFT",
      "joinedAt": "2025-12-19T14:11:29.772493",
      "leftAt": "2025-12-19T14:11:33.8194285"
    },
    "serverTime": "2025-12-19T14:11:33.8322862"
  }
}
```

### 📝 정책

- HOST는 참가/탈퇴 불가
- FULL → RECRUITING 자동 전환 지원
- 중복 참가 시 409 오류

## 6. 모임 수정

### PATCH `/api/v2/groups/{groupId}`

HOST(모임 생성자)만 모임 정보를 수정할 수 있습니다.
 PATCH 특성상 **요청에 포함된 값만 반영**되며, **값이 `null`이면 해당 필드는 수정하지 않습니다.**

------

### Authorization

- `Authorization: Bearer {accessToken}`

------

### Path Variable

| 이름    | 타입 | 필수 | 설명           |
| ------- | ---- | ---- | -------------- |
| groupId | Long | O    | 수정할 모임 ID |

------

## 📥Request

### Content-Type

- `application/json`

> **중요 규칙:** 각 필드는 `null`이면 “변경 없음”입니다.

```json
{
  "title": "제목 수정",
  "description": "설명 수정",
  "location": "서울 강남구",
  "locationDetail": "강남역 2번 출구 근처",
  "startTime": "2026-12-10T19:00:00",
  "endTime": "2026-12-10T21:00:00",
  "maxParticipants": 12,
  "status": "RECRUITING",
  "tags": ["자바", "스터디"],
  "imageKeys": ["imageKeyA", "imageKeyB"]
}
```

**필드 설명 / 제약 / null 처리**

| 필드            | 타입          | 제약                                     | null 전달 시                                                 |
| --------------- | ------------- | ---------------------------------------- | ------------------------------------------------------------ |
| title           | String        | 최대 50자                                | 변경 없음                                                    |
| description     | String        | 최대 300자                               | 변경 없음                                                    |
| location        | String        | (별도 @Size 없음)                        | 변경 없음 <br />*(단, locationDetail만 변경하고 싶을 때 location은 null 가능)* |
| locationDetail  | String        | (별도 @Size 없음)                        | 변경 없음 <br />(단, location만 변경하고 싶을 때 detail은 null 가능)* |
| startTime       | LocalDateTime | ISO-8601 <br />(`yyyy-MM-dd'T'HH:mm:ss`) | 변경 없음                                                    |
| endTime         | LocalDateTime | ISO-8601                                 | 변경 없음 <br />*(즉, endTime을 “삭제”하려고 null로 보내도 삭제되지 않음)* |
| maxParticipants | Integer       | (검증 로직 있음)                         | 변경 없음                                                    |
| status          | GroupV2Status | enum                                     | 변경 없음                                                    |
| tags            | List<String>  | 최대 10개 (`@Size(max=10)`)              | 변경 없음                                                    |
| imageKeys       | List<String>  | 최대 3개 (`@Size(max=3)`)                | 변경 없음                                                    |

------

### **서버 동작 규칙**

**1) 권한 및 수정 가능 상태 체크**

- 요청 userId가 null이면 예외: `USER_ID_NULL`
- groupId가 없으면 예외: `GROUP_NOT_FOUND_BY_ID`
- **HOST가 아니면 예외:** `GROUP_ONLY_HOST_CAN_UPDATE`
- `group.assertUpdatable()`에 의해 **수정 불가능 상태**면 예외
   (예: 삭제됨, CANCELLED/FINISHED 등 — 정확한 조건은 엔티티 정책)

**2) 스칼라 필드 업데이트 방식(Null이면 “변경 없음”)**

**제목/설명**

- `title != null`이면 변경
- `description != null`이면 변경

**주소(location / locationDetail)**

- `location` 또는 `locationDetail` 중 **하나라도 null이 아니면** 주소 변경 로직이 동작합니다.
- null인 값은 **기존 값을 유지**합니다.

예)

- `{ "locationDetail": "새 상세" }` → location은 기존 유지, detail만 변경
- `{ "location": "새 위치" }` → detail은 기존 유지, location만 변경

**시간(startTime/endTime)**

- 둘 다 오면 `changeTime(start, end)`로 한 번에 변경
- 하나만 오면 해당 값만 변경
- `null`이면 변경 없음

**정원(maxParticipants)**

- `maxParticipants != null`일 때만 반영
- 단, **현재 ATTEND 인원수보다 작게 수정하려고 하면 예외 발생**
  - 예외 코드: `MAX_PARTICIPANTS_BELOW_ATTEND_COUNT`
  - (실무적으로는 409 Conflict 성격)

------

### **태그 수정 규칙(tags)**

tags는 `null`이면 변경 없음입니다.
 `tags != null`이면 다음 검증 후 “완전 교체”됩니다.

1. 공백/빈 값 제거 + trim 처리
2. 10개 초과면 예외: `TAG_EXCEED_MAX`
3. 중복이면 예외: `TAG_DUPLICATED`
4. `tagService.findOrCreateAll()`로 태그 확보 후
    기존 태그 전부 제거 → 새 태그 전부 추가(교체)

### 이미지 수정 규칙(imageKeys)

imageKey는 `null`이면 변경 없음입니다.
 `imageKeys != null`이면 **“요청이 곧 최종 상태”**로 처리합니다.

**유효성 검증**

- 공백/빈 값 제거 + trim
- 최대 3장 초과 시 예외: `IMAGE_UPLOAD_EXCEED`
- 요청 내부 중복이면 예외: `DUPLICATED_IMAGE_KEY_IN_REQUEST`

**의미(핵심)**

- `imageKeys = null` → 변경 없음
- `imageKeys = []` → **전체 삭제**
  - 기존 이미지 모두 삭제 후 flush
  - 응답에서 images가 0개면 서버가 **DEFAULT 이미지 1개**를 내려줌(variants 2개)

**“최종 순서” 처리**

`imageKeys` 배열 순서대로 서버가 sortOrder를 재배치합니다.

- `imageKeys[0]` → `sortOrder = 0` (대표)
- `imageKeys[1]` → `sortOrder = 1`
- `imageKeys[2]` → `sortOrder = 2`

**기존 이미지/새 이미지 섞어서 가능**

- 요청에 있는 키가 **이미 그룹에 존재하면 유지 + 순서만 재조정**
- 요청에 있는데 그룹에 없는 경우!
  - Redis에서 선업로드 데이터를 **consume(key)** 해서 가져온 뒤 새로 생성
  - 없으면 예외: `PRE_UPLOADED_IMAGE_NOT_FOUND`
  - 업로더가 다르면 예외: `PRE_UPLOADED_IMAGE_OWNER_MISMATCH`

**요청에 없는 기존 이미지는 삭제**

- 최종 상태에 없는 기존 imageKey는 전부 삭제됩니다.

**DB 유니크 충돌 방지(내부 구현)**

1. 기존 남아있는 이미지 sortOrder를 임시 음수로 바꿔 flush 후
2. 새 이미지 temp sortOrder로 insert 후
3. 최종적으로 0..N으로 재배치로 정렬이 안정적으로 보장됩니다.

------

## 📤Response (200 OK)

컨트롤러는 다음 형태로 응답합니다.

```json
{
  "status": 200,
  "success": true,
  "data": {
    "id": 1,
    "title": "제목 수정",
    "status": "RECRUITING",
    "address": {
      "location": "서울 강남구",
      "locationDetail": "강남역 2번 출구 근처"
    },
    "startTime": "2026-12-10T19:00:00",
    "endTime": "2026-12-10T21:00:00",
    "images": [
      {
        "id": 10,
        "imageKey": "imageKeyA",
        "sortOrder": 0,
        "variants": [
          {
            "id": 101,
            "variantType": "CARD_440_240",
            "width": 440,
            "height": 240,
            "format": "WEBP",
            "imageUrl": "https://..."
          },
          {
            "id": 102,
            "variantType": "THUMBNAIL_100_100",
            "width": 100,
            "height": 100,
            "format": "WEBP",
            "imageUrl": "https://..."
          }
        ]
      }
    ],
    "tags": ["자바", "스터디"],
    "description": "설명 수정",
    "maxParticipants": 12,
    "updatedAt": "2025-12-19T14:00:00"
  }
}
```

### **응답 특징(중요)**

- 서버는 응답 이미지를 `sortOrder` 오름차순으로 정렬해 내려줍니다.
- **DB에 이미지가 0개면** `DEFAULT` 이미지 1개를 내려줍니다.

**DEFAULT 이미지 응답 예시(이미지 전체 삭제 후)**

```json
{
  "images": [
    {
      "id": null,
      "imageKey": "DEFAULT",
      "sortOrder": 0,
      "variants": [
        { "variantType": "CARD_440_240", "imageUrl": "https://we-go-bucket.../group_logo_440x240.webp" },
        { "variantType": "THUMBNAIL_100_100", "imageUrl": "https://we-go-bucket.../group_logo_100x100.webp" }
      ]
    }
  ]
}
```

------

### Error Cases

| 상황                      | 예외 코드                           |
| ------------------------- | ----------------------------------- |
| userId가 null             | USER_ID_NULL                        |
| groupId 없음              | GROUP_NOT_FOUND_BY_ID               |
| HOST 아님                 | GROUP_ONLY_HOST_CAN_UPDATE          |
| 수정 불가 상태            | (assertUpdatable 내부 코드)         |
| tags 10개 초과            | TAG_EXCEED_MAX                      |
| tags 중복                 | TAG_DUPLICATED                      |
| imageKeys 3개 초과        | IMAGE_UPLOAD_EXCEED                 |
| imageKeys 중복            | DUPLICATED_IMAGE_KEY_IN_REQUEST     |
| 선업로드 키 없음          | PRE_UPLOADED_IMAGE_NOT_FOUND        |
| 선업로드 업로더 불일치    | PRE_UPLOADED_IMAGE_OWNER_MISMATCH   |
| 정원을 참석자 수보다 작게 | MAX_PARTICIPANTS_BELOW_ATTEND_COUNT |

## 🔥모임 이미지 수정 방식 변경 배경 (imageKeys 도입 이유)

기존 모임 이미지 수정은 **“이미지 전체 삭제 후 전체 교체”** 방식으로 구현되어 있었습니다.
 이 방식은 구현 자체는 단순했지만, 실제 서비스 운영과 사용자 경험 관점에서 여러 한계를 드러냈습니다.
 이에 따라, 모임 이미지 수정 방식을 **`imageKeys` 기반의 ‘최종 상태 선언 방식’**으로 개선하였습니다.

------

### **기존 V1 방식의 문제점**

기존 방식에서는 모임 이미지를 수정할 때마다 기존 이미지를 전부 삭제한 뒤, 새로운 이미지를 다시 등록해야 했습니다.
 이로 인해 다음과 같은 문제가 발생할 수 있었습니다.

첫째, **부분 수정이 불가능**했습니다.(핵심 이유입니다!)

사용자가 “대표 이미지만 바꾸고 싶다”거나 “이미지 하나만 추가하고 싶다”는 경우에도, 모든 이미지를 다시 업로드해야 했습니다. 
이는 사용자 경험을 저해하고, 프론트엔드 구현도 불필요하게 복잡하게 만들었습니다. 좀 더 기술적으로 설명하자면, imageKeys(또는 그에 준하는 식별자 리스트)가 없으면 “부분 수정”은 구조적으로 불가능합니다. 가능해 보이는 경우도 사실은 겉기만 부분 수정일 뿐, 내부적으로는 전체 교체를 하고 있는 겁니다. 

**imageKeys 없이는 부분 수정이 불가능한 이유**

모임 이미지 수정에서 “부분 수정”이 가능하려면, 서버가 **어떤 이미지를 유지하고, 어떤 이미지를 삭제하며, 어떤 이미지를 새로 추가하고, 어떤 이미지를 대표로 둘지**를 명확하게 구분할 수 있어야 한다. 이 구분이 가능하려면, 각 이미지를 안정적으로 식별할 수 있는 **도메인 식별자**가 반드시 필요하다. `imageKeys`는 이 역할을 수행하는 식별자다.

**부분 수정이 성립하기 위한 전제 조건**

이미지의 부분 수정이 가능하려면 서버는 다음을 판단할 수 있어야 한다.

- 기존 이미지 중 **유지할 대상**
- 기존 이미지 중 **삭제할 대상**
- 새로 **추가할 이미지**
- 최종 이미지의 **순서 및 대표 이미지(0번)**

이 판단은 요청 데이터만 보고 이루어져야 하며, 서버가 추측하거나 기존 상태를 임의로 해석해서는 안 된다. 
즉, 요청에는 **각 이미지를 식별할 수 있는 정보**가 포함되어야 한다.

**URL 기반 수정이 식별자가 될 수 없는 이유**

과거 방식처럼 이미지 URL만을 기반으로 수정 요청을 받을 경우, URL은 다음과 같은 한계를 가진다.

- URL은 **이미지의 식별자**가 아니라 **결과물의 접근 경로**다.
- 서버 정책(포맷 변경, 리사이즈, CDN 변경 등)에 따라 언제든지 변경될 수 있다.
- 하나의 이미지에는 여러 variant(예: 440x240, 100x100)가 존재한다.

이 때문에 서버는 특정 URL이

- 기존 이미지 중 어떤 것인지,
- 유지하려는 것인지, 새로 추가된 것인지

를 **판단할 수 없다**.

결과적으로 URL 기반 요청은 “이 이미지가 무엇인지”를 표현하지 못한다.

**imageKeys가 없을 때 서버가 선택할 수 있는 유일한 전략**

이미지를 식별할 수 없는 상황에서 서버가 취할 수 있는 유일한 안전한 전략은 다음뿐이다.

1. 기존 이미지를 모두 삭제하고
2. 요청으로 전달된 이미지를 전부 새로 생성한다

이는 구조적으로 **전체 삭제 후 전체 교체** 방식이며, 부분 수정이 아니다.

즉, `imageKeys`가 없는 상태에서는  서버가 “이 이미지는 유지하고, 저 이미지는 삭제한다”라는 결정을 **내릴 수 있는 정보 자체가 존재하지 않는다.**

**PATCH 메서드와 부분 수정의 오해**

PATCH는 “부분 수정”을 **의미적으로 표현하는 HTTP 메서드**일 뿐,  데이터 모델이 부분 수정을 표현할 수 없으면 실제 부분 수정은 불가능하다.

- PATCH + 식별자 없음 → 의미만 부분 수정
- PATCH + imageKeys → 실제 부분 수정

따라서 이 문제는 HTTP 메서드의 선택이 아니라, **요청 모델링의 문제**다.

### **imageKeys 방식의 본질**

`imageKeys` 방식은 “어떻게 수정할지”를 전달하는 것이 아니라, **“수정이 끝난 뒤의 최종 상태가 무엇인지”를 선언**하는 방식이다.

이로 인해 서버는 요청을 기준으로 다음을 정확히 수행할 수 있다.

- 유지 / 삭제 / 추가 대상의 명확한 구분
- 이미지 순서 재배치(대표 이미지 포함)
- 기존 이미지와 신규 이미지의 안전한 병합

정리하자면 `imageKeys`가 없으면 서버는 이미지를 식별할 수 없고, 이미지를 식별할 수 없으면 부분 수정은 구조적으로 불가능하다. 따라서 `imageKeys`는 단순한 구현 편의용 필드가 아니라, **부분 수정이라는 기능을 가능하게 만드는 필수적인 설계 요소**다.

- 둘째, **실패 시 이미지 유실 위험**이 존재했습니다.
  이미지 삭제 이후 신규 이미지 등록 과정 중 네트워크 오류나 검증 실패가 발생하면, 기존 이미지가 모두 사라진 상태로 모임이 남을 수 있었습니다. 즉, 수정 요청 하나로 모임 이미지가 통째로 유실될 가능성이 있었습니다.

- 셋째, **동시 수정 상황에 취약**했습니다.
   동일한 모임을 여러 환경(PC/모바일)에서 동시에 수정할 경우, 마지막 요청이 이전 수정 결과를 전부 덮어써 버리는 문제가 발생할 수 있었습니다.

**imageKeys 방식의 핵심 개념**

새로운 방식에서는 이미지 수정 시 `imageKeys` 필드를 통해 **“모임 이미지의 최종 상태”를 명시적으로 선언**합니다.

서버는 요청으로 전달된 `imageKeys` 배열을 기준으로,

- 유지할 이미지
- 삭제할 이미지
- 새로 추가할 이미지
- 이미지 순서(대표 이미지 포함)

를 한 번에 계산하여 반영합니다.

즉, 클라이언트는 “어떻게 수정할지”가 아니라
 **“수정이 끝난 뒤 최종 결과가 무엇인지”만 전달**하면 됩니다.

**imageKeys 방식의 장점**

이 방식은 다음과 같은 실질적인 이점을 제공합니다.

첫째, **부분 수정이 가능**해집니다.
 기존 이미지 중 일부를 유지한 채, 삭제·재정렬·추가를 자유롭게 조합할 수 있습니다. 사용자는 필요한 이미지만 선 업로드하고, 나머지는 기존 키를 그대로 재사용할 수 있습니다.

둘째, **데이터 무결성이 향상**됩니다.
 서버는 요청받은 `imageKeys`를 기준으로 안전한 순서(임시 sortOrder → flush → 최종 재정렬)로 이미지를 처리하기 때문에, 중간 실패나 유니크 충돌로 인한 데이터 깨짐을 방지할 수 있습니다.

셋째, **실패 시에도 기존 상태가 보존**됩니다.
 `imageKeys`가 최종 상태 선언이기 때문에, 검증 실패 시 전체 변경이 롤백되어 기존 이미지가 그대로 유지됩니다.

넷째, **트래픽 및 비용 절감** 효과가 있습니다.
 기존 이미지를 다시 업로드할 필요가 없으므로, 불필요한 이미지 업로드 트래픽과 스토리지 비용을 줄일 수 있습니다.

다섯째, **보안과 정책 검증이 강화**됩니다.
 선 업로드된 이미지 키는 Redis에서 1회성으로 소비되며, 업로더 검증을 통해 타인의 이미지 키를 무단으로 사용하는 것을 방지할 수 있습니다.

**null / 빈 배열 처리 정책의 명확화**

`imageKeys`는 값에 따라 명확한 의미를 가집니다.

- `imageKeys = null`
   → 이미지 수정 없음 (기존 이미지 유지)
- `imageKeys = []`
   → 이미지 전체 삭제
   → 서버는 기본 이미지(DEFAULT)를 자동으로 반환

이 규칙을 통해 “이미지를 수정하지 않으려는 의도”와 “이미지를 모두 제거하려는 의도”를 명확히 구분할 수 있습니다.

**실제 사용 예시**

기존 이미지가 `[A, B, C]`이고,
 “A를 삭제하고 C를 대표 이미지로 변경한 뒤 D를 추가”하고 싶은 경우:

```
{
  "imageKeys": ["C", "B", "D"]
}
```

이 한 요청으로,

- A는 삭제
- C는 대표 이미지
- B는 유지
- D는 신규 추가

라는 최종 상태를 안전하게 표현할 수 있습니다.

**정리**

`imageKeys` 기반 이미지 수정 방식은 단순한 구현 변경이 아니라,
 **부분 수정 지원, 데이터 무결성 확보, 사용자 경험 개선, 운영 안정성 강화**를 위한 구조적인 개선입니다.

이 방식은 실제 서비스 운영 환경에서 발생할 수 있는 실패·동시성·보안 이슈를 사전에 차단하며,
 모임 이미지 수정 기능을 장기적으로 안정적으로 확장할 수 있는 기반을 제공합니다. 

## 7. 내 모임 목록 조회

### **GET /api/v2/groups/me**

로그인한 사용자가 **내가 참여한 모임** 또는 **내가 만든 모임**을 조회합니다.
 프론트의 “탭(current / myPost / past)” 의미를 보장하기 위해, `type`에 따라 `filter` 기본값이 자동 적용됩니다.
 목록 조회는 **커서 기반 무한 스크롤** 방식이며, `nextCursor`를 다음 요청의 `cursor`로 전달합니다.

**Authorization**

- `Authorization: Bearer {accessToken}` (로그인 필수)

## 📥 Request

**Query Parameters**

| 이름            | 타입                    | 필수 | 기본값           | 설명                                    |
| --------------- | ----------------------- | ---- | ---------------- | --------------------------------------- |
| type            | String                  | X    | `current`        | current / past / myPost                 |
| cursor          | Long                    | X    | null             | 커서(이전 응답 nextCursor)              |
| size            | int                     | X    | 20               | 1~50 (50 초과 시 50으로 제한)           |
| filter          | GroupListFilter         | X    | type별 자동      | ACTIVE / ARCHIVED / ALL                 |
| includeStatuses | List<GroupV2Status>     | X    | filter 기본 포함 | 포함할 모임 상태                        |
| excludeStatuses | List<GroupV2Status>     | X    | filter 기본 제외 | 제외할 모임 상태                        |
| myStatuses      | List<GroupUserV2Status> | X    | `[ATTEND]`       | 내 참여 상태 필터 (myPost에서는 미사용) |

**type 값**

| type    | 의미         | 조회 기준                        |
| ------- | ------------ | -------------------------------- |
| current | 현재 탭      | 내 참가 기록 기반(내 membership) |
| past    | 과거 탭      | 내 참가 기록 기반(내 membership) |
| myPost  | 내가 만든 탭 | 내가 HOST인 모임(생성자)         |

- `type`이 없으면 `current`
- 허용되지 않은 type이면 `INVALID_MY_GROUP_TYPE`

------

**type -> filter 기본값 자동 적용**

- `type = current` 또는 `myPost` → `filter = ACTIVE`
- `type = past` → `filter = ARCHIVED`

------

**filter 기본 상태 테이블**

내 모임 조회에서도 `filter`는 아래 정책을 그대로 따르며, `includeStatuses / excludeStatuses`로 덮어쓸 수 있습니다.

| filter   | 기본 포함 상태(include)  | 기본 제외 상태(exclude) |
| -------- | ------------------------ | ----------------------- |
| ACTIVE   | RECRUITING, FULL, CLOSED | (없음)                  |
| ARCHIVED | CANCELLED, FINISHED      | (없음)                  |
| ALL      | 전체(조건 미적용)        | (없음)                  |

------

**includeStatuses / excludeStatuses 우선순위**

- `includeStatuses`가 오면 → filter 기본 include 무시, **include=요청값 고정**, **exclude는 초기화(빈 리스트)**
- `excludeStatuses`가 오면 → 해당 상태 제외
- include/exclude 충돌 시 → **exclude 우선** (include에서 exclude를 제거하여 충돌 해소)

------

**myStatuses 기본값 정책**

- `type != myPost`인 경우:`myStatuses`가 없으면 기본 `[ATTEND]`만 조회합니다.
- `type = myPost`인 경우: `myStatuses`는 사용되지 않습니다.

------

## 📤 Response (200 OK)

```json
{
  "status": 200,
  "success": true,
  "data": {
    "items": [
      {
        "id": 1,
        "title": "내 모임(current) 테스트용 - ACTIVE",
        "status": "RECRUITING",
        "location": "서울 서초구",
        "locationDetail": "교대역 1번 출구 근처 카페",
        "startTime": "2026-12-20T19:00:00",
        "endTime": "2026-12-20T21:00:00",
        "images": [
          "https://..._440x240.webp"
        ],
        "tags": ["ME_HTTP", "ACTIVE"],
        "description": "me.http current/active 테스트용 모임입니다.",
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
        "createdAt": "2025-12-19T19:33:25.842489",
        "updatedAt": "2025-12-19T19:33:25.842489",
        "myMembership": {
          "isJoined": true,
          "groupUserId": 2,
          "role": "MEMBER",
          "status": "ATTEND",
          "joinedAt": "2025-12-19T19:33:35.912451",
          "leftAt": null
        }
      }
    ],
    "nextCursor": null
  }
}
```

 **페이징 정책 (Cursor)**

- 정렬: `id DESC`
- 다음 페이지: `id < cursor`
- `nextCursor`가 null이면 마지막 페이지

**Example Requests(참고자료)**

```json
### 1. 내 모임 조회 - current (기본값)
GET /api/v2/groups/me?size=5
Authorization: Bearer {JWT}
```

- `type`을 생략하면 서버가 자동으로 `type=current`로 처리합니다.
- `type=current`이므로 `filter=ACTIVE`가 자동 적용됩니다.
- `myStatuses`를 전달하지 않으면 기본값 `[ATTEND]`가 적용됩니다.
- 즉, **현재 참여 중인 모임(RECRUITING/FULL/CLOSED)** 만 조회됩니다.

------

```json
### 2. 내 모임 조회 - current (명시)
GET /api/v2/groups/me?type=current&size=5
Authorization: Bearer {JWT}
```

- UI에서 “현재 모임” 탭 클릭 시 사용하는 기본 요청 형태입니다.
- 동작은 type 생략 시와 동일하지만, 의미를 명확히 표현합니다.

------

```json
### 3. 내 모임 조회 - current 다음 페이지
GET /api/v2/groups/me?type=current&size=5&cursor={nextCursor}
Authorization: Bearer {JWT}
```

- 이전 응답의 `nextCursor`를 `cursor`로 전달하여 다음 페이지를 조회합니다.
- 페이징 기준은 `id DESC` + `id < cursor` 입니다.
- `nextCursor`가 null이면 마지막 페이지입니다.

------

```json
### 4. 내 모임 조회 - past 탭
GET /api/v2/groups/me?type=past&size=5
Authorization: Bearer {JWT}
```

- `type=past`이므로 `filter=ARCHIVED`가 자동 적용됩니다.
- 기본적으로 `CANCELLED / FINISHED` 상태의 모임이 조회됩니다.
- “과거에 참여했던 모임” 탭에 대응됩니다.

------

```json
### 5. 내 모임 조회 - myPost (내가 만든 모임)
GET /api/v2/groups/me?type=myPost&size=10
Authorization: Bearer {JWT}
```

- 내가 HOST(생성자)인 모임만 조회합니다.
- `myStatuses`는 사용되지 않습니다.
- 참여 상태가 아니라 “내가 만든 모임인지”가 기준입니다.
- 이 경우 `myMembership`은 null일 수도 있습니다.

------

```json
### 6. 내 모임 조회 - size 최대치 초과 요청
GET /api/v2/groups/me?type=current&size=200
Authorization: Bearer {JWT}
```

- size는 최대 50까지 허용됩니다.
- 50을 초과해도 서버에서 자동으로 50으로 제한합니다.

------

```json
### 7. 내 모임 조회 - filter=ALL
GET /api/v2/groups/me?type=current&filter=ALL&size=10
Authorization: Bearer {JWT}
```

- `filter=ALL`은 상태 조건을 적용하지 않습니다.
- 단, 여전히 “내 참가 기록 기반”이라는 성격은 유지됩니다.
- 상태에 관계없이 내가 속했던 모든 모임을 보고 싶을 때 사용합니다.

------

```json
### 8. 내 모임 조회 - includeStatuses 지정
GET /api/v2/groups/me?type=current&includeStatuses=CLOSED&size=10
Authorization: Bearer {JWT}
```

- `includeStatuses`가 오면 filter의 기본 include는 무시됩니다.
- CLOSED 상태의 모임만 조회됩니다.
- exclude는 내부적으로 초기화됩니다.

------

```json
### 9. 내 모임 조회 - includeStatuses 여러 개
GET /api/v2/groups/me?type=current&includeStatuses=RECRUITING&includeStatuses=FULL&size=10
Authorization: Bearer {JWT}
```

- 여러 상태를 동시에 포함할 수 있습니다.
- RECRUITING + FULL 상태의 모임만 조회됩니다.

------

```json
### 10. 내 모임 조회 - excludeStatuses 사용
GET /api/v2/groups/me?type=current&filter=ACTIVE&excludeStatuses=CLOSED&size=10
Authorization: Bearer {JWT}
```

- ACTIVE 기본 상태(RECRUITING/FULL/CLOSED) 중
- CLOSED 상태만 제외하고 조회합니다.

------

```json
### 11. 내 모임 조회 - include / exclude 충돌 예시
GET /api/v2/groups/me?type=current&includeStatuses=RECRUITING&includeStatuses=FULL&excludeStatuses=RECRUITING&size=10
Authorization: Bearer {JWT}
```

- include와 exclude가 충돌하면 **exclude가 우선**됩니다.
- RECRUITING은 최종 결과에서 제거됩니다.
- 결과적으로 FULL 상태만 조회됩니다.

------

```json
### 12. 내 모임 조회 - myStatuses로 참여 상태 필터링
GET /api/v2/groups/me?type=current&myStatuses=LEFT&size=10
Authorization: Bearer {JWT}
```

- 내가 `LEFT` 상태인 모임만 조회합니다.
- 기본값 `[ATTEND]` 대신 요청값이 사용됩니다.
- 탈퇴한 모임 목록을 보고 싶을 때 사용합니다.

------

```json
### 13. 내 모임 조회 - myStatuses 여러 개
GET /api/v2/groups/me?type=current&myStatuses=LEFT&myStatuses=KICKED&size=10
Authorization: Bearer {JWT}
```

- LEFT 또는 KICKED 상태의 모임을 한 번에 조회합니다.
- “과거에 참여했지만 현재는 속하지 않은 모임” 목록에 활용할 수 있습니다.

------

```json
### 14. 내 모임 조회 - 잘못된 type (실패 예시)
GET /api/v2/groups/me?type=currrent&size=5
Authorization: Bearer {JWT}
```

- `type`은 `current / past / myPost`만 허용됩니다.
- 그 외 값이면 `INVALID_MY_GROUP_TYPE` 오류가 발생합니다.

## 

## 8. 🚧(예정) 모임 삭제