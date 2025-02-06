# API 아키텍처

## 지원하는 HTTP Method

- GET: 1개 이상의 데이터 조회
- POST: 데이터의 추가
- PUT: 데이터의 수정
- DELETE: 데이터의 삭제
- OPTION(develop only): preflight 전용

## 글로벌 쿼리 파라미터

> 작성 예정

## 응답 형태

### Response Body

#### Success Response Body

```bash
StatusCode: 200

# Body
{
    "status": "SUCCESS",
    "error": null,
    "data": [
        {
            "id": "1",
            "title": "title"
        }
    ],
    "pagination": {}
}
```

#### Error Response Body

```bash
StatusCode: 200

# Body
{
    "status": "ERROR",
    "error": {
        "code": "Validation Error",
        "message": "'username' is required fields."
    }
}
```
