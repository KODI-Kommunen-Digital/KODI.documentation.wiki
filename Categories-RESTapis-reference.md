## List all categories

 `To fetch categories`
1. *`URL`* 
    /categories
2. *`Method`*
    GET
3. *`URL PARAMS`*

    ***Required***:  Message - chat message from the user.\
    `For Example: load covid19 dataset `

    ***Request Payload***: Payload for the message sent.\
      `For Example : {activeDS: "" activeTable: "" activeTableData: null key: 0.34837326682125935 message: "load  covid19 dataset"}` 
      `{renderSuggestion: false sender: "user" senderName: "user" suggestionParams: null temporaryData: false timestamp: 1621592279208}`

    ***Response payload***: Payload Response for the  chatmessage sent by the user.\
      `For example: { "dsData": [{"data": [] }], "activeTable": "", "label": "covid19", "activeDS": ""}`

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
      `For example: {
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
    ]
}}`

