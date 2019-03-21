# Endpoint: /service/posts/
## Method: GET,POST
### Get all posts marked as public on the server
```
GET /service/posts/

{
    "query": "posts",
    "count": 34,
    "size": 50,
    "posts": [
        {
            "title": "test20 public posts!",
            "source": "http://localhost:8000/service/posts/61a20a9f-9644-42be-9b99-e21c327d4c85",
            "origin": "http://localhost:8000/service/posts/61a20a9f-9644-42be-9b99-e21c327d4c85",
            "description": "test20 public posts!",
            "contentType": "text/plain",
            "content": "test20 public posts!",
            "author": {
                "id": "87d26643-2eb5-41b6-a87c-b82885f665b9",
                "displayName": "test20",
                "url": "http://localhost:8000/service/author/87d26643-2eb5-41b6-a87c-b82885f665b9",
                "host": "http://localhost:8000",
                "github": null
            },
            "categories": "test",
            "count": 2,
            "size": 50,
            "next": "http://localhost:8000/service/posts/61a20a9f-9644-42be-9b99-e21c327d4c85/comments",
            "comments": [
                {
                    "id": "3e9775e7-9d33-4493-8e85-4bbb5e9197e7",
                    "author": {
                        "id": "87d26643-2eb5-41b6-a87c-b82885f665b9",
                        "displayName": "test20",
                        "url": "http://localhost:8000/service/author/87d26643-2eb5-41b6-a87c-b82885f665b9",
                        "host": "http://localhost:8000",
                        "github": null
                    },
                    "postid": "61a20a9f-9644-42be-9b99-e21c327d4c85",
                    "comment": "wow",
                    "contentType": "text/plain",
                    "published": "2019-03-11T21:03:51.913707-06:00"
                },
                ....
```
### Make a new post
```
POST http://localhost:8000/service/posts/

    {
        "title": "test Feb 26 test2",
        "content": "test1 content",
        "contentType": "text/plain",
        "visibility": "PUBLIC",
        "categories":"testing",
        "description": "test",
        "unlisted": false
    }

#200 OK
{
    "query": "addPost",
    "success": true,
    "message": "Post Added"
}
```

# Endpoint: /service/posts/{postid}/
## Method: GET,PUT,DELETE
### Get/Update/Delete a specific post
```
GET http://localhost:8000/service/posts/9fb6cfb4-1768-4265-9150-1b73fe0daae5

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
    "url": "https://myblog-cool.herokuapp.com/service/author/f8637b06-10db-4b0c-be24-5e258bfcd4c4",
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
```
```
PUT http://localhost:8000/service/posts/37847751-5341-4cb8-8a87-8077a733ee95

{
    "title": "testing PUT",
    "source": "http://localhost:8000/posts/37847751-5341-4cb8-8a87-8077a733ee95",
    "origin": "http://localhost:8000/posts/37847751-5341-4cb8-8a87-8077a733ee95",
    "description": "test",
    "contentType": "text/plain",
    "content": "testing PUT",
    "author": {
        "id": "e97c4520-5027-4bc5-b81c-1f43276a650e",
        "displayName": "test3",
        "url": "2019-02-21 05:45:11.515561+00:00/service/author/e97c4520-5027-4bc5-b81c-1f43276a650e",
        "host": "2019-02-21 05:45:11.515561+00:00",
        "github": null
    },
    "categories": "",
    "count": 1,
    "size": 50,
    "next": "http://localhost:8000/posts/37847751-5341-4cb8-8a87-8077a733ee95/comments",
    "comments": [
        {
            "id": "624df99f-9d6a-4534-b7d4-40d6941e2fca",
            "author": {
                "id": "4905ede0-3ace-4ca8-b7f0-e5ae85b53f9a",
                "displayName": "test11",
                "url": "/signup//service/author/4905ede0-3ace-4ca8-b7f0-e5ae85b53f9a",
                "host": "/signup/",
                "github": null
            },
            "postid": "37847751-5341-4cb8-8a87-8077a733ee95",
            "comment": "test comment",
            "contentType": "text/plain",
            "published": "2019-02-21T12:29:18.107671-07:00"
        }
    ],
    "published": "2019-02-21T12:28:15.525361-07:00",
    "postid": "37847751-5341-4cb8-8a87-8077a733ee95",
    "visibility": "PUBLIC",
    "visibleTo": "",
    "unlisted": false
}
```
```
DELETE http://localhost:8000/service/posts/37847751-5341-4cb8-8a87-8077a733ee95

Success deleted
```
# Endpoint: /service/author/posts/
## Method: GET
### Posts that are visible to the currently authenticated user
```
GET "https://myblog-cool.herokuapp.com/service/author/posts/"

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
                "url": "https://myblog-cool.herokuapp.com/service/author/f8637b06-10db-4b0c-be24-5e258bfcd4c4",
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
#  Endpoint: /service/author/{user_id}/posts/
## Method: GET
### Get all visible posts from {user_id} to current user
```
GET "https://myblog-cool.herokuapp.com/service/author/9fb6cfb4-1768-4265-9150-1b73fe0daae5/posts/" 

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
        "url": "https://myblog-cool.herokuapp.com/service/author/f8637b06-10db-4b0c-be24-5e258bfcd4c4",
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


