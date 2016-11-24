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
- name

#### return type

```json
{
    "ret":1,
    "msg":"channel name has benn used."
}
```

```json
{
    "channel": {
        "id": "9",
        "name": "SDCS",
        "type": "1"
    },
    "ret": 0,
    "msg": "ok"
}
```

## `/api/channel/{id}`

### GET

return all users in the channel

### POST

join channel / exit channel
