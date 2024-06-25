## Get all the favorite listings Ids of a particular user 
1. *`URL`* 
    /users/:userId/favorites
2. *`Method`*
    GET
3. *`Authenticated`*

***Response payload***:.When we fetch the favorites listings Ids of a user, we receive the below listings.

 ```  
For example: 
{
    "status": "success",
    "data": [
        {
            "id": 9,
            "userId": 4,
            "cityId": 1,
            "listingId": 3
        },
        {
            "id": 10,
            "userId": 4,
            "cityId": 1,
            "listingId": 2
        }
    ]
}
```
## add a listing into favorites 
1. *`URL`* 
    /users/:userId/favorites
2. *`Method`*
    POST
3. *`Authenticated`*

***Request Payload***: When we post a listing to the favorites table, we require the below data.
```  
For example: 
{
    "cityId": 1,
    "listingId": 2
}

```
***Response payload***:.We receive the below status when we post a listing to the favorites table.
```  
For example: 
{
    "status": "success",
    "id": 11
}
```


## Get a particular listing of a city.
1. *`URL`* 
    /users/:userId/favorites/listings
2. *`Method`*
    GET
3. *`Authenticated`*

***Response payload***:.When we fetch a particular listing, we need to fetch by Id.

 ```  
For example: users/4/favorites/listings
{
    "status": "success",
    "data": [
        {
            "id": 2,
            "userId": 2,
            "title": "favorite_title 1",
            "place": "paderborn",
            "description": "favorite_desc",
            "media": null,
            "categoryId": 1,
            "subcategoryId": null,
            "address": null,
            "email": "spoorthi@gmail.com",
            "phone": "014526371829",
            "website": null,
            "price": null,
            "discountPrice": null,
            "logo": "user_4/1683100231384.jpeg",
            "statusId": 3,
            "sourceId": 1,
            "longitude": null,
            "latitude": null,
            "villageId": null,
            "startDate": null,
            "endDate": null,
            "createdAt": "2023-05-03T05:50:54.000Z",
            "cityId": "1"
        }
    ]
}
```

## Delete a particular listing from favorites.
1. *`URL`* 
    /users/:userId/favorites/:favoriteId
2. *`Method`*
    DELETE
3. *`Authenticated`*

***Response payload***:When we successfully delete a listing, we receive the below status.
``` 
For example: /users/:4/favorites/11
{
    "status": "success",
}
```