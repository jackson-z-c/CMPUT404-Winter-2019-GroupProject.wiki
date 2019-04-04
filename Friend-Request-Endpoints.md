# Endpoint: /service/friendrequest/
## Method: GET,POST,PUT,DELETE
### Make a friend request

```
POST https://my-blog-2.herokuapp.com/service/friendrequest/
(author/friend id field accepts both URL and UUID)

{   "query":"friendrequest",
    "author": {
        "id":"https://myblog-cool.herokuapp.com/service/author/902f61fd-9513-49cf-9722-17d40230976d",
        "host":"https://myblog-cool.herokuapp.com/",
        "displayName":"Jackson2",
        "url": "https://myblog-cool.herokuapp.com/service/author/902f61fd-9513-49cf-9722-17d40230976d"
    },
    "friend": {
        "id":"https://my-blog-2.herokuapp.com/service/author/6f010c3a-5bd2-408f-925c-8a95e972105f",
        "host":"https://my-blog-2.herokuapp.com/",
        "displayName":"2ndJackson2",
        "url":"https://my-blog-2.herokuapp.com/service/author/6f010c3a-5bd2-408f-925c-8a95e972105f"

    }
}

```
```
GET, PUT and DELETE are for local using only
```