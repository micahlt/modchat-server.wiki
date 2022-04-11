## `GET /api/messages/:room/:id`

Gets a single message.

| Field | Type  | Value |
|-------|-------|-------|
| room  | param | name of room |
| id    | param | ID of message |

Returns a JSON object.

```json
{
  "username": String,
  "message": String,
  "profile_picture": String,
  "time": DateString,
  "id": Number,
  "room": String
}
```

## `GET /api/messages/:room/?first=x&last=z`

Gets a message log from a starting ID to an end ID.

| Field | Type  | Value |
|-------|-------|-------|
| first  | param | first message id |
| last    | param | last message id |

Returns a JSON object.

```json
[{
  "username": String,
  "message": String,
  "profile_picture": String,
  "time": DateString,
  "id": Number,
  "room": String
},
{
  "username": String,
  "message": String,
  "profile_picture": String,
  "time": DateString,
  "id": Number,
  "room": String
}]
```

## `GET /api/session/isBanned/:username`

Checks if a user is banned.

| Field | Type  | Value |
|-------|-------|-------|
| username  | param | name of user who may or may not be banned

Returns a JSON object.

```json
{
  "banned": boolean
}
```

## `GET /api/session/isMod/:username`

Checks if a user is banned.

| Field | Type  | Value |
|-------|-------|-------|
| username  | param | name of user who may or may not be mod

Returns a boolean.

```true```
```false```

## `GET /api/reported`

Returns which messages have been reported.

Nothing needs to be sent besides a GET request.

Returns a JSON object with all reported messages.

```json
[{
  "username": String,
  "message": String,
  "profile_picture": String,
  "time": DateString,
  "id": Number,
  "room": String
},
{
  "username": String,
  "message": String,
  "profile_picture": String,
  "time": DateString,
  "id": Number,
  "room": String
}
{
  "username": String,
  "message": String,
  "profile_picture": String,
  "time": DateString,
  "id": Number,
  "room": String
}]
```

## `POST /api/messages/delete/`

Deletes all traces of a message.

| Field | Type  | Value |
|-------|-------|-------|
| username  | body | name of moderator
| room  | body | name of room
| id  | body | ID of message
| access_token  | body | authentication token for moderator


Returns a status.

```
200: Success
401: Unauthorized
400: Bad Request
```

## `POST /api/session/revoke/`

Logout a user from every device, tab, and browser.

| Field | Type  | Value |
|-------|-------|-------|
| myUsername  | body | name of moderator
| username  | body | name of user who is getting logged out
| access_token  | body | authentication token for moderator


Returns a status.

```
200: Success
401: Unauthorized
400: Bad Request
```

## `POST /api/session/ban/`

Bans a user, making that user unable to login.

| Field | Type  | Value |
|-------|-------|-------|
| myUsername  | body | name of moderator
| username  | body | name of user who is getting logged out
| access_token  | body | authentication token for moderator
| time  | body | how long until a user is automatically unbanned using ```Date.now()```
| reason  | body | why the user is being banned

Returns a status.

```
200: Success
401: Unauthorized
400: Bad Request
```

## `POST /api/session/unban/`

Unban a user, allowing them to login after being banned.

| Field | Type  | Value |
|-------|-------|-------|
| myUsername  | body | name of moderator
| username  | body | name of user who is getting logged out
| access_token  | body | authentication token for moderator

Returns a status.

```
200: Success
401: Unauthorized
400: Bad Request
```

## `POST /api/session/mute/`

Mute a user, making a user unable to type a message for a period of time. Can also unmute a user.

| Field | Type  | Value |
|-------|-------|-------|
| myUsername  | body | name of moderator
| username  | body | name of user who is getting logged out
| access_token  | body | authentication token for moderator
| timeStamp  | body | how long a user should be muted using ```new Date(Date.now() + number of ms to be muted for)```, -50 for unmute

Returns a status.

```
200: Success
401: Unauthorized
400: Bad Request
```

## `POST /api/session/ban/`

Bans a user, making that user unable to login.

| Field | Type  | Value |
|-------|-------|-------|
| myUsername  | body | name of moderator
| username  | body | name of user who is getting logged out
| access_token  | body | authentication token for moderator
| time  | body | how long a user should be banned using ```Date.now()```
| reason  | body | why the user is being banned

Returns a status.

```
200: Success
401: Unauthorized
400: Bad Request
```

## `POST /api/messages/report/`

Report a message which makes a message show up in the Modpanel. You can also disregard a reported message. 

| Field | Type  | Value |
|-------|-------|-------|
| myUsername  | body | name of moderator
| username  | body | name of user who is getting logged out
| access_token  | body | authentication token for moderator
| room  | body | name of room
| id  | body | id of message
| type  | body | boolean, is message going to be reported or disregarded? (true/false)

Returns a status.

```
200: Success
401: Unauthorized
400: Bad Request
```