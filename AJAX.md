In our project, AJAX are used in making GET/POST/PUT/DELETE requests from frontend to backend.
# GET Request AJAX Example
```
function getFR_List(url){
    return fetch(url,{
        method:"GET",
        mode:"cors",
        cache:"no-cache",
        credentials:"same-origin",
        headers:{
            "Content-Type":"application/json"
        },
        redirect:"follow",
        referrer:"no-referrer",
    }).then(response => response.json());
}
```
# POST Request AJAX Example
```
function sendFollowRequest(author_id,author_host,author_name,author_url,currentUserName,currentUserID){
    let host = get_host();
    let request_form = {
        "query":"friendrequest",
        "author":{
            'id':currentUserID,
            'host':host,
            'displayName':currentUserName,
            'url': host + currentUserID,
        },
        "friend":{
            'id':author_id,
            'host':author_host,
            'displayName':author_name,
            'url':author_url,
        }
    }
    let body = JSON.stringify(request_form);
    let url_local = host+"service/friendrequest/";
    return fetch(url_local,{
        method:"POST",
        mode:"cors",
        cache:"no-cache",
        credentials:"same-origin",
        body:body,
        headers:{
            "Content-Type":"application/json",
            "Accept": "application/json",
            "x-csrftoken":csrf_token,
        },
        redirect:"follow",
        referrer:"no-referrer",
    })
    .then(response => {
        if (response.status === 200) {
           document.location.reload(true);
        }else{
           alert("Something went wrong: " +  response.status);
        }
    })
}
```