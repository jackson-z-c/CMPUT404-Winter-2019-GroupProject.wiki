# Endpoint: /service/friendrequest/
## Method: GET,POST,PUT,DELETE
### Make a friend request

```
POST http://localhost:8000/service/friendrequest/

{	"query":"friendrequest",
	"author": {
		"id":"http://127.0.0.1:8000/service/author/87d26643-2eb5-41b6-a87c-b82885f665b9",
		"host":"http://127.0.0.1:8000/",
		"displayName":"test20",
                "url":"http://127.0.0.1:8000/service/author/87d26643-2eb5-41b6-a87c-b82885f665b9"
	},
	"friend": {
		"id":"http://127.0.0.1:8000/service/author/3b368f0a-0f18-405e-b57a-78489dfd5fcd",
		"host":"http://127.0.0.1:8000/",
		"displayName":"test7",
                "url":"http://127.0.0.1:8000/service/author/3b368f0a-0f18-405e-b57a-78489dfd5fcd"

	}
}
```
```
GET, PUT and DELETE are for local using only
```