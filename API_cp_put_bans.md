#### Resource URL
`PUT /control-panel/bans/{id}`

#### Description
  Edits ban record

#### Resource information:  
  Requires authentication: yes  
  Response formats: `JSON`


#### PUT parameters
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
PUT /control-panel/bans/2
{
  "id": 2,
  "type": "board",
  "name": "Test name",
  "is_strict": false,
  "banned_until": "12.12.2020",
  "reason_for_user": "Test ban #2"
}
```

#### Example Result
```javascript
{
  "errorCode": 0,
  "errorMessage": ""  
}
```