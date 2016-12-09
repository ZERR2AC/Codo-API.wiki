Welcome to the Codo-API wiki!

## About Codo

Please visit [README](https://github.com/ZERR2AC/README)

## Introduction

所有 API 无论成功与否，均返回 JSON 格式以及 200 OK 的响应码，至少会包含 `ret` 返回值告知事件情况和 `msg` 详细描述。

对于 token 有效的请求，每次响应都会附带当前用户状态，例如下面的例子。

```json
{
  "ret": 0,
  "msg": "ok.",
  "user": {
    "id": 63,
    "expiry_time": 10,
    "username": "terry",
    "token": "e691b41e76d76c1a98bb963ff63659"
  }
}
```