#API

##Coordinator

|VERB|URL|BODY|RESPONSE|
|----|---|----|--------|
|POST | /register | {url: String} | |
|GET | /query | {QUERY} | |
|POST | /response | {code: Number, response: [String]} | |

##Module

|VERB|URL|BODY|RESPONSE|
|----|---|----|--------|
|POST | /query | {QUERY} | RESPONSE 202 or 400 |

##QUERY

{id: Number, type: String, subtype: String, data:[QUERY] or QUERY}