# Chat API Documentation

---

##  Send Message

This API endpoint sends messages to channels and direct conversations.

**Endpoint**
```
POST http://chat.blychain.net/api/v1/chat.sendMessage
```

**Headers**
```
X-Auth-Token: your_token
X-User-Id: your_userId
Content-Type: application/json
```

**Body**
```json
{
  "message": {
    "rid": "roomId_here",
    "msg": "your message here"
  }
}
```

---

##  Send Files

This feature uses two API endpoints. The first uploads a file, and the second confirms and sends the file to a specific room.

### API 1 — Upload File

**Endpoint**
```
POST http://chat.blychain.net/api/v1/rooms.media/{ROOM_ID}
```

**Headers**
```
X-Auth-Token: your_token
X-User-Id: your_userId
Content-Type: form-data
```

**Body**
```
File: file-type
Msg: message
```

---

### API 2 — Confirm Upload

**Endpoint**
```
POST http://chat.blychain.net/api/v1/rooms.mediaConfirm/{ROOM_ID}/{FILE_ID}
```

**Headers**
```
X-Auth-Token: your_token
X-User-Id: your_userId
Content-Type: application/json
```

---

##  Create a New Channel

This API endpoint creates a new channel and optionally adds multiple users.

**Endpoint**
```
POST http://chat.blychain.net/api/v1/channels.create
```

**Headers**
```
X-Auth-Token: your_token
X-User-Id: your_userId
Content-Type: application/json
```

**Body**
```json
{
  "name": "mychannelName",
  "members": [],
  "readOnly": false
}
```

---

##  Get All Channels

This API endpoint retrieves all channels that the user has joined or created.

**Endpoint**
```
GET http://chat.blychain.net/api/v1/channels.list
```

**Headers**
```
X-Auth-Token: your_token
X-User-Id: your_userId
```

---

##  Add User to Channel

This API endpoint adds a user to an existing channel.

**Endpoint**
```
POST http://chat.blychain.net/api/v1/channels.invite
```

**Headers**
```
X-Auth-Token: your_token
X-User-Id: your_userId
Content-Type: application/json
```

**Body**
```json
{
  "roomId": "CHANNEL_ID",
  "userId": "USER_ID_TO_ADD"
}
```

---

##  Login using OAuth

This API endpoint authenticates a user using LSP OAuth and returns authentication credentials.

**Endpoint**
```
POST http://chat.blychain.net/api/v1/login
```

**Headers**
```
Content-Type: application/json
```

**Body**
```json
{
  "serviceName": "lspworld",
  "accessToken": "your_accesstoken",
  "expiresIn": 300
}
```
##  Add user into rocket chat 
This API endpoint adds a user to an rocket chat using admin previliages

**Endpoint**
```
POST http://chat.blychain.net/api/v1/users.create
```

**Headers**
```
X-Auth-Token: adminAccount_token
X-User-Id: adminAccount_userId
Content-Type: application/json
```

**Body**
```json
{
  "name": "Jane Doe",
  "username": "janedoe",
  "email": "janedoe@gmail.com",
  "password": "janedoe",
  "roles": ["user"],
  "active": true,
  "verified": true
}
```
##  Get username from rocket chat

This API endpoint get the rocketchat username for the specific user

**Endpoint**
```
GET http://chat.blychain.net/api/v1/me
```

**Headers**
```
X-Auth-Token: your_token
X-User-Id: your_userId
Content-Type: application/json
```
##  Check whether user is already present or not in the rocket chat

This API endpoint checks whether the user is already present or not in the rocket chat.

**Endpoint**
```
GET http://chat.blychain.net/api/v1/users.info?username=USERNAME
```

**Headers**
```
X-Auth-Token: admin_token
X-User-Id: admin_userId
Content-Type: application/json
```


---

##  References
- [Realtime API](https://developer.rocket.chat/apidocs/realtimeapi)
- [Login with Username and Password](https://developer.rocket.chat/apidocs/login-with-username-and-password)
- [Deploy Rocket.Chat](https://docs.rocket.chat/docs/deploy-rocketchat)
- [Register User](https://developer.rocket.chat/apidocs/register-user)
- [Create User](https://developer.rocket.chat/apidocs/create-user)
- [Upload Media Files](https://developer.rocket.chat/apidocs/upload-media-files-to-a-room)
- [Check Uploaded File](https://developer.rocket.chat/apidocs/check-uploaded-file)
- [Authentication](https://developer.rocket.chat/apidocs/authentication-api)
- [Check user is created](https://developer.rocket.chat/apidocs/get-users-info)