|메소드|경로|설명|뷰|
|------|---|---|---|
|PUT|/user/profile|프로필 수정|마이|

Request Header
============
```
{
  "Content-Type":"multipart/form-data",
  "jwt":"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZHgiOjIsIm5hbWUiOiLqsr3shJzri4ghIiwiaWF0IjoxNTkwNTY3NDY1fQ.U_cGBtSA3x2G6GZIK_B1Ts5kaWr1jxhgE9t5fPJfbSM"
}
```
* jwt는 login시 생성된 토큰만을 기입해주셔야 유효성 체크가 됩니다. (유효기간 200H)

Request Body
============
```
{
    "userName":"변경된 sehee",
    "role": tutor,
    "intro": "변경했다ㅏㅏ 나는 물리와 수학을 가르치는 권세희선생님입니다!",
    "profile":"변경된 이미지 경로"
}
```
* userName: 사용자 이름
* role: 사용자 역할(튜터/튜티)
* intro: 사용자 한 줄 자기소개
* profile: 사용자 프로필 사진

Response
============

### < success >

```
{
  "status": 200,
  "success": true,
  "message": "프로필 수정 성공",
  "data": {
       "userName":"변경된 sehee",
       "role": tutor,
       "intro": "변경했다ㅏㅏ 나는 물리와 수학을 가르치는 권세희선생님입니다!",
       "profile":"변경된 이미지 경로"
    }
}
```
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
* 데이터 누락

```
{
    "status": 400,
    "success": false,
    "message": ""
}
```


