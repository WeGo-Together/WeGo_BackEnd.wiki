# 📘 Group API (Minimal Spec - v1)

## 1. 모임 목록 조회 (노출 모임 목록)

### **GET /api/v2/groups**

노출된 모임 목록을 **커서 기반 무한 스크롤** 방식으로 조회합니다.
`keyword`가 있으면 태그(tag), 제목(title), 장소(location)에 대해 **OR 조건**으로 검색합니다.

------

### 📥 Request

**Query Parameters**

- `keyword` (String, optional): 검색 키워드
  - 모임의 제목, 태그, 위치 중 하나라도 포함하면 검색 대상이 됨
  - 예: `"스터디"`, `"강남"`, `"자바"`
- `cursor` (Number, optional): 다음 페이지 조회를 위한 커서 값
  - **이전 응답의 `data.nextCursor` 값을 그대로 사용**
  - 첫 페이지 조회 시에는 생략
- `size` (Number, required): 한 번에 조회할 최대 개수
  - 예: `5`, `10`, `20` 등

**Headers**

- No Required Request Headers

**Example Endpoint**

- 첫 페이지 조회

```json
GET https://{baseUrl}/api/v2/groups?size=5
```

- 다음 페이지 조회

```json
GET https://{baseUrl}/api/v2/groups?size=5&cursor=11
```

- 검색 + 첫 페이지

```json
GET https://{baseUrl}/api/v2/groups?keyword=스터디&size=20
```

------

### 📤 Response (200 OK)

```json
{
  "status": 200,
  "success": true,
  "data": {
    "items": [
      {
        "id": 15,
        "title": "커서 테스트 모임 15 (member 5)",
        "location": "서울 강남구",
        "locationDetail": "강남역 15번 출구 근처 카페",
        "startTime": "2026-12-25T19:00:00",
        "endTime": "2026-12-25T21:00:00",
        "images": [
          "https://cdn.example.com/groups/dummy/member_5_group_3_img0_440x240.webp"
        ],
        "tags": [
          "스터디",
          "더미15"
        ],
        "description": "커서 기반 페이징 테스트용 더미 모임입니다. 번호: 15",
        "participantCount": 1,
        "maxParticipants": 10,
        "createdBy": {
          "userId": 6,
          "nickName": "CursorMember5",
          "profileImage": null
        },
        "createdAt": "2025-12-11T10:32:31.246254",
        "updatedAt": "2025-12-11T10:32:31.246254"
      }
      // ...
    ],
    "nextCursor": 11
  }
}
```

**상위 공통 응답**

- `status` (Number): HTTP 상태 코드 숫자값 (예: 200, 201)
- `success` (Boolean): 요청 성공 여부
- `data` (Object): 모임 목록 및 다음 페이지 정보

**`data` (모임 목록 응답)**

- `items` (GroupListItemResponse[]): 모임 목록 데이터 배열
  - 각 아이템은 개별 모임 카드에 해당
- `nextCursor` (Number or null): 다음 페이지 조회를 위한 커서 값
  - 다음 요청 시 `cursor` 파라미터로 그대로 사용
  - 더 이상 조회할 데이터가 없으면 `null`

**`data.items[]` (GroupListItemResponse – 모임 목록 아이템)**

- `id` (Number): 모임 ID
- `title` (String): 모임 제목
- `location` (String): 모임 기본 위치 정보
  - 예: `"서울 강남구"`
- `locationDetail` (String): 모임 상세 위치 정보
  - 예: `"강남역 15번 출구 근처 카페"`
  - 없을 수 있음
- `startTime` (String, ISO 8601): 모임 시작 일시
  - 예: `"2026-12-25T19:00:00"`
- `endTime` (String, ISO 8601): 모임 종료 일시
  - 예: `"2026-12-25T21:00:00"`
- `images` (String[]): 모임 이미지 URL 목록
  - 각 요소는 이미지 한 장의 URL
  - 일반적으로 첫 번째 이미지가 대표 이미지로 사용됨
  - 최대 3장까지 사용 가능
- `tags` (String[]): 모임 태그 목록
  - 예: `["스터디", "더미15"]`
- `description` (String): 모임 상세 설명
  - 목록 화면에서 간략 설명/요약 용도로 사용 가능
- `participantCount` (Number): 현재 참여 인원 수
- `maxParticipants` (Number): 최대 참여 인원 수
- `createdBy` (Object): 모임 생성자 정보
  - `userId` (Number): 생성자 유저 ID
  - `nickName` (String): 생성자 닉네임
  - `profileImage` (String or null): 생성자 프로필 이미지 URL
- `createdAt` (String, ISO 8601): 모임 생성 일시
  - 예: `"2025-12-11T10:32:31.246254"`
- `updatedAt` (String, ISO 8601): 모임 수정 일시
  - 예: `"2025-12-11T10:32:31.246254"`

------

### 📝 API의 특징 및 특이사항

- **커서 기반 무한 스크롤**
  - `nextCursor`를 활용해 다음 페이지를 조회하는 방식
  - 마지막 아이템의 ID를 커서로 사용하는 형태이며,
     프론트에서는 `nextCursor`가 `null`일 때 “더 보기” 버튼을 숨기면 됨.
- **공개 목록, 인증 불필요**
  - `Authorization` 없이 누구나 호출 가능
  - 메인 피드/탐색 화면 등에 바로 사용할 수 있음.
- **검색과 페이징을 동시에 지원**
  - `keyword` + `cursor` + `size`를 조합해
     “키워드 검색 결과에 대한 무한 스크롤” UI를 구현할 수 있음.
- **목록용 경량 응답 구조**
  - 상세 정보(`userStatus`, `joinedMembers` 등)는 포함하지 않고,
     카드 리스트에 필요한 핵심 정보만 포함하는 구조라
     목록 조회 시에 상대적으로 가볍게 사용할 수 있음.
- **GET /api/v1/groups 차이점**
  - V1: 목록 조회는 1쿼리처럼 보이지만, 
        DTO 조립 중 LAZY 연관(images/tags/users) 접근으로 N+1이 발생할 수 있음.
  - V2: 목록은 **Projection(그룹 1개=1행)**으로 먼저 고정 조회하고, 
        images/tags는 IN 쿼리 + Map 조립으로 붙여 쿼리 수가 예측 가능(보통 3~4쿼리)