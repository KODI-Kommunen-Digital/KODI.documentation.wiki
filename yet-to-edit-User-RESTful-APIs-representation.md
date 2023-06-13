## Get the user details with the help of userId 
 `Response  to the user's GET request.`
1. *`URL`* 
    /users/:id
2. *`Method`*
    GET

***Response payload***:.When we fetch City listings API, we receive the below listings.

 ```  
For example: 
{
    "status": "success",
    "data": {
        "id": 7,
        "username": "ToCr",
        "firstname": "Tom",
        "lastname": "Cruise",
        "email": "tom.cruise@gmail.com",
        "phoneNumber": null,
        "image": null,
        "description": null,
        "website": null,
        "roleId": 1,
        "password": "Password",
        "emailVerified": 1,
        "socialMedia": "{}"
    }
}
```
## Post all the log in detail 
 `Response  to the user's POST request.`
1. *`URL`* 
    /users/login
2. *`Method`*
    POST
***Request Payload***: When we post the login details, we must send the username and password.
```  
For example: 
{
    "username": "user1",
    "password": "asdmnb12"
}
```
***Response payload***:.When we post login details, we receive the below status.
```  
For example: 
{
    "status": "success",
    "data": {
        "cityUsers": [
            {
                "cityId": 1,
                "cityUserId": 3
            },
            {
                "cityId": 2,
                "cityUserId": 3
            }
        ],
        "userId": 4,
        "accessToken": "Here is your access token",
        "refreshToken": "Here is your refresh token"
    }
}
```


## Get all listings of a particular user.
 `Response  to the user's GET request.`
1. *`URL`* 
    /users/:userId/listings
2. *`Method`*
    GET

***Response payload***:.When we fetch all listings of a particular user, we must fetch by Id.

 ```  
For example: /users/3/listings
{
    "status": "success",
    "data": [
        {
            "id": 23,
            "userId": 3,
            "title": "Listing2",
            "place": Paderborn,
            "description": "listing  desc",
            "media": null,
            "categoryId": 1,
            "subcategoryId": null,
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
            "startDate": "2015-04-02T10:30:45.000Z",
            "endDate": "2015-04-01T04:30:45.000Z",
            "createdAt": "2023-06-13T04:21:16.000Z",
            "cityId": 1
        }
    ]
}
```


## Patch a particular listing of a city.
 `Response  to the user's update request.`
1. *`URL`* 
    /listings/:listingsId
2. *`Method`*
    PATCH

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
 `Response  to the user's delete request.`
1. *`URL`* 
    /users/
2. *`Method`*
    DELETE

***Response payload***:When we successfully delete a listing, we receive the below status.
```  
{
    "status": "success",
}
```