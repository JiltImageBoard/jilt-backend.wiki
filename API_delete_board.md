#### Resource URL
`DELETE /boards/{board_name}`

#### Description
  Deletes board by board name

#### Resource information:  
  Requires authentication: yes  
  Response formats: `JSON`

#### Url parameters

| type     | required | name                 | description      
|----------|----------|----------------------|-------------
| `string` | yes      | name                 | Name of new board


#### Example Request
```javascript
DELETE /boards/
{
   "board_name": "b",
}
```

#### Example Result
```javascript
{
    "errorCode": 0,
    "errorMessage": ""  
}
```