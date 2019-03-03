
# Endpoint: /myBlog/author/posts/
## Method: GET
### Response body:
```
GET "https://myblog-cool.herokuapp.com/myBlog/author/posts/"

{
    "query": "posts",
    "count": 1,
    "size": 50,
    "posts": [
        {
            "title": "test post",
            "source": null,
            "origin": null,
            "description": "testing description",
            "contentType": "text/plain",
            "content": "testing content",
            "author": {
                "id": "f8637b06-10db-4b0c-be24-5e258bfcd4c4",
                "displayName": "test1",
                "url": "https://myblog-cool.herokuapp.com/myBlog/author/f8637b06-10db-4b0c-be24-5e258bfcd4c4",
                "host": "https://myblog-cool.herokuapp.com",
                "github": null
            },
            "categories": "testing",
            "count": 0,
            "size": 50,
            "next": null,
            "comments": [],
            "published": "2019-02-26T19:05:44.002215-07:00",
            "postid": "9fb6cfb4-1768-4265-9150-1b73fe0daae5",
            "visibility": "PUBLIC",
            "visibleTo": "",
            "unlisted": false
        }
    ]
}
```

#  Endpoint: /myBlog/author/{user_id1}/friends/{user_id2}/
pass

#  Endpoint: /myBlog/author/{user_id}/
## Method: GET, PUT, DELETE
### Response body:
```
GET "https://myblog-cool.herokuapp.com/myBlog/author/f8637b06-10db-4b0c-be24-5e258bfcd4c4/" 

{
  "id": "f8637b06-10db-4b0c-be24-5e258bfcd4c4",
  "displayName": "test1",
  "url": "https://myblog-cool.herokuapp.com/myBlog/author/f8637b06-10db-4b0c-be24-5e258bfcd4c4",
  "host": "https://myblog-cool.herokuapp.com",
  "github": null
}
```

#  Endpoint: /myBlog/author/{user_id}/posts/
## Method: GET
### Response body:
```
GET "https://myblog-cool.herokuapp.com/myBlog/author/9fb6cfb4-1768-4265-9150-1b73fe0daae5/posts/" 

{
  "query": "posts",
  "count": 1,
  "size": 50,
  "posts": [
    {
      "title": "test post",
      "source": null,
      "origin": null,
      "description": "testing description",
      "contentType": "text/plain",
      "content": "testing content",
      "author": {
        "id": "f8637b06-10db-4b0c-be24-5e258bfcd4c4",
        "displayName": "test1",
        "url": "https://myblog-cool.herokuapp.com/myBlog/author/f8637b06-10db-4b0c-be24-5e258bfcd4c4",
        "host": "https://myblog-cool.herokuapp.com",
        "github": null
      },
      "categories": "testing",
      "count": 0,
      "size": 50,
      "next": null,
      "comments": [],
      "published": "2019-02-26T19:05:44.002215-07:00",
      "postid": "9fb6cfb4-1768-4265-9150-1b73fe0daae5",
      "visibility": "PUBLIC",
      "visibleTo": "",
      "unlisted": false
    }
  ]
}
```

