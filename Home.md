# ✔️ BaseURL = 15.165.186.228:3000

** lid : lectureId<br>
** did : diaryId<br>
** cid : classId<br>
** qid : questionId<br>

** color(수업 색) : yellow , red , green , blue , purple  

### 계정관련 (User)

* [POST] `/user/signup` - 회원가입
* [POST] `/user/signin` - 로그인
* [POST] `/user/signin/duplication` - 로그인 아이디 중복 확인
* [POST] `/user/changepassword` - 비밀번호 변경
* [GET] `/user/profile` - 간편 프로필
* [PUT] `/user/profile` - 프로필 수정
* [PUT] `/user/intro` - 자기소개서 수정
* [DELETE] `/user/profile` - 서비스 탈퇴

### 수업관리 (Lecture)

* [GET] `/lecture` - 수업 목록 조회
* [GET] `/lecture/:lid` - 수업 상세 조회
* [PUT] `/lecture/:lid` - 수업 정보 수정
* [GET] `/lecture/invitation/:lid` - 수업 초대
* [POST] `/lecture/invitation` - 수업방 연결
* [POST] `/lecture` - 수업 추가
* [DELETE] `/lecture/:lid` - 수업방 나가기
* [GET] `/lecture/name` - 토글 수업목록 조회

### 캘린더 (Calander)

* [GET] `/calander` - 전체 수업 일정 조회
* [GET] `/calander/:lid` - 특정 수업 일정 조회
* [POST] `/calander/class` - 일정 추가
* [GET] `/calander/class/:cid` - 상세 일정 조회
* [PUT] `/calander/class/:cid` - 일정 수정
* [DELETE] `/calander/class/:cid` - 일정 삭제


### 수업일지 (Diary)

* [GET] `/diary` - 전체 수업 일지 조회
* [GET] `/diary/:lid` - 특정 수업 일지 조회
* [GET] `/diary/bar/:lid` - 막대그래프 조회
* [PUT] `/diary/hw/:did` - 수업 일지 수정

### 질문란 (question)

* [GET] `/question` - 전체 수업 질문 조회
* [GET] `/question/:lid` - 상세 수업 질문 조회
* [POST] `/question` - 질문 작성
* [GET] `/question/question/:qid` - 상세 질문 조회 

### 알림 (notice)

* [GET] `/notice` - 알림 탭
* [GET] `/notice/:lid` - 알람 > 수업선택
* [GET] `/notice/addlecture` - 알람 > 수업일지가 추가되었습니다.