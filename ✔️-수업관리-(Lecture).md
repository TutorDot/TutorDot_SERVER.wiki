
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