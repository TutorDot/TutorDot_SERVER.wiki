## [Calander] 수업 일정(특정)ㅤ

| 메소드 | 경로                                        | 설명       | 뷰   |
| ------ | ------------------------------------------- | ---------- | ---- |
| GET    | /calander/:lid | 특정 수업 일정 조회 | 캘린더 |

>신연상 학생 수학 수업을 선택한 경우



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
    "color": "yellow",
    "times": "6회차",
    "hour": "2시간",
    "location": "강남구청역",
    "date": "2020-05-29",
    "startTime": "02:00",
    "endTime": "04:00"
}
```
- lectureName: 튜터가 설정한 수업명
- color: 수업색
- times: 회차 정보
- hour: 한 회차의 수업 시간
- location: 위치 정보
- date: 날짜 정보
- startTime: 수업 시작 시각
- endTime: 수업 끝나는 시각


### < Success >
```json
{
    "status": 200,
    "success": true,
    "message": "",
    "data": {
       "lectureName": "신연상 학생 수학 수업",
       "color": "yellow",
       "times": "6회차",
       "hour": "2시간",
       "location": "강남구청역",
       "date": "2020-05-29",
       "startTime": "02:00",
       "endTime": "04:00"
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
