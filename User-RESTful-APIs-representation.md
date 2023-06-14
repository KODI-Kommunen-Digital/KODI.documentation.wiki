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
## Post all the details for user registration.
 `Response  to the user's POST request.`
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


## Patch a particular user's details.
 `Response  to the user's update request.`
1. *`URL`* 
    /users/:userId
2. *`Method`*
    PATCH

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
 `Response  to the user's delete request.`
1. *`URL`* 
    /users/:id
2. *`Method`*
    DELETE

***Response payload***:When we successfully delete a user, we receive the below status.
```  
{
    "status": "success",
}
```

## Post send a verification email. 
 `Response  to the user's POST request.`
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

## Post verify email. 
 `Response  to the user's POST request.`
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
## Post verify email. 
 `Response  to the user's POST request.`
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
## Post forgot password. 
 `Response  to the user's POST request.`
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
## Post Reset password. 
 `Response  to the user's POST request.`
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
## Post image upload. 
 `Response  to the user's POST request.`
1. *`URL`* 
    /users/:userId/imageUpload
2. *`Method`*
    POST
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

## Post logout. 
 `Response  to the user's POST request.`
1. *`URL`* 
    /users/:userId/logout
2. *`Method`*
    POST
***Request Payload***: We post the userId, the language by default is German, and the generated token.
```  
For example: /users/1/logout
{
    "userId": 1,
    "language": "de",
    "token": "your_token"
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
 `Response  to the user's Get request.`
1. *`URL`* 
    /users/
2. *`Method`*
    Get

***Response payload***:.We fetch all the users.

```  
For example: 

{
    "status": "success",
}
```
