# Endpoint: /myBlog/author/{user_id}/friends
## Method: GET, POST
```
Get friend list of a author

GET /myBlog/author/e97c4520-5027-4bc5-b81c-1f43276a650e/friends/

{
    "query": "friends",
    "authors": [
        "http://localhost:8000/myBlog/author/87d26643-2eb5-41b6-a87c-b82885f665b9",
        "http://localhost:8000/myBlog/author/d36cc45b-6082-4e1c-b4d7-3215abba851a",
        "http://localhost:8000/myBlog/author/2c0eff91-62ee-48f5-b8a5-f036817ed7da",
        "localhost:8000/myBlog/author/3b368f0a-0f18-405e-b57a-78489dfd5fcd",
        "https://myblog-cool.herokuapp.com/myBlog/author/8c7f9dcd-93ae-460e-9448-8dc6f1d3fa16"
    ]
}
```
```
Ask a service if anyone in the list is a friend

POST http://localhost:8000/myBlog/author/e97c4520-5027-4bc5-b81c-1f43276a650e/friends/

{
	"query":"friends",
	"author":"http://localhost:8000/myBlog/author/e97c4520-5027-4bc5-b81c-1f43276a650e",
	"authors": [
	    "http127.0.0.1:8000/myBlog/author/d2dd9d8d-0fb2-4041-9f7a-287e8044a5fd",
		"localhost:8000/myBlog/author/3b368f0a-0f18-405e-b57a-78489dfd5fcd",
		"localhost:8000/myBlog/author/3b368f0a-0g18-405e-b57a-78489dfd5fcd",
		"http127.0.0.1:8000/myBlog/author/3ddd9d8d-0fb2-4041-9f7a-287e8044a5fd"
  	]
}

Response:

{
    "query": "friends",
    "author": "http://localhost:8000/myBlog/author/e97c4520-5027-4bc5-b81c-1f43276a650e",
    "authors": [
        "http127.0.0.1:8000/myBlog/author/d2dd9d8d-0fb2-4041-9f7a-287e8044a5fd",
        "localhost:8000/myBlog/author/3b368f0a-0f18-405e-b57a-78489dfd5fcd"
    ]
}
```


#  Endpoint: /myBlog/author/{user_id1}/friends/{user_id2}/
### Ask a service if anyone in the list is a friend
```
Not yet implemented 
```
