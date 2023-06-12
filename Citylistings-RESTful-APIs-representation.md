## Get all the listings of a city 
 `Response  to the user's GET request.`
1. *`URL`* 
    /listings
2. *`Method`*
    GET

***Response payload***:.When we fetch City listings API, we receive the below listings.

 ```  
For example: 
{
    "status": "success",
    "data": [
        {
            "id": 2,
            "userId": 2,
            "title": "title",
            "place": "paderborn",
            "description": "desc",
            "media": null,
            "categoryId": 1,
            "subcategoryId": null,
            "address": null,
            "email": "abc@gmail.com",
            "phone": "014526371829",
            "website": null,
            "price": null,
            "discountPrice": null,
            "logo": "user_7/1683100231384.jpeg",
            "statusId": 3,
            "sourceId": 1,
            "longitude": null,
            "latitude": null,
            "villageId": null,
            "startDate": null,
            "endDate": null,
            "createdAt": "2023-05-03T05:50:54.000Z"
        }
    ]
}
```
## Post all the listings of a city 
 `Response  to the user's POST request.`
1. *`URL`* 
    /listings
2. *`Method`*
    POST
 ***Request Payload***: Payload for the message sent.\

***Response payload***:.When we fetch City listings API, we receive the below listings.
