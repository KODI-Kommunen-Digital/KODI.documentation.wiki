## Get all the status
 `Response  to the user's GET request.`
1. *`URL`* 
    /cities/:cityId/villages
2. *`Method`*
    GET

***Response payload***:.When we fetch the village API, we receive the list of villages.

 ```  
For example: /cities/1/villages
{
    "status": "success",
    "data": [
        {
            "id": 1,
            "name": village 1
        }
    ]
}
```