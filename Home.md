#API

##Coordinator

|VERB|URL|BODY|RESPONSE|
|----|---|----|--------|
|POST | /register | {id: Number, url: String} | RESPONSE 200 or 400 |
|GET | /query | {id: Number, type: String, data:[QUERY]} | RESPONSE 200 or 400 |
|POST | /response | {id: Number, data: [RESPONSE]} | RESPONSE 200 or 400 |

##Module

|VERB|URL|BODY|RESPONSE|
|----|---|----|--------|
|POST | /query | {id: Number, type: String, data:[QUERY]} | RESPONSE 202 or 400 |

##Examples
```json
{

}
```