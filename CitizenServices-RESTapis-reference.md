## Get all the citizen services
 `Response  to the user's message.`
1. *`URL`* 
    /citizenServices
2. *`Method`*
    GET

    ***Response payload***: Payload Response for the  chatmessage sent by the user.\
      `For example: `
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
## List all entities
 `Name and Columns for dialogflow .`
1. *`URL`* 
    /addentities
2. *`Method`*
    POST
3. *`URL PARAMS`*

    ***Required***:  entity update request.\
    `For Example: During upload dataset in case user wants to update the entity`

    ***Request Payload***: Payload for the message sent.
      `For Example : metadata: {dsDesc: "flare", dsName: "flare", filesMd: [{colCount: 2, displayName: "flare_1.csv",…}]}`
      `fileColMd: [{colAttr: "id", colDesc: "id", colIndex: 1, colName: "id", colType: "string", isUnique: true},…]`
      The entity name colName in fileColMd was changed from `"id"` to `"FLARECOL1"`.
      `fileColMd: [{colAttr: "id", colDesc: "id", colIndex: 1, colName: "FLARECOL1", colType: "string", isUnique: true},…]`

    ***Response payload***: Payload Response for the  chatmessage sent by the user.\
      `For example: {"message": "Successfully uploaded dataset"}`


## Dataset exist ?
 `To check if a dataset exist or not.`
1. *`URL`* 
    /datasetexist
2. *`Method`*
    GET
3. *`URL PARAMS`*

    ***Required***:  Dataset name.\
    `For Example: Covid19`

    ***Request Payload***: Payload for the message sent.
      ` For Example: {"dsDesc": "","dsName": "covid19","filesMd": [],"fileDesc": "","fileName": "flare_1.csv","rowCount": 252}`

    ***Response payload***: Payload Response for the  chatmessage sent by the user.\
      `For Example: {"message": "dataset 