## Get all the citizen services
 `Response  to the user's message.`
1. *`URL`* 
    /citizenServices
2. *`Method`*
    GET
3. *`URL-PARAMS`*

    ***Required***: .\
    `For Example:`
``` 
{
    "status": "success",
    "data": [
        {
            "id": 2,
            "cityId": 2,
            "title": "Termine buchen",
            "image": "admin/CitizenService2.jpg",
            "link": "https://open-telekom-cloud.com/en"
        }
    ]
} 
```
    ***Response payload***:.\
      `For example: `
 ```
{
    "status": "success",
    "data": [
        {
            "id": 1,
            "cityId": 1,
            "title": "Digitale Verwaltung",
            "image": "admin/CitizenService1.jpg",
            "link": "https://vgem-fuchstal.de/vg-fuchstal/was-erledige-ich-wo/#online-antraege"
        },
        {
            "id": 2,
            "cityId": 2,
            "title": "Termine buchen",
            "image": "admin/CitizenService2.jpg",
            "link": "https://open-telekom-cloud.com/en"
        }
    ]
}
```