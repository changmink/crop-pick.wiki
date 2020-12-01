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
## PUT /api/v1/posts/{id]liked
## GET /api/v1/posts/{id}
## POST /api/v1/comment
## PUT /api/v1/comment
