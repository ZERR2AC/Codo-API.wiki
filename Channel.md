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

#### return type

```json
{
    "channels": [
        {
            "id": 1,
            "type": 0,
            "name": "SDCS"
        },
        {
            "id": 10,
            "type": 0,
            "name": "SMIE"
        },
        {
            "id": 11,
            "type": 0,
            "name": "CC"
        },
        {
            "id": 12,
            "type": 0,
            "name": "WSN"
        },
        {
            "id": 13,
            "type": 0,
            "name": "Web"
        }
    ],
    "ret": 0,
    "msg": "ok."
}
```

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
