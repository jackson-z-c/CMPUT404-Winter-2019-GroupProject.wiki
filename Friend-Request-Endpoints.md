# Endpoint: /myBlog/friendrequest/
## Method: GET POST PUT DELETE
### Response body:
```
GET http://localhost:8000/myBlog/friendrequest/`

[
    {
        "id": "ff666a1f-3c48-42bd-a7a4-4c21bb73d33e",
        "author": {
            "id": "e97c4520-5027-4bc5-b81c-1f43276a650e",
            "displayName": "test3",
            "url": "2019-02-21 05:45:11.515561+00:00/myBlog/author/e97c4520-5027-4bc5-b81c-1f43276a650e",
            "host": "2019-02-21 05:45:11.515561+00:00",
            "github": null
        },
        "friend": "2c0eff91-62ee-48f5-b8a5-f036817ed7da",
        "status": "Pending",
        "last_modified_time": "2019-03-03T18:22:07.461581-07:00"
    }
]
```
```
POST http://localhost:8000/myBlog/friendrequest/

{	"query":"friendrequest",
	"author": {
		"id":"http://127.0.0.1:5454/author/e97c4520-5027-4bc5-b81c-1f43276a650e",
		"host":"http://127.0.0.1:5454/",
		"displayName":"Greg Johnson",
        "url":"http://127.0.0.1:5454/author/e97c4520-5027-4bc5-b81c-1f43276a650e"
	},
	"friend": {
		"id":"http://127.0.0.1:5454/author/2c0eff91-62ee-48f5-b8a5-f036817ed7da",
		"host":"http://127.0.0.1:5454/",
		"displayName":"Lara Croft",
        "url":"http://127.0.0.1:5454/author/2c0eff91-62ee-48f5-b8a5-f036817ed7da"

	}
}

```
```
PUT and DELETE are for local using only
```