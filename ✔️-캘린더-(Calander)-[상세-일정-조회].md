## [Calander] 상세 수업 일정 조회ㅤ

| 메소드 | 경로                                        | 설명       | 뷰   |
| ------ | ------------------------------------------- | ---------- | ---- |
| GET    | /calander/class/:cid | 상세 수업 일정 조회 | 캘린더 |


## Request Header

```json
{
    "Content-Type": "multipart/form-data",
    "jwt": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZHgiOjIsIm5hbWUiOiLqsr3shJzri4ghIiwiaWF0IjoxNTkwNTY3NDY1fQ.U_cGBtSA3x2G6GZIK_B1Ts5kaWr1jxhgE9t5fPJfbSM"
}
```

## Response

### Response Body
```json
{
    "lectureName": "신연상 학생 수학 수업",
    "date": "2020-05-29",
    "startTime": "02:00pm",
    "endTime": "04:00pm",
    "location": "강남구청역"
}
```
- lectureName: 튜터가 설정한 수업명
- date: 날짜 정보
- startTime: 수업 시작 시각
- endTime: 수업 끝나는 시각
- location: 위치 정보


### < Success >
```json
{
    "status": 200,
    "success": true,
    "message": "상세 수업 일정 조회 성공",
    "data": {
        "lectureName": "신연상 학생 수학 수업",
        "date": "2020-05-29",
        "startTime": "02:00pm",
        "endTime": "04:00pm",
        "location": "강남구청역"
   }
}
```

### < Fail >

- jwt 없을 때
```
{
    "status": 400,
    "success": false,
    "message": "토큰값이 없습니다.",
}
```

- 유효하지 않는 jwt
```
{
    "status": 400,
    "success": false,
    "message": "토큰이 유효하지 않습니다.",
}
```
