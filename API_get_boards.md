#### Resource URL
`GET /api/boards/`

#### Description
  Gets all boards

#### Resource information:  
  Requires authentication: no  
  Response formats: `JSON`


#### Example Request
```javascript
GET /api/boards/
```

#### Example Result
```javascript
{
  "boards": [
    {
      "name": "b",
      "description": "Board #1"
    },
    {
      "name": "test",
      "description": "Board #2"
    }
  ]
}
```