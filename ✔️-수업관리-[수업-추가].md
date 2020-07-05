## 🟧 수업 추가
수업추가 버튼👇🏻 

| 메소드 | 경로 | 뷰 |
|----|----|----|
| POST | /lecture | 마이 |


### ↗️ Request Header
```
{
    "Content-Type": "application/json",
    "jwt": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZHgiOjIsIm5hbWUiOiLqsr3shJ
}
```

### ↗️ Request Body
```
{
  "lectureName": "엄서영과 권세희의 수학수업",
  "schedules": [
                 {day:월, orgStartTime:"01:00pm", orgEndTime:"03:00pm" },
                 {day:금, orgStartTime:"01:00pm", orgEndTime:"03:00pm" },
               ]
  "orgLocation": "스타벅스 신촌점 2층",
  "bank": "하나",
  "accountNumber": "333302039123092",
  "totalHours": 16,
  "price": 50
}
```

### ↘️ Response Body

#### 🔵 success
```
{
    "status": 204,
    "success": true,
    "message": "수업 추가 성공"
}
```

#### ❌ fail
- 데이터 누락
```
{
    "status": 400,
    "success": false,
    "message": "필요한 값이 없습니다",
}
```