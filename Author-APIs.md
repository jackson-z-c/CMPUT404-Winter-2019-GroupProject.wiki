
###  Endpoint: https://myblog-cool.herokuapp.com/myBlog/author/posts/
* method: GET
* code: HTTP 200 OK
* Response headers:
```
 allow: GET, HEAD, OPTIONS 
 connection: keep-alive 
 content-length: 633 
 content-type: application/json 
 date: Sat, 02 Mar 2019 22:26:41 GMT 
 server: gunicorn/19.9.0 
 vary: Accept, Cookie 
 via: 1.1 vegur 
 x-frame-options: SAMEORIGIN 
```
* Response body:
```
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

###  Endpoint: https://myblog-cool.herokuapp.com/myBlog/author/{user_id1}/friends/{user_id2}/
pass

###  Endpoint: https://myblog-cool.herokuapp.com/myBlog/author/{user_id}/
* method: GET
* code: HTTP 200 OK
* Response headers:
```
 allow: GET, PUT, DELETE, HEAD, OPTIONS 
 connection: keep-alive 
 content-length: 226 
 content-type: application/json 
 date: Sat, 02 Mar 2019 22:51:50 GMT 
 server: gunicorn/19.9.0 
 vary: Accept, Cookie 
 via: 1.1 vegur 
 x-frame-options: SAMEORIGIN 
```
* Response body:
```
{
  "id": "f8637b06-10db-4b0c-be24-5e258bfcd4c4",
  "displayName": "test1",
  "url": "https://myblog-cool.herokuapp.com/myBlog/author/f8637b06-10db-4b0c-be24-5e258bfcd4c4",
  "host": "https://myblog-cool.herokuapp.com",
  "github": null
}
```

* method: PUT
* code: HTTP 400 Error: Bad Request
* Response headers:
```
 allow: GET, PUT, DELETE, HEAD, OPTIONS 
 connection: keep-alive 
 content-length: 81 
 content-type: application/json 
 date: Sat, 02 Mar 2019 22:58:04 GMT 
 server: gunicorn/19.9.0 
 vary: Accept, Cookie 
 via: 1.1 vegur 
 x-frame-options: SAMEORIGIN 

```
* Response body:
```
{
  "displayName": [
    "This field is required."
  ],
  "host": [
    "This field is required."
  ]
}
```

* method: DELETE
pass
* code: 


###  Endpoint: https://myblog-cool.herokuapp.com/myBlog/author/{user_id}/posts/
* method: GET
* code: HTTP 200 OK
* Response headers:
```
 allow: GET, HEAD, OPTIONS 
 connection: keep-alive 
 content-length: 633 
 content-type: application/json 
 date: Sun, 03 Mar 2019 00:53:09 GMT 
 server: gunicorn/19.9.0 
 vary: Accept, Cookie 
 via: 1.1 vegur 
 x-frame-options: SAMEORIGIN 
```
* Response body:
```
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

