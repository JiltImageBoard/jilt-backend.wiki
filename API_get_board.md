#### Resource URL
`GET /boards/{board_name}/pages/{page_num}`

#### Description
  Gets threads from the board 

#### Resource information:  
  Requires authentication: no  
  Response formats: `JSON`


#### Url parameters

| type     | required           | name                 | description      
|----------|--------------------|----------------------|-------------
| `string` | yes                | board_name           | Name of board
| `int`    | default:0          | page_num             | Page number


#### Example Request
```javascript
GET /boards/test/pages/5
```

#### Example Result
```javascript
//TODO
```