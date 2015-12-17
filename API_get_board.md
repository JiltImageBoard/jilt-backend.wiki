#### Resource URL
`GET /boards/{board_name}/page/{board_page}`

#### Description
  Gets threads from the board 

#### Resource information:  
  Requires authentication: no  
  Response formats: `JSON`

#### Url parameters

| type     | required           | name                 | description      
|----------|--------------------|----------------------|-------------
| `string` | yes                | board_name           | Name of board
| `string` | default:0          | board_page           | Page of board


#### Example Request
```javascript
GET /boards/
{
   "board_name": "b",
   "board_page": 2
}
```

#### Example Result
//TODO