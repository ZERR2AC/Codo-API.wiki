This API need token otherwise it will return token invalid error.

```json
{
  "ret": 10,
  "msg": "token invalid."
}
```

## `/api/reminder?token={token}`

### GET

user's reminders sorted by last update

#### jQuery example

```javascript
// Get Reminders (GET http://localhost:8080/api/reminder)

jQuery.ajax({
    url: "http://localhost:8080/api/reminder",
    type: "GET",
    data: {
        "token": "3290ea5260335da58f5f221cd6302ace",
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
  "reminders": [
    {
      "channel": {
        "id": 1,
        "type": 1,
        "name": "SDCS",
        "last_upate": "2016-11-30 02:03:34.0"
      },
      "title": "AI Project",
      "content": "any problems @TA",
      "due": "2015-04-11 12:00:00.0",
      "remark": "",
      "last_update": "2016-11-30 12:06:05.0",
      "id": 34,
      "priority": 3,
      "type": 0,
      "creater_id": 16,
      "state": 0
    },
    {
      "channel": {
        "id": 1,
        "type": 1,
        "name": "SDCS",
        "last_upate": "2016-11-30 02:03:34.0"
      },
      "title": "WSN Pre",
      "content": "Google it!",
      "due": "2015-04-11 00:00:00.0",
      "remark": "I have a dream.",
      "last_update": "2012-12-12 00:00:00.0",
      "id": 16,
      "priority": 1,
      "type": 0,
      "creater_id": 16,
      "state": 0
    },
    {
      "title": "CC Lab",
      "content": "Buy a router.",
      "due": "2015-04-11 00:00:00.0",
      "remark": "",
      "last_update": "2012-12-12 00:00:00.0",
      "id": 17,
      "priority": 1,
      "type": 1,
      "creater_id": 16,
      "state": 0
    },
    {
      "title": "Web Lab",
      "content": "Visit w3schools.",
      "due": "2015-04-11 00:00:00.0",
      "remark": "",
      "last_update": "2012-12-12 00:00:00.0",
      "id": 18,
      "priority": 1,
      "type": 1,
      "creater_id": 16,
      "state": 0
    }
  ],
  "ret": 0,
  "msg": "OK."
}
```

### POST

new reminder

#### form url-encoded parameter

- title
- content (optional)
- due (yyyy-mm-dd hh:mm:ss, optional)
- priority: LOW=0, MED=1, HIGH=2
- type: send in channel=0, personal=1
- channel_id (needed if type=0)

#### jQuery example

```javascript
// New Channel Reminder (POST http://api.sysu.space/api/reminder)

jQuery.ajax({
    url: "http://api.sysu.space/api/reminder?" + jQuery.param({
        "token": "3290ea5260335da58f5f221cd6302ace",
    }),
    type: "POST",
    headers: {
        "Content-Type": "application/x-www-form-urlencoded; charset=utf-8",
    },
    contentType: "application/x-www-form-urlencoded",
    data: {
        "channel_id": "1",
        "title": "AI Project",
        "content": "any problems @TA",
        "due": "2015-4-11 12:00:00",
        "priority": "3",
        "type": "0",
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

```javascript
// New Personal Reminder (POST http://localhost:8080/api/reminder)

jQuery.ajax({
    url: "http://localhost:8080/api/reminder?" + jQuery.param({
        "token": "3290ea5260335da58f5f221cd6302ace",
    }),
    type: "POST",
    headers: {
        "Content-Type": "application/x-www-form-urlencoded; charset=utf-8",
    },
    contentType: "application/x-www-form-urlencoded",
    data: {
        "title": "Test Miao233",
        "due": "2015-4-11 12:00:00",
        "priority": "1",
        "type": "1",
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
  "reminder": {
    "channel": {
      "id": 1,
      "type": 1,
      "name": "SDCS",
      "last_upate": "2016-11-27 12:23:32.0"
    },
    "title": "AI Project",
    "content": "any problems @TA",
    "due": "2015-4-11 12:00:00",
    "id": 25,
    "priority": 3,
    "type": 0,
    "creater_id": 16,
    "state": 0
  },
  "ret": 0,
  "msg": "ok."
}
```

```json
{
  "reminder": {
    "title": "Test Miao233",
    "content": "",
    "due": "2015-4-11 12:00:00",
    "id": 39,
    "priority": 1,
    "type": 1,
    "creater_id": 16,
    "state": 0
  },
  "ret": 0,
  "msg": "ok."
}
```

```json
{
  "ret": -1,
  "msg": "channel id error."
}
```

```json
{
  "ret": 3,
  "msg": "parameter can not be empty."
}
```

## `/api/reminder/{id}?token={token}`

### GET

reminder information

*to be done*

### POST

update reminder

#### form url-encoded parameter

- title (optional)
- content (optional)
- due (yyyy-mm-dd hh:mm:ss) (optional)
- priority: LOW=0, MED=1, HIGH=2 (optional)
- remark (optional)
- state: UNDO=0, COMPLETED=1 (optional)

**If you are a creator of a public reminder, you can edit title, content, due and priority. Otherwise you can edit remark and state.**

**If you are a creator of a private reminder, you can edit all field of your reminder.**

**Any editing of a reminder will update its and its channel's `last_update` field.**

#### jQuery example

```javascript
// Edit Personal Reminder (POST http://localhost:8080/api/reminder/33)

jQuery.ajax({
    url: "http://localhost:8080/api/reminder/33?" + jQuery.param({
        "token": "3290ea5260335da58f5f221cd6302ace",
    }),
    type: "POST",
    headers: {
        "Content-Type": "application/x-www-form-urlencoded; charset=utf-8",
    },
    contentType: "application/x-www-form-urlencoded",
    data: {
        "remark": "remark oh!yeee!",
        "state": "0",
        "title": "Nihao!2",
        "content": "MieMieMie2",
        "due": "2016-4-12 12:00:00",
        "priority": "1",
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

```javascript
// Edit Channel Reminder (POST http://localhost:8080/api/reminder/14)

jQuery.ajax({
    url: "http://localhost:8080/api/reminder/14?" + jQuery.param({
        "token": "3290ea5260335da58f5f221cd6302ace",
    }),
    type: "POST",
    headers: {
        "Content-Type": "application/x-www-form-urlencoded; charset=utf-8",
    },
    contentType: "application/x-www-form-urlencoded",
    data: {
        "title": "Nihao!!",
        "content": "MieMieMie233",
        "due": "2019-4-12 12:00:00",
        "priority": "3",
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
  "ret": 0,
  "msg": "OK."
}
```

```json
{
  "ret": -1,
  "msg": "reminder not found."
}
```

```json
{
  "ret": 20,
  "msg": "action fail, mostly parameter error."
}
```

```json
{
  "ret": 11,
  "msg": "permission deny."
}
```

### DELETE

delete reminder

#### jQuery example

```javascript
// Delete Reminder (DELETE http://localhost:8080/api/reminder/33)

jQuery.ajax({
    url: "http://localhost:8080/api/reminder/33?" + jQuery.param({
        "token": "3290ea5260335da58f5f221cd6302ace",
    }),
    type: "DELETE",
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
  "ret": 0,
  "msg": "OK."
}
```

```json
{
  "ret": 20,
  "msg": "action fail."
}
```

```json
{
  "ret": 11,
  "msg": "permission deny."
}
```
