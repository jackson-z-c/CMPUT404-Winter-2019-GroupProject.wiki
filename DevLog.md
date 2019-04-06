## Feb 06, 2019: by Jackson 
1. Added the basic login and logout for auth
2. Added the swagger for APIs control

## Feb 23: by Jackson 

**Got 70% APIs work:**

* GET http://service/author/posts?page=4&size=50   **Done! 100% works**
* GET http://service/author/posts?page=4   **Done! 100% works**
* GET http://service/posts/{post_id}/comments   **Done! 100% works**
* GET http://service/posts/{post_id}/comments?page=4   **Done! 100% works**
* GET http://service/posts/{post_id}/comments?page=4&size=40   **Done! 100% works**
* POST http://service/posts/{POST_ID}/comments   **Done! 100% works**
* GET http://service/author/{authorid}/friends/{authorid2}   **not yet implemented**
* POST http://service/author/{authorid}/friends   **not yet implemented**
* POST http://service/posts/{POST_ID}   **Done! 100% works**
* GET http://service/posts/{POST_ID}   **Done! 100% works**
* POST http://service/friendrequest   **Done! 100% works**
* GET http://service/author/{userid}   **Done! 100% works**

## Feb 26 by Jackson:

* Successfully moved our media/images folder to Amazon S3 storage!!! Yeah~~~

## Feb 27 by Jackson:

* Reverted back to database storge for images:(

## Mar 21 by Jackson:
* GET http://service/author/{authorid}/friends/{authorid2}  **Done! 100% works**
* POST http://service/author/{authorid}/friends **Done! 100% works**

## Apr 3 by Jackson:
* All public endpoints should be done, please follow the documentation to use them

### ("✔️" means the user story has been implemented)

* ✔️ As an author, I want to make posts.
* ✔️ As an author, posts I create can link to images.
* ✔️ As a server admin, images can be hosted on my server.
* ✔️ As an author, posts I create be private to me
* ✔️ As an author, posts I create be private to another author
**(note: authors can only choose an author from their friends' list, if they unfriend later on, the private post will not be available. e.g. A and B are friends, B made a private post to A, A should be able to see the private post from B. If later on, B unfriend with A, then A wouldn't be able to see the post even if the post private to A .)**
* ✔️ As an author, posts I create be private to my friends
* ✔️ As an author, posts I create be private to friends of friends
* ✔️ As an author, posts I create be private to only friends on my host
* ✔️ As an author, posts I create can be public
* ✔️ As an author, posts I make can be in simple plain text
* ✔️ As an author, posts I make can be in markdown (commonMark is good)
* ✔️ As an author, I want a consistent identity per server
* ✔️ As a server admin, I want to host multiple authors on my server
* ✔️ As a server admin, I want to share or not share posts with users on other servers.
* ✔️ As a server admin, I want to share or not share images with users on other servers.
**(note: the admin has to choose at least one choice from sharePosts or shareImages, "not sharePosts and not shareImages" is not valid)**
* ✔️ As an author, I want to pull in my back github activity to my “stream”
* ✔️ As an author, I want to post posts to my “stream”
* ✔️ As an author, I want to delete my own posts.
* ✔️ As an author, I want to befriend local authors
* ✔️ As an author, I want to befriend remote authors
* ✔️ As an author, I want to feel safe about sharing images and posts with my friends – images should not publicly accessible without authentication.
* ✔️ As an author, I want un-befriend local and remote authors 
**(note: after remote un-befriend, please wait for about 1 second before refresh the other server's friend list page)**
* ✔️ As an author, I want to be able to use my web-browser to manage my profile
* ✔️ As an author, I want to be able to use my web-browser to manage/author my posts 
**(note: to delete/edit your post, please go to "My Posts" at the right up corner and edit/delete the post by clicking the pencil or trash icon)**
* ✔️ As a server admin, I want to be able add, modify, and remove authors.
* ✔️ As a server admin, I want to be able allow users to sign up but require my OK to finally be on my server
* ✔️ As a server admin, I don’t want to do heavy setup to get the posts of my author’s friends.
* ✔️ As a server admin, I want a restful interface for most operations
* ✔️ As an author, other authors cannot modify my data
* ✔️ As an author, I want to comment on posts that I can access
* ✔️ As an author, my server will know about my friends
* ✔️ As an author, When I befriend someone it follows them, only when the other authors befriends me do I count as a real friend.
* ✔️ As an author, I want to know if I have friend requests.
* ✔️ As an author I should be able to browse the public posts of everyone
* ✔️ As an author I should be able to browse the posts of others depending on my status
* ✔️ As a server admin, I want to be able to add nodes to share with
* ✔️ As a server admin, I want to be able to remove nodes and stop sharing with them.
* ✔️ As a server admin, I can limit nodes connecting to me via authentication.
* ✔️ As a server admin, node to node connections can be authenticated with HTTP Basic Auth
* ✔️ As a server admin, I can disable the node to node interfaces for connections that are not authenticated!
* ✔️ As an author, I want to be able to make posts that are unlisted, that are publicly shareable by URI alone (or for embedding images) **(note: the URL of an unlisted post is in the patter of https://server_name/service/postdetails/{postid}/. e.g if a user from myblog-cool.herokuapp.com created an unlisted post (5eeddb7f-dd7a-4f07-a28b-7eb21dd7bb53) for another author on the same server, the sharing URL will be https://myblog-cool.herokuapp.com/service/postdetails/5eeddb7f-dd7a-4f07-a28b-7eb21dd7bb53/. If the unlisted post is for an author from my-blog-2.herokuapp.com, the sharing URL should be https://my-blog-2.herokuapp.com/service/postdetails/5eeddb7f-dd7a-4f07-a28b-7eb21dd7bb53/)**
