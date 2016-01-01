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
      "type": "board",
      "ip": "127.0.0.1",
      "is_strict": false,
      "banned_until": "12.12.2016",
      "reason_for_user": "Test ban #1"
    },
    {
      "id": 2,
      "type": "board",
      "name": "Test name"
      "is_strict": yes,
      "banned_until": "12.12.2020",
      "reason_for_user": "Test ban #2"
    }
  ]
}
```