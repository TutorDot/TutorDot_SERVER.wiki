## 🟧 수업 추가
수업추가 버튼👇🏻 

| 메소드 | 경로 | 뷰 |
|----|----|----|
| POST | /lecture | 마이 |


### ↗️ Request Header
```
{
    "Content-Type": "application/json",
    "jwt": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZHgiOjIsIm5hbWUiOiLqsr3shJ
}
```

### ↗️ Request Body
```
{
  "lectureName": "엄서영과 권세희의 수학수업",
  "schedules": [
                 {day:월, orgStartTime:"01:00pm", orgEndTime:"03:00pm" },
                 {day:금, orgStartTime:"01:00pm", orgEndTime:"03:00pm" },
               ]
  "orgLocation": "스타벅스 신촌점 2층",
  "bank": "하나",
  "accountNumber": "333302039123092",
  "totalHours": 16,
  "price": 50
}
```

### ↘️ Response Body

#### 🔵 success
```
{
    "status": 204,
    "success": true,
    "message": "수업 추가 성공"
}
```

#### ❌ fail
- 데이터 누락
```
{
    "status": 400,
    "success": false,
    "message": "필요한 값이 없습니다",
}
```


----------------------------------

## 🟧 수업 목록 조회
마이탭 버튼👇🏻 

| 메소드 | 경로 | 뷰 |
|----|----|----|
| GET | /lecture | 마이 |

### ↗️ Request Header
```
{
    "Content-Type": "application/json",
    "jwt": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZHgiOjIsIm5hbWUiOiLqsr3shJ
}
```

### ↘️ Response Body

#### 🔵 success
```
{
    "status": 200,
    "success": true,
    "message": "수업 목록 조회 성공",
    "data": [엄서영과 권세희의 수학수업, 이유영과 권세희의 국어수업, 연상이와 세희의 신나는 물리]
}
```

#### ❌ fail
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

----------------------------------

## 🟧 토글용 수업 목록 조회
토글 버튼👇🏻 
| 메소드 | 경로 | 마이 |
|----|----|----|
| GET | /lecture/toggle | 캘린더, 수업일지, 알림 |

### ↗️ Request Header
```
{
    "Content-Type": "application/json",
    "jwt": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZHgiOjIsIm5hbWUiOiLqsr3shJ
}
```

### ↘️ Response Body

#### 🔵 success
```
{
    "status": 200,
    "success": true,
    "message": "수업이름 목록 조회 성공",
    "data": []
}
```

#### ❌ fail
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

----------------------------------

## 🟧 수업 초대
수업초대 버튼👇🏻 
| 메소드 | 경로 | 뷰 |
|----|----|----|
| GET | /lecture/invitation | 마이 |

### ↗️ Request Header
```
{
    "Content-Type": "application/json",
    "jwt": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZHgiOjIsIm5hbWUiOiLqsr3shJ
}
```

### ↘️ Response Body

#### 🔵 success
```
{
    "status": 200,
    "success": true,
    "message": "수업 목록 조회 성공",
    "data": []
}
```

#### ❌ fail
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

----------------------------------

## 🟧 수업 상세조회
특정 수업 클릭👇🏻 
| 메소드 | 경로 | 뷰 |
|----|----|----|
| GET | /lecture/:lid | 마이 |

### ↗️ Request Header
```
{
    "Content-Type": "application/json",
    "jwt": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZHgiOjIsIm5hbWUiOiLqsr3shJ
}
```

### ↘️ Response Body

#### 🔵 success
```
{
    "status": 200,
    "success": true,
    "message": "수업 목록 조회 성공",
    "data": []
}
```

#### ❌ fail
- lid(LectureId)값이 없을 때
```
{
    "status": 400,
    "success": false,
    "message": "lid값이 없습니다.",
}

- 해당 수업이 없을 때
```
{
    "status": 400,
    "success": false,
    "message": "해당 수업이 없습니다. lid를 확인해 주세요.",
}
```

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

----------------------------------

## 🟧 수업 정보 수정
수업 정보 편집완료👇🏻 
| 메소드 | 경로 | 뷰 |
|----|----|----|
| PUT | /lecture/:lid  | 마이 |

----------------------------------

## 🟧 수업방 나가기
수업 나가기 완료👇🏻 
| 메소드 | 경로 | 뷰 |
|----|----|----|
| DELETE | /lecture/:lid | 마이 |

----------------------------------