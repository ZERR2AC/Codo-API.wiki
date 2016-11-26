## `/api/user/register`

### POST

For user register.

#### form url-encoded parameter

- username
- password

#### return type

```json
{
  "ret": 0,
  "msg": "ok."
}
```

```json
{
  "ret": 1,
  "msg": "username has benn used."
}
```

## `/api/user/login`

### POST

For user login.

#### form url-encoded parameter

- username
- password

#### return type

```json
{
  "ret": 0,
  "msg": "ok.",
  "user_id": 1,
  "token": "21ae262d74c3e0b2294799eaeff8cf77"
}
```

```json
{
  "ret": 2,
  "msg": "username and password missmatch."
}
```

## `/api/user`

### GET

TBD.

### POST

Update personal information.

TBD.
