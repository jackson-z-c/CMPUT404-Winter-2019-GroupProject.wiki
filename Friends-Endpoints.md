# Endpoint: /myBlog/author/{user_id}/friends
## Method: GET
### Get friend list of a author
```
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
#  Endpoint: /myBlog/author/{user_id1}/friends/{user_id2}/
### Ask a service if anyone in the list is a friend
```
Not yet implemented 
```
