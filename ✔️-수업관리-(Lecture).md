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
  "id": "gngsn",
  "password": "qwerty"
}
```

### ↘️ Response Body

#### 🔵 success
```
{
    "status": 200,
    "success": true,
    "message": "가구 포스트 불러오기 성공",
    "data": {
            "category": "가구>소파/거실가구>소파>일반소파",
            "company": "까로네까사",
            "title": "[50조한정] 로니 토스카 4인용",
            "price": 1379000,
            "discount": 63,
            "imgs": [
                {"imgUrl":"http://tineye.com/images/widgets/mona1.jpg"},
                {"imgUrl":"http://tineye.com/images/widgets/mona2.jpg"},
                {"imgUrl":"http://tineye.com/images/widgets/mona3.jpg"}
            ],
            "reviews": [{
                    "imgUrl": "http://tineye.com/images/widgets/mona1.jpg",
                    "profileImgUrl": "http://tineye.com/images/widgets/mona1.jpg",
                    "name": "seoYng",
                    "createdAt": "2018-05-01",
                    "content": "이거 너무 이쁘고 좋아요. 짱!"
                },
                {
                    "imgUrl": "http://tineye.com/images/widgets/mona1.jpg",
                    "profileImgUrl": "http://tineye.com/images/widgets/mona1.jpg",
                    "name": "dobleB",
                    "price": "2020-05-01",
                    "content": "SOPT 사무실에 너무 잘어울려요. 최고 !"
                }
            ]
        }
}
```

#### ❌ fail
```
{
    "status": 404,
    "success": false,
    "message": "오류 메세지",
}
```

----------------------------------

## 🟧 수업 목록 조회
마이탭 버튼👇🏻 
| 메소드 | 경로 | 뷰 |
|----|----|----|
| GET | /lecture | 마이 |

----------------------------------

## 🟧 토글용 수업 목록 조회
토글 버튼👇🏻 
| 메소드 | 경로 | 마이 |
|----|----|----|
| GET | /lecture/toggle | 캘린더, 수업일지, 알림 |

----------------------------------

## 🟧 수업 초대
수업초대 버튼👇🏻 
| 메소드 | 경로 | 뷰 |
|----|----|----|
| GET | /lecture/invitation | 마이 |

----------------------------------

## 🟧 수업 상세조회
특정 수업 클릭👇🏻 
| 메소드 | 경로 | 뷰 |
|----|----|----|
| GET | /lecture/:lid | 마이 |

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