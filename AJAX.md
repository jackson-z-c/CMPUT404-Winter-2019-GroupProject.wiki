In our project, AJAX are used in making GET/POST/PUT/DELETE requests from frontend to backend.
We also use AJAX in friend request notification.
## Notification using jQuery
```
function getFriendReuqest(){
    $.ajax({
        url:"/service/friendrequest/",
        type:"get",
        success:function(data){
            let reqeustNum =  data.length;
            let fRsign = document.querySelector('#FR');
            fRsign.innerHTML = reqeustNum;

        },
        complete:function(data){
            setTimeout(getFriendReuqest,30000); // Pulling every 300 secs
        },
        error:function(){
            console.log('error');
        }
    });
}

$(document).ready(function(){
    setTimeout(getFriendReuqest,0)
});
```
## GET Request AJAX Example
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
## POST Request AJAX Example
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
## PUT request AJAX Example
```
function sendFRrequest(fr_id,status){
    let change_status_form = {
        'id':fr_id,
        'status':status
    }
    let body = JSON.stringify(change_status_form);
    let url = "/service/friendrequest/";
    return fetch(url,{
        method:"PUT",
        mode:"cors",
        cache:"no-cache",
        credentials: "same-origin",
        body:body,
        headers:{
            "Content-Type":"application/json",
            "x-csrftoken":csrf_token
        },
        redirect: "follow",
        referrer: "no-referrer",
    })
    .then(response => {
        if (response.status === 200)
        {
            window.location.replace(get_host()+"service/myfriendslist/");
        }
        else
        {
            alert("Something went wrong: " +  response.status);
        }
    });
}
```
## DELETE request AJAX Example
```
function sendUnFriendRequest(author_id){
    let url = '/service/unfriend/'+author_id+'/';
    return fetch(url,{
        method:"delete",
        mode:"cors",
        cache:"no-cache",
        credentials:"same-origin",
        headers:{
            "Content-Type":"application/json;charset=utf-8",
            "Accept": "application/json",
            "x-csrftoken":csrf_token,
        },
        redirect:"follow",
        referrer:"no-referrer",
    })
    .then(response => {
        if (response.status === 200) 
        { 
            document.location.reload(true); 
        } 
        else 
        {
            alert("Something went wrong: " +  response.status);
        }
    }); 
}
```