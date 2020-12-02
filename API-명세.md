## 공통 사항
- 상태코드는 성공이면 200 / 실패면 400으로 통일
- 성공했을때만 "message"가 존재, 실패하면 "result"만 존재. 귀찮아서 에러코드 바이패스 함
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
                "id": 44,
                "boardName": "딸기",
                "title": "딸기는 겨울에",
                "author": "딸기 빌런",
                "content": "딸기 딸기 딸기",
                "password": "1234",
                "liked": 0,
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

## GET /api/v1/search
### 요청 쿼리
- name : 작물이름(ex 사과)
### 응답 바디(의미 없음 바뀔 예정)
```
{
    "message": "Success",
    "result": [
        {
            "name": "딸기",
            "area": "경상남도 김해시",
            "count": "3634"
        }
    ]
}
## GET /api/v1/ranking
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
```

## GET /api/v1/ranking
