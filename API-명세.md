
## GET /posts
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
## POST /posts
## PUT /posts/{id}
## PUT /posts/{id]liked
## GET /posts/{id}
## POST /comment
## PUT /comment
