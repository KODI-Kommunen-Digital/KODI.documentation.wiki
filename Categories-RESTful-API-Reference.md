## List all categories

1. *`URL`* 
    /categories
2. *`Method`*
    GET

    ***Response payload***: Fetches all the categories.\
     For example: 
      ```
    {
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
               }
   ]}
      ```

## List all subcategories
1. *`URL`* 
    /categories/:categoryId/subcategories
2. *`Method`*
    GET

    ***Response payload***:Fetches all the subcategories of a `categoryId`.\
      For example: 
      ```
      {
       "status": "success",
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
               }
       ]}
     ```