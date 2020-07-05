|메소드|경로|설명|뷰|
|------|---|---|---|
|DELETE|/user/profile|탈퇴 버튼 클릭 시|마이|

↗️ Request Header
============
```
{
  "Content-Type":"application/json",
  "jwt":"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZHgiOjIsIm5hbWUiOiLqsr3shJzri4ghIiwiaWF0IjoxNTkwNTY3NDY1fQ.U_cGBtSA3x2G6GZIK_B1Ts5kaWr1jxhgE9t5fPJfbSM"
}
```
* jwt는 login시 생성된 토큰만을 기입해주셔야 유효성 체크가 됩니다. (유효기간 200H)

↘️ Response
============

### 🔵 success

```
{
  "status": 200,
  "success": true,
  "message": "서비스 탈퇴 성공"
}
```
### ❌ Fail 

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



