## `/api/channel`

This API need token otherwise it will return token invalid error.

```json
{
  "ret": 10,
  "msg": "token invalid."
}
```

### GET

return all channel

#### parameter

- token

### POST

new channel

#### parameter

- token
- channel name


## `/api/channel/{id}`

### GET

return all users in the channel

### POST

join channel / exit channel
