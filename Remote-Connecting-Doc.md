# If you already connect to my server and want to get all posts available to your current user
## Endpoint: https://myblog-cool.herokuapp.com/service/author/posts/
## Methods: GET
### Call this endpoint with the author UUID as one of the metadata variable called "X-UUID"
### One requirement is that your author endpoint (/service/author/) must be working. I will call this endpoint to verify the author UUID you passed to me


```
GET http://localhost:8000/service/author/posts/

---------------------------------------------------------------------------------------------------------
Here in your code, you should probably add your current user UUID to request metadata by doing: 
headers = {"X-UUID": str(current_user_uuid)}
requests.get(url,headers=headers, auth= ...)
---------------------------------------------------------------------------------------------------------

{
    "query": "posts",
    "count": 976,
    "size": 50,
    "next": "http://localhost:8000/service/author/posts/?author_uuid=dwfwe&page=2",
    "posts": [
        {
            "title": "TEST7",
            "source": "http://localhost:8000/service/posts/ce300597-9238-42e2-8d1f-2cc3530887b8",
            "origin": "http://localhost:8000/service/posts/ce300597-9238-42e2-8d1f-2cc3530887b8",
            "description": "TEST7",
            "contentType": "text/plain",
            "content": "TEST7",
            "author": {
                "id": "3b368f0a-0f18-405e-b57a-78489dfd5fcd",
                "displayName": "test7",
                "url": "http://localhost:8000/service/author/3b368f0a-0f18-405e-b57a-78489dfd5fcd",
                "host": "http://localhost:8000/",
                "github": "https://github.com/Zhipeng-Chang"
            },
            "categories": "TEST7",
            "count": 0,
            "size": 50,
            "next": "http://localhost:8000/service/posts/ce300597-9238-42e2-8d1f-2cc3530887b8/comments",
            "comments": [],
            "published": "2019-03-22T22:16:49.001582-06:00",
            "postid": "ce300597-9238-42e2-8d1f-2cc3530887b8",
            "visibility": "PUBLIC",
            "visibleTo": "null",
            "unlisted": false
        },
        {
            "title": "7000test3 public",
            "source": "http://127.0.0.1:7000//service/posts/d0267417-8fe3-496a-aadf-5eb200d3cd48",
           ....

```