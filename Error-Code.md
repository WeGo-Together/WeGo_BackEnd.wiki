## 🟥 공통 예외 응답 구조 (RFC 9457 기반)

```json
{
  "type": "https://your-domain.com/problem/{error-id}",
  "title": "{짧은 오류 요약}",
  "status": {HTTP 상태 코드},
  "detail": "{상세 메시지}",
  "instance": "{요청한 API 경로}",
  
  "errorCode": "{서비스 내부 비즈니스 코드}"  // 확장 필드
}
```

## 예시 응답
```json
{
  "type": "https://example.com/errors/user-not-found",
  "title": "USER_NOT_FOUND",
  "status": 404,
  "detail": "요청한 ID의 사용자를 찾을 수 없습니다.",
  "instance": "/api/v1/users/123",
  "errorCode": "U001" 
}
```

## Description

- type : 문서화된 오류 식별자 URL
- title : 짧은 오류 제목
- status : HTTP Status Code
- detail : 문제 상세 메시지
- instance : 오류가 발생한 API 경로
- errorCode : 서비스 내부 비즈니스 코드 (커스텀 코드 적용)

### ❗ Error Response

| HTTP | type | errorCode | 설명 |
|------|------|-----------|------|
| 404 | /problem/user-not-found | U001 | USER_NOT_FOUND |
| 400 | /problem/invalid-request | C001 | INVALID_REQUEST_ERROR |