## List all categories

 `To fetch categories`
1. *`URL`* 
    /categories
2. *`Method`*
    GET
3. *`URL PARAMS`*

    ***Response payload***: Payload Response for the  chatmessage sent by the user.\
     For example: 
      ```{
    "status": "success",
    "data": [
        {
            "id": 1,
            "name": "News",
            "noOfSubcategories": 8
        },
        {
            "id": 2,
            "name": "Road works / Traffic",
            "noOfSubcategories": 0
        }]}
      ```

## List all subcategories
 `To fetch the list of all categories .`
1. *`URL`* 
    /categories/:id/subcategories
2. *`Method`*
    GET
3. *`URL PARAMS`*

    ***Required***:  Category Id.\
    `For Example: /categories/1/subcategories`

    ***Response payload***: Payload Response for the  chatmessage sent by the user.\
      For example: 
       ``` 
           { "status": "success",
             "data": [
                   {
                    "id": 1,
                    "name": "Newsflash",
                    "categoryId": 1
                   },
                  {
                   "id": 2,
                   "name": "Alerts",
                   "categoryId": 1
                  }]
          }} 
        ```
       

