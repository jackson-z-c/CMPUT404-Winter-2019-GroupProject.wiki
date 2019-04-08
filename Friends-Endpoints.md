# Endpoint: /service/author/{user_id}/friends
## Method: GET, POST
### Get friend list of a author
```
GET https://my-blog-2.herokuapp.com/service/author/6f010c3a-5bd2-408f-925c-8a95e972105f/friends/

{
    "query": "friends",
    "authors": [
        "https://myblog-cool.herokuapp.com/service/author/902f61fd-9513-49cf-9722-17d40230976d",
        "https://myblog-cool.herokuapp.com/service/author/a83e75e7-f708-446b-8d7e-abd847c192ba"
    ]
}
```

### Ask a service if anyone in the list is a friend
```
POST https://my-blog-2.herokuapp.com/service/author/6f010c3a-5bd2-408f-925c-8a95e972105f/friends/

{
    "query":"friends",
    "author":"https://my-blog-2.herokuapp.com/service/author/6f010c3a-5bd2-408f-925c-8a95e972105f",
    "authors": [
        "http127.0.0.1:8000/service/author/d2dd9d8d-0fb2-4041-9f7a-287e8044a5fd",
        "localhost:8000/service/author/3b368f0a-0f18-405e-b57a-78489dfd5fcd",
        "https://myblog-cool.herokuapp.com/service/author/902f61fd-9513-49cf-9722-17d40230976d",
        "https://myblog-cool.herokuapp.com/service/author/a83e75e7-f708-446b-8d7e-abd847c192ba"
    ]
}

Response:

{
    "query": "friends",
    "author": "https://my-blog-2.herokuapp.com/service/author/6f010c3a-5bd2-408f-925c-8a95e972105f",
    "authors": [
        "https://myblog-cool.herokuapp.com/service/author/902f61fd-9513-49cf-9722-17d40230976d",
        "https://myblog-cool.herokuapp.com/service/author/a83e75e7-f708-446b-8d7e-abd847c192ba"
    ]
}
```


#  Endpoint: /service/author/{authorid1}/friends/{service2}/author/{authorid2}
### Ask a service if two authors are friends
```
GET https://my-blog-2.herokuapp.com/service/author/6f010c3a-5bd2-408f-925c-8a95e972105f/friends/myblog-cool.herokuapp.com/author/902f61fd-9513-49cf-9722-17d40230976d

{
    "query": "friends",
    "authors": [
        "https://my-blog-2.herokuapp.com/service/author/6f010c3a-5bd2-408f-925c-8a95e972105f",
        "https://myblog-cool.herokuapp.com/service/author/902f61fd-9513-49cf-9722-17d40230976d"
    ],
    "friends": true
}
```
