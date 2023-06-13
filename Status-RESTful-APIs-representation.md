## Get all the status
 `Response  to the user's GET request.`
1. *`URL`* 
    /status
2. *`Method`*
    GET

***Response payload***:.When we fetch the status API, we receive all the different statuses.

 ```  
For example: 
{
    "status": "success",
    "data": [
        {
            "id": 1,
            "name": "Active"
        },
        {
            "id": 2,
            "name": "Inactive"
        },
        {
            "id": 3,
            "name": "Pending"
        }
    ]
}
```