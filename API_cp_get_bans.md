#### Resource URL
`GET /control-panel/bans`

#### Description
  Gets bans

#### Resource information:  
  Requires authentication: yes  
  Response formats: `JSON`


#### Example Request
```javascript
GET /control-panel/bans
```

#### Example Result
```javascript
{
  "bans":[
    {
      "id": 1,
      "board_id": 1
      "ip": "127.0.0.1",
      "ban_user_on_violation": false,
      "banned_until": "12.12.2016",
      "reason_for_user": "Test ban #1"
    },
    {
      "id": 2,
      "board_id": 5
      "ip": "127.0.0.1",
      "ban_user_on_violation": false,
      "banned_until": "12.12.2016",
      "reason_for_user": "Test ban #2"
    },
  ]
}
```