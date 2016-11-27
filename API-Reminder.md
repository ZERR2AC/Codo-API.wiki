This API need token otherwise it will return token invalid error.

```json
{
  "ret": 10,
  "msg": "token invalid."
}
```

## `/api/reminder?token={token}`

### GET

all reminders

### POST

new reminder

#### form url-encoded parameter

- title
- content
- due (yyyy-mm-dd hh:mm:ss)
- priority: LOW=0, MED=1, HIGH=2
- type: send in channel=0, personal=1
- channel_id (needed if type=0)

#### Python example

```python
# Install the Python Requests library:
# `pip install requests`

import requests


def send_request():
    # New Channel Reminder
    # POST http://localhost:8080/api/reminder

    try:
        response = requests.post(
            url="http://localhost:8080/api/reminder",
            params={
                "token": "3290ea5260335da58f5f221cd6302ace",
            },
            headers={
                "Content-Type": "application/x-www-form-urlencoded; charset=utf-8",
            },
            data={
                "channel_id": "1",
                "title": "AI Project",
                "content": "any problems @TA",
                "due": "2015-4-11 12:00:00",
                "priority": "3",
                "type": "0",
            },
        )
        print('Response HTTP Status Code: {status_code}'.format(
            status_code=response.status_code))
        print('Response HTTP Response Body: {content}'.format(
            content=response.content))
    except requests.exceptions.RequestException:
        print('HTTP Request failed')
```

#### return type

```json
{
  "reminder": {
    "channel_id": 1,
    "title": "Hi",
    "content": "nothing!",
    "due": "2015-4-11 12:00:00",
    "id": 14,
    "priority": 1,
    "type": 0,
    "creater_id": 16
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

### PUT

update information

### DELETE

delete reminder
