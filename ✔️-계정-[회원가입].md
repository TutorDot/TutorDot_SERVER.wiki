|메소드|경로|설명|뷰|
|------|---|---|---|
|POST|/user/signup|회원가입|회원가입|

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
   "userName":"sehee",
   "email":"ksh2001ksh@naver.com",
   "password":"skjdlaks",
   "role": tutor,
   "intro": "나는 물리와 수학을 가르치는 권세희선생님입니다!",
   "profile":"이미지 경로"
}
```
* userName: 사용자 이름
* email: 사용자 이메일
* password: 사용자 비밀번호
* role: 사용자 역할(튜터/튜티)
* intro: 사용자 한 줄 자기소개
* profile: 사용자 프로필 사진

↘️ Response
============

### 🔵 success 

```
{
  "status": 204,
  "success": true,
  "message": "회원가입 성공"
}
```
### ❌ Fail 

* 아이디 중복

```
{
    "status": 200,
    "success": false,
    "message": "존재하는 ID 입니다."
}
```
* 데이터 누락

```
{
    "status": 400,
    "success": false,
    "message": "필요한 값이 없습니다. userName, email, password, role"
}
```


