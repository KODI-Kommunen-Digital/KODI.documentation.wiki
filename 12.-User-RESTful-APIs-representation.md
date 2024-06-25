## Get the user details with the help of userId 
1. *`URL`* 
    /users/:id
2. *`Method`*
    GET
3. *PARAMS*
    userId, cityUser, cityId

  * userId: To know who is the user
  * cityUser: Boolean, If the user is a city user or not?
  * cityId: With the help of Id, we can get to know which city a user belongs to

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
        "image": null,
        "website": null,
        "socialMedia": "{}"
    }
}
```
## Log in 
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
## Create a user registration.
1. *`URL`* 
    /users/register
2. *`Method`*
    POST

***Request Payload***: When we post the registration details, we must send the username, email, firstname, lastname, and password. Note that by default, the role would be 3, whose role is content writing. 
```  
For example: 
{
    "username": "my_username",
    "role": "3",
    "email": "myemailaddress_1601@gmail.com",
    "firstname": "Myfirstname",
    "lastname": "MyLastname",
    "password": "laila@123"
}
```
***Response payload***:.When we post details for registration, we receive the below status.
```  
For example: 
{
    "status": "success",
    "id": 10
}
```


## Edit a particular user's details.
1. *`URL`* 
    /users/:userId
2. *`Method`*
    PATCH
3. *`PARAMS`*
    categoryId, subcategoryId, statusId
4. *`Authenticated`*

  * categoryId: With the help of Id, we can get to know which category a listing belongs to.
  * subcategoryId: With the help of Id, we can get to know which subcategory a listing belongs to.
  * statusId: When a listing is created, the status is given. Active, pending, and inactive.

***Request Payload***: We make the required changes when we want to update a listing.
```  
For example, we are updating the Email-ID and phone number here.
{
    "id": 7,
    "username": "ToCr",
    "firstname": "Tom",
    "lastname": "Cruise",
    "email": "tomcruise223@gmail.com",
    "phoneNumber": +4916262322534,
    "image": null,
    "description": null,
    "website": null,
    "roleId": 1,
    "password": "Password",
    "emailVerified": 1,
    "socialMedia": "{}"
}
```
***Response payload***:When we successfully update a user's details, we receive the below status.
```  
{
    "status": "success",
}
```

## Delete a particular user.
1. *`URL`* 
    /users/:id
2. *`Method`*
    DELETE
3. *`PARAMS`*
    userId
4. *`Authenticated`*

  * userId: To know who is the user 

***Response payload***:When we successfully delete a user, we receive the below status.
```  
{
    "status": "success",
}
```

## Send a verification email. 
1. *`URL`* 
    /users/sendVerificationEmail
2. *`Method`*
    POST

***Request Payload***: We enter the email address.
```  
For example: 
{
    "email": "youremail@gmail.com",
    "language": "de"
}
```
***Response payload***:.When we post the details, we receive the below status with a message.
```  
For example: 
{
    "status": "success",
    "Message": "Email sent"
}
```

## Verify email. 
1. *`URL`* 
    /users/verifyEmail
2. *`Method`*
    POST

***Request Payload***: We post the userId, the language by default is German, and the generated token.
```  
For example: 
{
    "userId": 1,
    "language": "de",
    "token": "your token"
/users/forgotPassword
}
```
***Response payload***:.When we post the details, we receive the below status with a message.
```  
For example: 
{
    "status": "success",
    "Message": "Email verified"
}
```

## Forgot password. 
1. *`URL`* 
    /users/forgotPassword
2. *`Method`*
    POST

***Request Payload***: We post the username.
```  
For example: 
{
    "username": "your_username"
}
```
***Response payload***:.When we post the details, we receive the below status.
```  
For example: 
{
    "status": "success",
}
```
## Reset password. 
1. *`URL`* 
    /users/resetPassword
2. *`Method`*
    POST

***Request Payload***: We post the userId, the language by default is German, the generated token, and the password.
```  
For example: 
{
    "userId": 2,
    "language": "de",
    "token": "your_token",
    "password": "zxcv@0987"

}
```
***Response payload***:.When we post the details, we receive the below status.
```  
For example: 
{
    "status": "success",
}
```
## Image upload. 
 `Response  to the user's POST request.`
1. *`URL`* 
    /users/:userId/imageUpload
2. *`Method`*
    POST
3. *`Authenticated`*

***Request Payload***: We upload the image.
```  
For example: /users/1/imageUpload
{
    "image": "image.name"
}
```
***Response payload***:.When we post the details, we receive the below status.
```  
For example: 
{
    "status": "success",
    "message": "Image uploaded"
}
```

## logout. 
1. *`URL`* 
    /users/:userId/logout
2. *`Method`*
    POST
3. *`Authenticated`*

***Request Payload***: We post the userId, the language by default is German, and the generated token.
```  
For example: /users/1/logout
{
    "userId": 1,
    "language": "de",
    "refresh_token": "your_refresh_token"
}
```
***Response payload***:.When we post the details, we receive the below status.
```  
For example: 
{
    "status": "success",
}
```
## Get all users. 
1. *`URL`* 
    /users/
2. *`Method`*
    Get
3. *`PARAMS`*
   ids
4. *`Authenticated`*

  * ids: list of userIds separated by commas, for example : {1,2}

***Response payload***:.We fetch all the users.

```  
For example: 

{
    "status": "success",
            [
                "id": 2,
                "username": "ToCr",
                "socialMedia"="{}",
                "email":"tom.cruise@gmail.com",
                "website":null,
                "image":null,
                "firstname":"Tom",
                "lastname":"Cruise",
            ],
            [
                "id": 1,
                "username": "UsOne,
                "socialMedia":"{}",
                "email":"userone@gmail.com",
                "website": null,
                "image": null,
                "firstname": "user",
                "lastname": "one",
            ]
}
```
