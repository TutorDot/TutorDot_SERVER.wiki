|메소드|경로|설명|뷰|
|------|---|---|---|
|POST|/user/signin|로그인 버튼 클릭 시|로그인|

↗️ Request Header
============
```
{
    "Content-Type":"application/json"
}
```
↗️ Request Body
============
```
{
   "email":"ksh2001ksh@naver.com",
   "password":"skjdlaks"
}
```
* email: 사용자 이메일
* password: 사용자 비밀번호

↘️ Response
============

### 🔵 success 

```
{
  "status": 204,
  "success": true,
  "message": "로그인 성공",
  "data": {
      "jwt": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZHgiOjEsIm5hbWUiOiJnbmdzbiIsImlhdCI6MTU4ODU5NjEwOH0.ZvAXsth9RgtwvJRXdjuO3XC6A7uyeFNefhNxi2ok6R4"
    }
}
```
### ❌ Fail

* 비밀번호 오류

```
{
    "status": 200,
    "success": false,
    "message": "비밀번호가 일치하지 않습니다"
}
```
* 존재하지 않는 아이디

```
{
    "status": 200,
    "success": false,
    "message": "존재하지 않는 유저 입니다."
}
```

* 데이터 누락

```
{
    "status": 400,
    "success": false,
    "message": "필요한 값이 없습니다. password"
}
```


