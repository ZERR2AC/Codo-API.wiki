This API need token otherwise it will return token invalid error.

```json
{
  "ret": 10,
  "msg": "token invalid."
}
```

## `/api/channel?token={token}`

### GET

return all channel

#### optional url parameter

- type: UNSUBSCRIBE = 0, CREATER = 1, SUBSCRIBE = 2

#### return type

```json
{
  "channels": [
    {
      "id": 1,
      "type": 2,
      "name": "SDCS"
    },
    {
      "id": 10,
      "type": 0,
      "name": "SMIE"
    },
    {
      "id": 11,
      "type": 1,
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

#### form url-encoded parameter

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

## `/api/channel/{id}?token={token}`

### GET

return all users in the channel

### POST

join channel / exit channel

#### form url-encoded parameter

- action (0 for join and 1 for exit)

#### return type

```json
{
  "ret": 20,
  "msg": "fail"
}
```

```json
{
  "ret": 0,
  "msg": "ok"
}
```
