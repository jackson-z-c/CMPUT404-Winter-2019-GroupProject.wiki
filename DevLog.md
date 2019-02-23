Feb 06, 2019: by Jackson 
1. Added the basic login and logout for auth
2. Added the swagger for APIs control

Feb 23: by Jackson 
Got 70% APIs work:

* GET http://service/author/posts?page=4&size=50 **100% works**
* GET http://service/author/posts?page=4 **100% works**
* GET http://service/posts/{post_id}/comments access to the comments in a post **100% works**
* GET http://service/posts/{post_id}/comments?page=4 **100% works**
* GET http://service/posts/{post_id}/comments?page=4&size=40 **100% works**
* POST http://service/posts/{POST_ID}/comments **100% works**
* GET http://service/author/<authorid>/friends/<authorid2> **not yet implemented**
* POST to http://service/author/<authorid>/friends **not yet implemented **
* POST to http://service/posts/{POST_ID}  **100% works**
* GET http://service/posts/{POST_ID} **100% works**
* POST http://service/friendrequest **100% works**
* GET http://service/author/{id} **100% works**
