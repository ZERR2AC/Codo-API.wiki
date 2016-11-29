This API need token otherwise it will return token invalid error.

```json
{
  "ret": 10,
  "msg": "token invalid."
}
```

## `/api/reminder?token={token}`

### GET

user's reminders

#### Python example

```python
# Install the Python Requests library:
# `pip install requests`

import requests


def send_request():
    # Get Reminders
    # GET http://localhost:8080/api/reminder

    try:
        response = requests.get(
            url="http://localhost:8080/api/reminder",
            params={
                "token": "3290ea5260335da58f5f221cd6302ace",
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
  "reminders": [
    {
      "channel_id": 1,
      "title": "WSN Pre",
      "content": "Google it!",
      "due": "2015-04-11",
      "remark": "I have a dream.",
      "id": 0,
      "priority": 1,
      "type": 0,
      "creater_id": 16,
      "state": 0
    },
    {
      "title": "CC Lab",
      "content": "Buy a router.",
      "due": "2015-04-11",
      "id": 39,
      "priority": 1,
      "type": 1,
      "creater_id": 16,
      "state": 0
    },
    {
      "title": "Web Lab",
      "content": "Visit w3schools.",
      "due": "2015-04-11",
      "id": 40,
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

#### Python example

```python
# Install the Python Requests library:
# `pip install requests`

import requests


def send_request():
    # Edit Personal Reminder
    # POST http://localhost:8080/api/reminder/19

    try:
        response = requests.post(
            url="http://localhost:8080/api/reminder/19",
            params={
                "token": "3290ea5260335da58f5f221cd6302ace",
            },
            headers={
                "Content-Type": "application/x-www-form-urlencoded; charset=utf-8",
            },
            data={
                "remark": "remark ohyeee!",
                "state": "1",
                "title": "Nihao!",
                "content": "MieMieMie",
                "due": "2015-4-12 12:00:00",
                "priority": "3",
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

*to be done*
