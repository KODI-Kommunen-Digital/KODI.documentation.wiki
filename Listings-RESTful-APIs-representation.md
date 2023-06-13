## Get all the listings 
 `Response  to the user's GET request.`
1. *`URL`* 
    /listings
2. *`Method`*
    GET

***Response payload***:.When we fetch listings API, we receive the below listings.

 ```  
For example: 
{
    "status": "success",
    "data": [
        {
            "id": 1,
            "userId": 3,
            "title": "neu city",
            "place": null,
            "description": "neuhhh",
            "media": null,
            "categoryId": 1,
            "subcategoryId": null,
            "address": "Paderborn, Kreis Paderborn, North Rhine-Westphalia, Germany",
            "email": null,
            "phone": null,
            "website": null,
            "price": null,
            "discountPrice": null,
            "logo": null,
            "statusId": 1,
            "sourceId": 1,
            "longitude": 8.764869778177559,
            "latitude": 51.71895955,
            "villageId": null,
            "startDate": null,
            "endDate": null,
            "createdAt": "2023-05-25T05:44:28.000Z",
            "username": "name",
            "cityId": 2
        }
    ]
}
```