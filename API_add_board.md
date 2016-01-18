#### Resource URL
`POST /api/boards/`

#### Description
  Adds new board

#### Resource information:  
  Requires authentication: yes  
  Response formats: `JSON`

#### Post parameters
| type     | required           | name                 | description      
|----------|--------------------|----------------------|-------------
| `string` | yes                | name                 | Name of new board
| `string` | optional           | description          | Description of a new board
| `int`    | default: 100       | max_board_pages      | Max number of pages that board can contain
| `int`    | default: 15        | max_threads_on_page  | Max number of threads that board page can contain
| `int`    | default: 1         | min_file_size        | Min file size in bytes
| `int`    | default: 20971520  | max_file_size        | Max file size in bytes 
| `string` | default: 1x1       | min_image_resolution | Min image resolution in format {width}x{height}
| `string` | default: 5000x5000 | max_image_resolution | Max image resolution in format {width}x{height}
| `int`    | default: 30000     | max_message_length   | Max count of chars for message 
| `string` | default: 500       | thread_max_posts     | Max count of posts that thread on that board can contain

#### Example Request
```javascript
POST /boards/
{
   "name": "test",
   "description": "Test board"
}
```

#### Example Result
```javascript
{
   "errorCode": 0,
   "errorMessage": ""
}
```