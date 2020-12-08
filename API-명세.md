## 공통 사항
- 상태코드는 성공이면 200 / 실패면 400으로 통일
- 성공했을때만 "message"가 존재, 실패하면 "result"만 존재. 귀찮아서 에러코드 바이패스 함

## GET /api/v1/boards/rank
### 응답 Body
```
{
    "message": "Success",
    "result": [
        {
            "boardName": "딸기",
            "score": 37
        },
        {
            "boardName": "토마토",
            "score": 2
        },
        {
            "boardName": "감",
            "score": 1
        },
        {
            "boardName": "포도",
            "score": 1
        },
        {
            "boardName": "참다래",
            "score": 1
        },
        {
            "boardName": "사과",
            "score": 1
        },
        {
            "boardName": "쌀",
            "score": 1
        },
        {
            "boardName": "감귤",
            "score": 1
        },
        {
            "boardName": "복숭아",
            "score": 1
        },
        {
            "boardName": "감자",
            "score": 1
        },
        {
            "boardName": "마늘",
            "score": 1
        },
        {
            "boardName": "수박",
            "score": 1
        }
    ]
}
```
## GET /api/v1/boards
게시판(커뮤니티) 리스트 가져오기
### 응답 Body
```
{
    "message": "Success",
    "result": [
        "감",
        "딸기"
    ]
}
```
## GET /api/v1/posts
게시글 목록 가지고 오기

### 요청 Query
- name : 어떤 게시판인지 (ex-"딸기")
- range : 한번에 몇 개씩 볼건지(ex-10)
- page : 몇 번째 페이지

### 응답 Body 예시
```
{
    "message": "Success",
    "result": {
        "totalPage": 5,
        "posts": [
           {
                "id": 49,
                "boardName": "딸기",
                "title": "딸기 재배",
                "author": "",
                "content": "딸기 딸기 딸기",
                "password": "1234",
                "liked": 0,
                "image": "",
                "created": "2020-12-03T08:23:49Z",
                "Comment": null
            },
            ...
        ]
     }
}
```
## POST /api/v1/posts
게시글 올리기
### 요청 Body
```
{
    "boardName": "딸기",
    "title": "딸기는 겨울에",
    "auth":"딸기빌런",
    "content":"딸기 딸기 딸기",
    "password":"1234"

}
```
### 응답 Body
result는 게시물의 id
```
{
    "message": "Success",
    "result": 47
}
```
## PUT /api/v1/posts/{id}
id는 게시글의 id
### 요청 Body
```
{
    "content":"딸기 딸기 딸기22222",
    "password":"1234"
}
```
### 응답 Body
```
{
    "message": "updated",
    "result": ""
}
```
## PUT /api/v1/posts/{id]/liked
싫어요/좋아요 취소는 안만듬
### 요청은 그냥 쏘면됨
### 응답 Body
```
{
    "message": "updated",
    "result": ""
}
```
## GET /api/v1/posts/{id}
### 요청은 그냥 쏘면됨
### 응답 Body
```
{
    "message": "Success",
    "result": {
        "id": 43,
        "boardName": "딸기",
        "title": "딸기는 겨울에",
        "author": "딸기 빌런",
        "content": "딸기 딸기 딸기22222",
        "password": "1234",
        "liked": 39,
        "Comment": [
            {
                "Id": 1,
                "postId": 43,
                "author": "딸기 싫어",
                "content": "딸기 뻐큐",
                "password": "1234"
            },
            {
                "Id": 2,
                "postId": 43,
                "author": "딸기 싫어",
                "content": "딸기 뻐큐",
                "password": "1234"
            }
        ]
    }
}
```
## POST /api/v1/comment
#### 요청 Body
```
{
    "PostId":43, 
    "Author":"딸기 싫어", 
    "Content":"딸기 뻐큐", 
    "Password": "1234"
}
```
### 응답 Body
```
{
    "message": "success",
    "result": ""
}
```

## PUT /api/v1/comment
id는 댓글 id
### 요청 Body
```
{
    "id":2, 
    "content":"딸기 222뻐큐", 
    "password": "1234"
}
```
### 응답 Body
```
{
    "message": "updated",
    "result": ""
}
```
## POST /api/v1/images
### 요청 Body
- Content-Type: multipart/form-data; 
- image : 파일
### 응답 Body
```
{
    "message": "Success",
    "result": "https://crop-pick.s3-ap-northeast-2.amazonaws.com/파일.확장자"
}
```

## GET /api/v1/search
### 요청 쿼리
- name : 작물이름(ex 사과)
### 응답 바디
- yearPrice: 연간 가격. 표 형태로 제공됨(년도, 1월 ,2월,...12월)
- consumerPrice: 소비동향 작물(crop), 종류(kind), 가격(price), 전체에서의 비율(rate)
```
{
    "message": "Success",
    "result": {
        "name": "감",
        "yearPrice": [
            [
                2017,
                32035,
                31800,
                31800,
                31800,
                31800,
                31805,
                31957,
                32518,
                33829,
                36938,
                38332,
                39032
            ],
            [
                2018,
                39878,
                41888,
                43470,
                44677,
                44540,
                44713,
                45719,
                45973,
                46594,
                48569,
                49556,
                49380
            ],
            [
                2019,
                49385,
                49380,
                49398,
                49274,
                49180,
                49043,
                48980,
                48993,
                48933,
                46787,
                47242,
                47040
            ],
            [
                2020,
                47100,
                47064,
                47106,
                46990,
                46974,
                48393,
                48719,
                49404,
                51159,
                53719,
                55599,
                56180
            ]
        ],
        "consumerPrice": [
            {
                "crop": "감",
                "kind": "기타감",
                "price": 6,
                "rate": 0.02
            },
            {
                "crop": "감",
                "kind": "단감",
                "price": 14850,
                "rate": 53.99
            },
            {
                "crop": "감",
                "kind": "대봉",
                "price": 4592,
                "rate": 16.69
            },
            {
                "crop": "감",
                "kind": "대봉시",
                "price": 1358,
                "rate": 4.94
            },
            {
                "crop": "감",
                "kind": "반시",
                "price": 613,
                "rate": 2.23
            },
            {
                "crop": "감",
                "kind": "홍시",
                "price": 1882,
                "rate": 6.84
            },
            {
                "crop": "감",
                "kind": "홍시",
                "price": 4206,
                "rate": 15.29
            }
        ]
    }
}
```
## GET /api/v1/ranking
### 요청은 그냥 쏘면 됨 
### 응답 바디
```
{
    "message": "Success",
    "result": [
        {
            "name": "사과",
            "count": "13"
        },
        {
            "name": "딸기",
            "count": "3"
        },
        {
            "name": "",
            "count": "1"
        }
    ]
}
```
