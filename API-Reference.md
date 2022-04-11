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