#API

##Coordinator

|VERB|URL|RESPONSE|
|----|---|--------|
|POST | /register | {url: String} | |
|POST | /query | {QUERY} | |
|POST | /response | {code: Number, response: [String]} | |

##Module

|VERB|URL|RESPONSE|
|----|---|--------|
|POST | /query | {QUERY} | RESPONSE 202 or 400 |

##QUERY

{type: String, subtype: String, data:[QUERY] or QUERY}