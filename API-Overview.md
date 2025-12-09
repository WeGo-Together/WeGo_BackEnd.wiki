## 🟦 공통 응답 형식 (Success)

```json
{
  "status": 201,
  "message": "요청이 정상적으로 처리되었습니다.",
  "data": { ... }
}
```

#### Description
- status: HttpStatus Code (2XX) (int)
- message: 응답 메시지
- data: 실제 응답 데이터(JSON)