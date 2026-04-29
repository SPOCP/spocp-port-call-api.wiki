# SEND MESSAGE

## Endpoint
POST http://chat.blychain.net/api/v1/chat.sendMessage

##HEADERS
X-Auth-Token: your_token
X-User-Id: your_userId 

## Content-Type
application/json

## Body
```json
{ 
"message": { 
 	"rid": "roomId_here", 
        "msg": "your message here" 
           } 
}
