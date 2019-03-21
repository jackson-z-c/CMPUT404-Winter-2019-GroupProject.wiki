# Endpoint: /service/friendrequest/
## Method: GET,POST,PUT,DELETE
### Make a friend request

```
POST http://localhost:8000/service/friendrequest/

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
GET, PUT and DELETE are for local using only
```