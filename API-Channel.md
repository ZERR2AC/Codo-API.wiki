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

#### jQuery example

```javascript
// Get Channels (GET http://localhost:8080/api/channel)

jQuery.ajax({
    url: "http://localhost:8080/api/channel",
    type: "GET",
    data: {
        "token": "3290ea5260335da58f5f221cd6302ace",
        "type": "1",
    },
    headers: {
        "Content-Type": "application/x-www-form-urlencoded; charset=utf-8",
    },
})
.done(function(data, textStatus, jqXHR) {
    console.log("HTTP Request Succeeded: " + jqXHR.status);
    console.log(data);
})
.fail(function(jqXHR, textStatus, errorThrown) {
    console.log("HTTP Request Failed");
})
.always(function() {
    /* ... */
});
```

#### return type

```json
{
  "channels": [
    {
      "id": 1,
      "type": 1,
      "name": "SDCS",
      "last_upate": "2016-11-30 02:03:34.0"
    },
    {
      "id": 77,
      "type": 1,
      "name": "Travel to Chongqin",
      "last_upate": "2016-11-28 00:00:00.0"
    },
    {
      "id": 70,
      "type": 1,
      "name": "HAHAHAH",
      "last_upate": "2016-11-27 05:23:46.0"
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

#### jQuery example

```javascript
// New Channel (POST http://localhost:8080/api/channel)

jQuery.ajax({
    url: "http://localhost:8080/api/channel?" + jQuery.param({
        "token": "3290ea5260335da58f5f221cd6302ace",
    }),
    type: "POST",
    headers: {
        "Content-Type": "application/x-www-form-urlencoded; charset=utf-8",
    },
    contentType: "application/x-www-form-urlencoded",
    data: {
        "name": "HAHAHAH",
    },
})
.done(function(data, textStatus, jqXHR) {
    console.log("HTTP Request Succeeded: " + jqXHR.status);
    console.log(data);
})
.fail(function(jqXHR, textStatus, errorThrown) {
    console.log("HTTP Request Failed");
})
.always(function() {
    /* ... */
});
```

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
        "id": 62,
        "type": 1,
        "last_upate": "2016-11-27 05:23:46"
    },
    "ret": 0,
    "msg": "ok"
}
```

## `/api/channel/{id}?token={token}`

### GET

return all users in the channel

*to be done*

### POST

join channel / exit channel

#### form url-encoded parameter

- action (0 for join and 1 for exit)

#### jQuery example

```javascript
// Join Channel (POST http://api.sysu.space/api/channel/81)

jQuery.ajax({
    url: "http://api.sysu.space/api/channel/81?" + jQuery.param({
        "token": "3290ea5260335da58f5f221cd6302ace",
    }),
    type: "POST",
    headers: {
        "Content-Type": "application/x-www-form-urlencoded; charset=utf-8",
    },
    contentType: "application/x-www-form-urlencoded",
    data: {
        "action": "0",
    },
})
.done(function(data, textStatus, jqXHR) {
    console.log("HTTP Request Succeeded: " + jqXHR.status);
    console.log(data);
})
.fail(function(jqXHR, textStatus, errorThrown) {
    console.log("HTTP Request Failed");
})
.always(function() {
    /* ... */
});
```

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
