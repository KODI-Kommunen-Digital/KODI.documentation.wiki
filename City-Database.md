# RESTful API Reference

## Cities
 `Get all the cities list`
1. *`URL`* 
    /cities
2. *`Method`*
    GET

    ***Response payload***: Payload Response will return all the city names, Ids, and images.\
    For example:
      ```
      {  
       "status": "success", 
       "data": [{
              "id": 1,
              "name": "City 1"
              "image": "image_name.jpg"}
               ]}
        }
       ```

