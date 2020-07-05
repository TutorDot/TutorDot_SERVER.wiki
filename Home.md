# ✔️ BaseURL = 3.22.173.242:3000

### 계정관련 (User)

* [POST] `/user/signup` - 회원가입
* [POST] `/user/signin` - 로그인
* [GET] `/user/profile` - 간편 프로필
* [PUT] `/user/profile` - 프로필 수정
* [DELETE] `/user/profile` - 서비스 탈퇴

### 수업관리 (Lecture)

### 캘린더 (Calander)

### 수업일지 (Diary)

* [GET] `/lecture/toggle` - 과외이름 목록 조회
* [GET] `/diary` - 전체 수업 일지 조회
* [GET] `/diary/:lid` - 특정 수업 일지 조회
* [GET] `/diary/bar/:lid` - 막대그래프 조회
* [PUT] `/diary/hw/:did` - 수업 일지 수정

### 알림 (notice)
