## [Calander] 일정 삭제ㅤ

| 메소드 | 경로                                        | 설명       | 뷰   |
| ------ | ------------------------------------------- | ---------- | ---- |
| DELETE    | /calander/class/:cid | 수업 일정 삭제 | 캘린더 |


## Request Header

```json
{
    "Content-Type": "application/json",
    "jwt": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZHgiOjIsIm5hbWUiOiLqsr3shJ
}
```


## Response

### < Success >
```json
{
    "status": 200,
    "success": true,
    "message": "일정 삭제 성공"
}
```

### < Fail >

- 삭제 실패

```json
{
   "status" : 200,
   "success" : false,
   "message" : "일정 삭제 실패"
}
```
