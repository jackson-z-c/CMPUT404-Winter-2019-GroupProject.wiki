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
POST https://myblog-cool.herokuapp.com/service/posts/

    {
        "title": "Test post endpoint",
        "content": "Test post endpoint",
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
## Method: GET,POST
### Get a specific post
```
GET https://myblog-cool.herokuapp.com/service/posts/888fe98d-a3d6-45e8-aecc-ea6f4eed4c55/

{
    "title": "Test post endpoint",
    "source": "https://myblog-cool.herokuapp.com/service/posts/888fe98d-a3d6-45e8-aecc-ea6f4eed4c55",
    "origin": "https://myblog-cool.herokuapp.com/service/posts/888fe98d-a3d6-45e8-aecc-ea6f4eed4c55",
    "description": "test",
    "contentType": "text/plain",
    "content": "Test post endpoint",
    "author": {
        "id": "902f61fd-9513-49cf-9722-17d40230976d",
        "displayName": "Jackson2",
        "url": "https://myblog-cool.herokuapp.com/service/author/902f61fd-9513-49cf-9722-17d40230976d",
        "host": "https://myblog-cool.herokuapp.com/",
        "github": "https://github.com/Zhipeng-Chang/"
    },
    "categories": "testing",
    "count": 0,
    "size": 50,
    "next": "https://myblog-cool.herokuapp.com/service/posts/888fe98d-a3d6-45e8-aecc-ea6f4eed4c55/comments",
    "comments": [],
    "published": "2019-04-06T16:40:20.101910-06:00",
    "id": "888fe98d-a3d6-45e8-aecc-ea6f4eed4c55",
    "visibility": "PUBLIC",
    "visibleTo": null,
    "unlisted": false
}
```

### This is needed for FOAF calls, it asks the other server to decide to send us post or not based on friends.
```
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

# Endpoint: /service/author/posts/
## Method: GET
### Posts that are visible to the currently authenticated user
```
GET https://myblog-cool.herokuapp.com/service/author/posts/
(You need "X-UUID" if you request from a remote node)

{
    "query": "posts",
    "count": 54,
    "size": 50,
    "next": "https://myblog-cool.herokuapp.com/service/author/posts/?page=2",
    "posts": [
        {
            "title": "Test post endpoint",
            "source": "https://myblog-cool.herokuapp.com/service/posts/888fe98d-a3d6-45e8-aecc-ea6f4eed4c55",
            "origin": "https://myblog-cool.herokuapp.com/service/posts/888fe98d-a3d6-45e8-aecc-ea6f4eed4c55",
            "description": "test",
            "contentType": "text/plain",
            "content": "Test post endpoint",
            "author": {
                "id": "902f61fd-9513-49cf-9722-17d40230976d",
                "displayName": "Jackson2",
                "url": "https://myblog-cool.herokuapp.com/service/author/902f61fd-9513-49cf-9722-17d40230976d",
                "host": "https://myblog-cool.herokuapp.com/",
                "github": "https://github.com/Zhipeng-Chang/"
            },
            "categories": "testing",
            "count": 0,
            "size": 50,
            "next": "https://myblog-cool.herokuapp.com/service/posts/888fe98d-a3d6-45e8-aecc-ea6f4eed4c55/comments",
            "comments": [],
            "published": "2019-04-06T16:40:20.101910-06:00",
            "id": "888fe98d-a3d6-45e8-aecc-ea6f4eed4c55",
            "visibility": "PUBLIC",
            "visibleTo": null,
            "unlisted": false
        },
        {
            "title": "Allison - empty post!",
            "source": "https://dispersal-app.herokuapp.com/service/posts/ece381c6-74ec-4400-a944-b35b870c07cf",
            "origin": "https://dispersal-app.herokuapp.com/posts/ece381c6-74ec-4400-a944-b35b870c07cf",
            "description": "Nada",
            "contentType": "text/plain",
            "content": "DONUTS FOR EVERYONE",
            "author": {
                "id": "23f0d161-55c0-4937-a5ad-464ab425d67d",
                "displayName": "waveAwesome",
                "url": "https://dispersal-app.herokuapp.com/service/author/23f0d161-55c0-4937-a5ad-464ab425d67d",
                "host": "https://dispersal-app.herokuapp.com/",
                "github": null
            },
            "categories": "[]",
            "count": 0,
            "size": 50,
            "next": "https://dispersal-app.herokuapp.com/posts/ece381c6-74ec-4400-a944-b35b870c07cf/comments",
            "comments": [],
            "published": "2019-04-06T16:12:55.896420-06:00",
            "id": "ece381c6-74ec-4400-a944-b35b870c07cf",
            "visibility": "PUBLIC",
            "visibleTo": "[]",
            "unlisted": false
        },
        ...
```
#  Endpoint: /service/author/{user_id}/posts/
## Method: GET
### Get all visible posts from {user_id} to current user
```
GET https://myblog-cool.herokuapp.com/service/author/902f61fd-9513-49cf-9722-17d40230976d/posts/

{
  "query": "posts",
  "count": 4,
  "size": 50,
  "posts": [
        {
            "title": "Hi This is Jackson from Heroku markdown!",
            "source": "https://myblog-cool.herokuapp.com/service/posts/095cada1-d2e6-4493-aa16-296bfefe93c0",
            "origin": "https://myblog-cool.herokuapp.com/service/posts/095cada1-d2e6-4493-aa16-296bfefe93c0",
            "description": "test",
            "contentType": "text/markdown",
            "content": "<h1>I love 404</h1>\n<h2>Hhahaha</h2>\n<h3>hahahaha</h3>",
            "author": {
                "id": "902f61fd-9513-49cf-9722-17d40230976d",
                "displayName": "Jackson2",
                "url": "https://myblog-cool.herokuapp.com/service/author/902f61fd-9513-49cf-9722-17d40230976d",
                "host": "https://myblog-cool.herokuapp.com/",
                "github": "https://github.com/Zhipeng-Chang/"
            },
            "categories": "test",
            "count": 0,
            "size": 50,
            "next": "https://myblog-cool.herokuapp.com/service/posts/095cada1-d2e6-4493-aa16-296bfefe93c0/comments",
            "comments": [],
            "published": "2019-04-06T15:00:21.244299-06:00",
            "id": "095cada1-d2e6-4493-aa16-296bfefe93c0",
            "visibility": "PUBLIC",
            "visibleTo": "null",
            "unlisted": false
        },
        {
            "title": "Hi This is Jackson from Heroku!",
            "source": "https://myblog-cool.herokuapp.com/service/posts/693994ce-ccae-4bcf-9747-80d672e92fe1",
            "origin": "https://myblog-cool.herokuapp.com/service/posts/693994ce-ccae-4bcf-9747-80d672e92fe1",
            "description": "Hi This is Jackson from Heroku!",
            "contentType": "text/plain",
            "content": "Hi This is Jackson from Heroku!",
            "author": {
                "id": "902f61fd-9513-49cf-9722-17d40230976d",
                "displayName": "Jackson2",
                "url": "https://myblog-cool.herokuapp.com/service/author/902f61fd-9513-49cf-9722-17d40230976d",
                "host": "https://myblog-cool.herokuapp.com/",
                "github": "https://github.com/Zhipeng-Chang/"
            },
            "categories": "Hi This is Jackson from Heroku!",
            "count": 0,
            "size": 50,
            "next": "https://myblog-cool.herokuapp.com/service/posts/693994ce-ccae-4bcf-9747-80d672e92fe1/comments",
            "comments": [],
            "published": "2019-04-06T14:59:32.062907-06:00",
            "id": "693994ce-ccae-4bcf-9747-80d672e92fe1",
            "visibility": "PUBLIC",
            "visibleTo": "null",
            "unlisted": false
        }
        ...
  ]
}
```


