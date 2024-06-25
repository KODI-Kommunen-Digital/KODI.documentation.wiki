## Get all the listings of a city 
1. *`URL`* 
   /cities/:cityId/listings
2. *`Method`*
    GET
3. *`PARAMS`* 
    * pageNo: pagination default value is 1, and it should be greater than 0, 
    * pageSize: It is the number of listings you want to see in a one-page default value is 9, and it should be greater than 0 and less than 20, 
    * statusId: When a listing is created, the status is given. Active, pending, and inactive.  
    * categoryId: With the help of Id, we can get to know which category a listing belongs to. 
    * userId: To know who is the user 
    * translate: Language

***Response payload***:.When we fetch City listings API, we receive the below listings.

 ```  
For example: 
{
    "status": "success",
    "data": [
        {
            "id": 2,
            "userId": 3,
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
## Create the listings of a city 
1. *`URL`* 
    /cities/:cityId/listings
2. *`Method`*
    POST
3. *`Authenticated`*

***Request Payload***: When we post a listing, we require the below data.\
```  
For example: 
{
    "userId": 4,
    "title": "Title",
    "place": "salzkotten",
    "description": "salzkotten",
    "categoryId": 1,
    "address": "Lbdscunwiedni",
    "email": "nidsnicn@example.com",
    "phone": "+4915783520250",
    "website": "www.eventkwfnikcns.com",
    "price": 350,
    "discountPrice": 330.5,
    "logo": "logo.link",
    "statusId": 1,
    "sourceId": 1,
    "longitude": 245.65,
    "latitude": 22.456,
    "villageId": 1,
    "startDate": "2015-04-02T14:30:45.000",
    "endDate": "2015-04-01T08:30:45.000"
}
```
***Response payload***:.When we post a listing, we receive the below status.
```  
For example: 
{
    "status": "success",
    "id": 23
}
```


## Get a particular listing of a city.
1. *`URL`* 
    /cities/:cityId/listings/:listingsId
2. *`Method`*
    GET

***Response payload***:.When we fetch a particular listing, we need to fetch by Id.

 ```  
For example: /listings/2
{
    "status": "success",
    "data": [
        {
            "id": 2,
            "userId": 3,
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


## Edit a particular listing of a city.
1. *`URL`* 
    /cities/:cityId/listings/:listingsId
2. *`Method`*
    PATCH
3. *`Authenticated`*

***Request Payload***: We make the required changes when we want to update a listing.
```  
For example, we are updating the title, place, and description here.
{
    "userId": 4,
    "title": "Pb_Title",
    "place": "Paderborn",
    "description": "Paderborn",
    "categoryId": 1,
    "address": "Lbdscunwiedni",
    "email": "nidsnicn@example.com",
    "phone": "+4915783520250",
    "website": "www.eventkwfnikcns.com",
    "price": 350,
    "discountPrice": 330.5,
    "logo": "logo.link",
    "statusId": 1,
    "sourceId": 1,
    "longitude": 245.65,
    "latitude": 22.456,
    "villageId": 1,
    "startDate": "2015-04-02T14:30:45.000",
    "endDate": "2015-04-01T08:30:45.000"
}
```
***Response payload***:When we successfully update a listing, we receive the below status.
```  
{
    "status": "success",
}
```

## Delete a particular listing of a city.
1. *`URL`* 
    /cities/:cityId/listings/:listingsId
2. *`Method`*
    DELETE
3. *`Authenticated`*

***Response payload***:When we successfully delete a listing, we receive the below status.
```  
{
    "status": "success",
}
```

## Get all the listings 
1. *`URL`* 
    /listings
2. *`Method`*
    GET
3. *`PARAMS`* 
    cityId, categoryId, subcategoryId, statusId, translate

    * cityId: With the help of Id, we can get to know which city a listing belongs to 
    * categoryId: With the help of Id, we can get to know which category a listing belongs to. 
    * subcategoryId: With the help of Id, we can get to know which subcategory a listing belongs to. 
    * statusId: When a listing is created, the status is given. Active, pending, and inactive.  
    * translate: Language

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