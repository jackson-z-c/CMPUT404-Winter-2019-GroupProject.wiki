
# Endpoint: /service/posts/{postid}/comments/
## Method: GET,POST
### Get/POST comments of a post
```
GET https://my-blog-2.herokuapp.com/service/posts/36e3f299-1976-44c6-9324-6a02a35392a5/comments/
(With Header "X-UUID": "902f61fd-9513-49cf-9722-17d40230976d")

{
    "query": "comments",
    "count": 1,
    "size": 50,
    "comments": [
        {
            "id": "416bbfe1-c182-4d61-9449-2eeb3da8fb94",
            "author": {
                "id": "902f61fd-9513-49cf-9722-17d40230976d",
                "displayName": "Jackson2",
                "url": "https://myblog-cool.herokuapp.com/service/author/902f61fd-9513-49cf-9722-17d40230976d",
                "host": "https://myblog-cool.herokuapp.com/",
                "github": null
            },
            "postid": "36e3f299-1976-44c6-9324-6a02a35392a5",
            "comment": "Test from command line",
            "contentType": "text/plain",
            "published": "2019-04-03T21:24:32.024652-06:00"
        }
    ]
}
```
```
POST https://my-blog-2.herokuapp.com/service/posts/36e3f299-1976-44c6-9324-6a02a35392a5/comments/

{
    "query": "addComment",
    "post":"https://my-blog-2.herokuapp.com/service/postdetails/36e3f299-1976-44c6-9324-6a02a35392a5/",
    "comment":{
        "author": {
                "id": "902f61fd-9513-49cf-9722-17d40230976d",
                "displayName": "Jackson2",
                "url": "https://myblog-cool.herokuapp.com/service/author/902f61fd-9513-49cf-9722-17d40230976d",
                "host": "https://myblog-cool.herokuapp.com/",
                "github": "https://github.com/Zhipeng-Chang/"
    },
    "comment":"Test from command line",
    "contentType":"text/plain"
    }
}

# 200 OK
{
    "query": "addComment",
    "success": true,
    "message": "Comment Added"
}

# 403 Forbidden
{
	"query": "addComment",
        "success":false,
        "message":"Comment not allowed"
}
```