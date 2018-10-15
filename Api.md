## GET /games

### Response

```json
[
  {
    "name": "GameName",
    "uid": 1000,
    "gid": 1000,
    "cwd": "path/to/work/dir",
    "vars": [
      {
        "name": "a_variable",
        "label": "MyVariable",
        "default": "world"
      }
    ],
    "command": [
      "echo",
      "Hello $var_a_variable
    ]
  },
  ...
]
```

## GET /games/:name

### Response
```json
{
  "name": "GameName",
  "uid": 1000,
  "gid": 1000,
  "cwd": "path/to/work/dir",
  "vars": [
    {
      "name": "a_variable",
      "label": "MyVariable",
      "default": "world"
    }
  ],
  "command": [
    "echo",
    "Hello $var_a_variable
  ]
}
```

## Post /servers

### Request

```json
{
  "nickname": "MyGameServer",
  "game": "GameName",
  "vars": {
    "a_variable": "friend"
  }
}
```

### Response

```json
{
  "pid": #pid,
  "command": "echo Hello friend"
}
```
Where `#pid` is the PID of the process.