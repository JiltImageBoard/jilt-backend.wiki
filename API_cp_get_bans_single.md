#### Resource URL
`GET /control-panel/bans/{id}`

#### Description
  Gets ban record for id

#### Resource information:  
  Requires authentication: yes  
  Response formats: `JSON`

#### Url parameters
| type     | required | name                              | description      
|----------|----------|-----------------------------------|-------------
| `int`    | yes      | id                                | Id


#### Example Request
```javascript
GET /control-panel/bans/2
```

#### Example Result
```javascript
{
  "id": 2,
  "type": "board",
  "name": "Test name",
  "is_strict": yes,
  "banned_until": "12.12.2020",
  "reason_for_user": "Test ban #2"
}
```