## Get all the citizen services
 `Response  to the user's message.`
1. *`URL`* 
    /citizenServices
2. *`Method`*
    GET
3. *`URL-PARAMS`*

    ***Required***: We need to add `cityID` /citizenServices?:cityId.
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
***Response payload***:.Citizen Services are going digital, making it easy to book appointments and apply for driver's licenses from anywhere and anytime. When we fetch citizenServices API, we receive citizenServicesId, cityId, title, image, and link.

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