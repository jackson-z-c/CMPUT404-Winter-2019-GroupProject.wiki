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
