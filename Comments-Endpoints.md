
# Endpoint: /service/posts/{postid}/comments/
## Method: GET,POST
### Get/POST comments of a post
```
GET http://localhost:8000/service/posts/37847751-5341-4cb8-8a87-8077a733ee95/comments/

{
    "query": "comments",
    "count": 1,
    "size": 50,
    "comments": [
        {
            "id": "624df99f-9d6a-4534-b7d4-40d6941e2fca",
            "author": {
                "id": "4905ede0-3ace-4ca8-b7f0-e5ae85b53f9a",
                "displayName": "test11",
                "url": "/signup/service/author/4905ede0-3ace-4ca8-b7f0-e5ae85b53f9a",
                "host": "/signup/",
                "github": null
            },
            "postid": "37847751-5341-4cb8-8a87-8077a733ee95",
            "comment": "test comment",
            "contentType": "text/plain",
            "published": "2019-02-21T12:29:18.107671-07:00"
        }
    ]
}
```
```
POST http://localhost:8000/service/posts/77b8536d-725c-4072-b062-7a3a9da20c4b/comments/

{
	"query": "addComment",
	"post":"http://whereitcamefrom.com/posts/zzzzz",
	"comment":{
	    "author":{
	    	"id":"http://127.0.0.1:5454/author/e97c4520-5027-4bc5-b81c-1f43276a650e",
		    "host":"http://127.0.0.1:5454/",
		    "displayName":"Greg Johnson",
            "url":"http://127.0.0.1:5454/author/77b8536d-725c-4072-b062-7a3a9da20c4b",
		    "github": "http://github.com/gjohnson"
			},
	"comment":"Sick Olde English",
	"contentType":"text/markdown"
	}
}

# 200 OK
{
	"query": "addComment",
        "success":true,
        "message":"Comment Added"
}
# 403 Forbidden
{
	"query": "addComment",
        "success":false,
        "message":"Comment not allowed"
}
```