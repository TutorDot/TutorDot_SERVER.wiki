## [Calander] 일정 수정ㅤ

| 메소드 | 경로                                        | 설명       | 뷰   |
| ------ | ------------------------------------------- | ---------- | ---- |
| PUT    | /calander/class/:cid | 수업 일정 수정 | 캘린더 |


## Request Header

```json
{
    "Content-Type": "application/json",
    "jwt": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZHgiOjIsIm5hbWUiOiLqsr3shJ
}
```

## Request Body
```json
{
   "startTime": "01:00",
   "endTime": "03:00",
   "location": "강남구청역 스타벅스 2층"
}
```
- startTime: 수업 시작 시각
- endTime: 수업 끝나는 시각
- location: 위치 정보

## Response

### < Success >
```json
{
    "status": 200,
    "success": true,
    "message": "일정 수정 성공"
}
```

### < Fail >

- 추가 실패

```json
{
   "status" : 200,
   "success" : false,
   "message" : "일정 수정 실패"
}
```
