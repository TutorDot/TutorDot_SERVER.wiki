## [Calander] 일정 추가 (보충수업)ㅤ

| 메소드 | 경로                                        | 설명       | 뷰   |
| ------ | ------------------------------------------- | ---------- | ---- |
| POST    | /calander/class/:cid | 수업 일정 추가 | 캘린더 |


## Request Header

```json
{
    "Content-Type": "application/json"
}
```

## Request Body
```json
{
   "date": "2020-05-30",
   "startTime": "01:00",
   "endTime": "03:00",
   "location": "강남구청역 스타벅스 2층"
}
```

## Response

### < Success >
```json
{
    "status": 200,
    "success": true,
    "message": "",
    "data": {
       "lectureName": "신연상 학생 수학 수업",
       "date": "2020-05-30",
       "startTime": "01:00",
       "endTime": "03:00",
       "location": "강남구청역 스타벅스 2층"    
   }
}
```

### < Fail >

- 추가 실패

```json
{
   "status" : 200,
   "success" : false,
   "message" : "수업 등록 실패"
}
```
