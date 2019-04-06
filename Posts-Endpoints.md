# Endpoint: /service/posts/
## Method: GET,POST
### Get all posts marked as public on the server
```
GET https://myblog-cool.herokuapp.com/service/posts/

{
    "query": "posts",
    "count": 29,
    "size": 50,
    "posts": [
        {
            "title": "Jackson0 public post",
            "source": "https://myblog-cool.herokuapp.com/service/posts/470597d9-b51b-4aea-981d-0d7eec9a6256",
            "origin": "https://myblog-cool.herokuapp.com/service/posts/470597d9-b51b-4aea-981d-0d7eec9a6256",
            "description": "Jackson0 public post",
            "contentType": "text/plain",
            "content": "Jackson0 public post",
            "author": {
                "id": "f6ea3270-3e4d-4547-9ee6-8def7f1fe01a",
                "displayName": "Jackson0",
                "url": "https://myblog-cool.herokuapp.com/service/author/f6ea3270-3e4d-4547-9ee6-8def7f1fe01a",
                "host": "https://myblog-cool.herokuapp.com/",
                "github": "https://github.com/Zhipeng-Chang/"
            },
            "categories": "test",
            "count": 0,
            "size": 50,
            "next": "https://myblog-cool.herokuapp.com/service/posts/470597d9-b51b-4aea-981d-0d7eec9a6256/comments",
            "comments": [],
            "published": "2019-04-04T00:20:13.994774-06:00",
            "id": "470597d9-b51b-4aea-981d-0d7eec9a6256",
            "visibility": "PUBLIC",
            "visibleTo": "null",
            "unlisted": false
        },
        {
            "title": "from 2ndJackson2",
            "source": "https://my-blog-2.herokuapp.com/service/posts/36e3f299-1976-44c6-9324-6a02a35392a5",
            "origin": "https://my-blog-2.herokuapp.com/service/posts/36e3f299-1976-44c6-9324-6a02a35392a5",
            "description": "from 2ndJackson2",
            "contentType": "text/plain",
            "content": "from 2ndJackson2",
            "author": {
                "id": "6f010c3a-5bd2-408f-925c-8a95e972105f",
                "displayName": "2ndJackson2",
                "url": "https://my-blog-2.herokuapp.com/service/author/6f010c3a-5bd2-408f-925c-8a95e972105f",
                "host": "https://my-blog-2.herokuapp.com/",
                "github": null
            },
            "categories": "test",
            "count": 1,
            "size": 50,
            "next": "https://my-blog-2.herokuapp.com/service/posts/36e3f299-1976-44c6-9324-6a02a35392a5/comments",
            "comments": [
                {
                    "id": "416bbfe1-c182-4d61-9449-2eeb3da8fb94",
                    "author": {
                        "id": "902f61fd-9513-49cf-9722-17d40230976d",
                        "displayName": "Jackson2",
                        "url": "https://myblog-cool.herokuapp.com/service/author/902f61fd-9513-49cf-9722-17d40230976d",
                        "host": "https://myblog-cool.herokuapp.com/",
                        "github": "https://github.com/Zhipeng-Chang/"
                    },
                    "postid": "36e3f299-1976-44c6-9324-6a02a35392a5",
                    "comment": "Test from command line",
                    "contentType": "text/plain",
                    "published": "2019-04-03T21:24:32.024652-06:00"
                }
            ],
            "published": "2019-04-03T19:43:26.471257-06:00",
            "id": "36e3f299-1976-44c6-9324-6a02a35392a5",
            "visibility": "PUBLIC",
            "visibleTo": "null",
            "unlisted": false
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

#400 Bad request
```

# Endpoint: /service/posts/{postid}/
## Method: GET,POST,PUT,DELETE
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
# This is needed for FOAF calls, it asks the other server to decide to send us a
# post or not based on friends.

POST https://myblog-3.herokuapp.com/service/posts/9323519c-22df-4cfc-b1ab-3b0aa05d677f/
{
	"query":"getPost",
	"postid":"9323519c-22df-4cfc-b1ab-3b0aa05d677f",
	"url":"https://myblog-3.herokuapp.com/service/posts/9323519c-22df-4cfc-b1ab-3b0aa05d677f",
 	"author":{ 
		"id":"https://myblog-5.herokuapp.com/author/d4385fe0-3dde-4694-8b74-15c7b176b8cb",
		"host":"https://myblog-5.herokuapp.com/",
		"displayName":"3rdTianyi",
		"url":"https://myblog-5.herokuapp.com/author/d4385fe0-3dde-4694-8b74-15c7b176b8cb",
		"github": ""
 	},
 	"friends":[
		"https://myblog-4.herokuapp.com/author/fccc370e-39b7-47cf-acf3-6fd15d0cf7c5"
	]
}

# Response 200 OK:
{
    "title": "Tianyi FOAF",
    "source": "https://myblog-3.herokuapp.com/service/posts/9323519c-22df-4cfc-b1ab-3b0aa05d677f",
    "origin": "https://myblog-3.herokuapp.com/service/posts/9323519c-22df-4cfc-b1ab-3b0aa05d677f",
    "description": "Tianyi FOaf",
    "contentType": "text/plain",
    "content": "Tianyi FOAF",
    "author": {
        "id": "1e75dd79-0aed-4ecf-af98-97670858913f",
        "displayName": "Tianyi",
        "url": "https://myblog-3.herokuapp.com/service/author/1e75dd79-0aed-4ecf-af98-97670858913f",
        "host": "https://myblog-3.herokuapp.com/",
        "github": null
    },
    "categories": "test",
    "count": 0,
    "size": 50,
    "next": "https://myblog-3.herokuapp.com/service/posts/9323519c-22df-4cfc-b1ab-3b0aa05d677f/comments",
    "comments": [],
    "published": "2019-04-04T12:15:46.275203-06:00",
    "id": "9323519c-22df-4cfc-b1ab-3b0aa05d677f",
    "visibility": "FOAF",
    "visibleTo": "null",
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


