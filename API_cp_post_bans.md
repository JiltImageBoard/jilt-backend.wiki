#### Resource URL
`POST /control-panel/bans`

#### Description
  Adds ban by `ip` / `ip_range` / `subnetwork` / `session` / `name` / `tripcode` / `message` / `image` / `country`. Need at least one of this options.

#### Resource information:  
  Requires authentication: yes  
  Response formats: `JSON`


#### Post parameters
| type     | required | name                 | description      
|----------|----------|----------------------|-------------
| `string` | yes      | type                 | Type of ban. Value can be `board`, `thread` or `chat`.
| `string` | no       | ip                   | Ip adress
| `string` | no       | ip_range             | Ip adress range
| `string` | no       | subnetwork           | Subnetwork
| `string` | no       | session              | Session
| `string` | no       | name                 | Name
| `string` | no       | tripcode             | Tripcode
| `string` | no       | message              | Message
| `string` | no       | image                | Image
| `string` | no       | country              | Country
| `bool`   | yes      | is_strict            | If  this option true, when banned user tries to post somewhere he shouldn't he will be banned everywhere
| `string` | yes      | banned_until         | Banned until
| `string` | yes      | reason_for_user      | Reason for user
| `string` | no       | reason_for_mod       | Reason for mods


#### Example Request
```javascript
POST /control-panel/bans
{
  "type": "board",
  "ip": "127.0.0.1",
  "is_strict": false,
  "banned_until": "12.12.2016",
  "reason_for_user": "Test"
}
```

#### Example Result
```javascript
{
  "errorCode": 0,
  "errorMessage": ""  
}
```