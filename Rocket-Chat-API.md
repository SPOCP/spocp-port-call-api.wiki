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

# SEND FILES

##API 1 
## Endpoint
POST http://chat.blychain.net/api/v1/rooms.media/{ROOM_ID}

##HEADERS
X-Auth-Token: your_token
X-User-Id: your_userId 

## Content-Type
form-data


## Body
File:file-type
Msg:message

##API 2 
## Endpoint
POST http://chat.blychain.net/api/v1/rooms.mediaConfirm/{ROOM_ID}/{FILE_ID}

##HEADERS
X-Auth-Token: your_token
X-User-Id: your_userId 

## Content-Type
application/json

# CREATE A NEW CHANNEL

## Endpoint
POST http://chat.blychain.net/api/v1/channels.create

##HEADERS
X-Auth-Token: your_token
X-User-Id: your_userId 

## Content-Type
application/json

## Body
```json
{ 
   "name":"mychannelName",
   "members":[],
   "readOnly":false
}

#GET ALL CHANNEL

## Endpoint
GET http://chat.blychain.net/api/v1/channels.list

##HEADERS
X-Auth-Token: your_token
X-User-Id: your_userId 

# ADD USERS INTO THE CHANNEL

## Endpoint
POST http://chat.blychain.net/api/v1/channels.invite

##HEADERS
X-Auth-Token: your_token
X-User-Id: your_userId 

## Content-Type
application/json

## Body
```json
{
  "roomId": "CHANNEL_ID_FROM_channels.info",
  "userId": "USER_ID_TO_ADD"
}
//
# LOGIN USING OAUTH
## Endpoint
POST http://chat.blychain.net/api/v1/login

## Content-Type
application/json

## Body
```json
{
  "serviceName": "lspworld",
  "accessToken": "your_accesstoken",
  "expiresIn":300
}
##References
*https://developer.rocket.chat/apidocs/realtimeapi
*https://developer.rocket.chat/apidocs/login-with-username-and-password
*https://docs.rocket.chat/docs/deploy-rocketchat
*https://developer.rocket.chat/apidocs/register-user
*https://developer.rocket.chat/apidocs/create-user
*https://developer.rocket.chat/apidocs/upload-media-files-to-a-room
*https://developer.rocket.chat/apidocs/check-uploaded-file



