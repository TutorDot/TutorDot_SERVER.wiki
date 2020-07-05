## [Calander] 수업 일정(전체)ㅤ

| 메소드 | 경로                                        | 설명       | 뷰   |
| ------ | ------------------------------------------- | ---------- | ---- |
| GET    | /calander | 전체 수업 일정 조회 | 캘린더 |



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
    "lectureName": "즐건 수학 시간",
    "color": "",
    "times": "6회차",
    "hour": "2시간",
    "location": "강남구청역",
    "date": "2020-05-29",
    "startTime": "02:00pm",
    "endTime": "04:00pm"
}
```


### < Success >
```json
{
    "status": 204,
    "success": true,
    "message": "",
    "data": {
       "lectureName": "즐건 수학 시간",
       "color": "",
       "times": "6회차",
       "hour": "2시간",
       "location": "강남구청역",
       "date": "2020-05-29",
       "startTime": "02:00pm",
       "endTime": "04:00pm"
   }
}
```

### < Fail >

- 조회 실패

```json
{
   "status" : 200,
   "success" : false,
   "message" : "캘린더 조회 실패"
}
```

<br/><br/>

<!--기능2-->
## [Calander] 수업 일정(특정)ㅤ

| 메소드 | 경로                                        | 설명       | 뷰   |
| ------ | ------------------------------------------- | ---------- | ---- |
| GET    | /calander/:lid | 특정 수업 일정 조회 | 캘린더 |

>수학 수업을 선택한 경우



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
    "lectureName": "수학 수업",
    "color": "",
    "times": "6회차",
    "hour": "2시간",
    "location": "강남구청역",
    "date": "2020-05-29",
    "startTime": "02:00pm",
    "endTime": "04:00pm"
}
```


### < Success >
```json
{
    "status": 204,
    "success": true,
    "message": "",
    "data": {
       "lectureName": "즐건 수학 시간",
       "color": "",
       "times": "6회차",
       "hour": "2시간",
       "location": "강남구청역",
       "date": "2020-05-29",
       "startTime": "02:00pm",
       "endTime": "04:00pm"
   }
}
```

### < Fail >

- 조회 실패

```json
{
   "status" : 200,
   "success" : false,
   "message" : "캘린더 조회 실패"
}```
