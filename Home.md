#API

##Coordinator

POST /register {url: String}
POST /query {QUERY}
POST /response {code: Number, response: [String]}

##Module

POST /query {QUERY} RESPONSE 202 or 400

##QUERY

{type: String, subtype: String, query:[QUERY] or QUERY}