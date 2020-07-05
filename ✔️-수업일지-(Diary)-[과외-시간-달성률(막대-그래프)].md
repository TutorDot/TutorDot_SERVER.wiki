|메소드|경로|설명|뷰|
|------|---|---|---|
|GET|/diary/bar/:lid|일지 > 과외 선택시|수업일지|

Request Header
============
```
{
  "Content-Type":"aplication/json",
  "jwt":"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZHgiOjIsIm5hbWUiOiLqsr3shJzri4ghIiwiaWF0IjoxNTkwNTY3NDY1fQ.U_cGBtSA3x2G6GZIK_B1Ts5kaWr1jxhgE9t5fPJfbSM"
}
```
* jwt는 login시 생성된 토큰만을 기입해주셔야 유효성 체크가 됩니다. (유효기간 200H)

Response
============

### < success >

```
{
  "status": 200,
  "success": true,
  "message": "막대그래프 조회 성공",
  "data": {
               "color":1,
               "times":3,
               //"hour":12,
               "totalHours":16
          }
       }
```

* color: 수업 별 색깔
* times: 수업 회차
* hour: 총 수업 시간(계속 누적되는 값)
* totalHours: 입금 주기

### < Fail >

* jwt 없을 때

```
{
    "status": 400,
    "success": false,
    "message": "토큰 값이 없습니다."
}
```
* 유효하지 않는 jwt

```
{
    "status": 401,
    "success": false,
    "message": "토큰이 유효하지 않습니다."
}
```

* 만료된 jwt: 로그인 다시 해서 jwt 재발급!

```
{
    "status": 401,
    "success": false,
    "message": "토큰이 만료되었습니다."
}
```

