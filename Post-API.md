# 📘 Group API (Minimal Spec - v1)

## 1. 노출 모임 목록 조회
### GET /api/v1/groups
노출된 모임 목록을 커서 기반 무한 스크롤로 조회합니다.

keyword에 포함하는 태그(tag), 제목(title), 장소(location)와 일치하는 모임을 OR 조건으로 검색합니다.

## 📥 Request

### Query Parameters
- keyword (optional, String)
  - 검색 키워드
  - tag, title, location 중 하나라도 일치하면 OR 조건으로 검색
- cursor (optional, Number)
  - 마지막으로 받은 아이템의 식별자
  - 첫 페이지 조회 시에는 생략
- size (required, Number)
  - 한 번에 조회할 최대 개수 (예: 20)

### Example Endpoint
GET https://{baseUrl}/api/v1/groups?keyword=스터디&cursor=123&size=20


📤 Response (200 OK)
```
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