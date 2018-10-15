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
