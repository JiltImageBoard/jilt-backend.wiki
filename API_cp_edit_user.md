#### Resource URL
`PUT /control-panel/users/{id}`

#### Description
  Edits user.
  
#### Resource information:  
  Requires authentication: yes  
  Response formats: `JSON`  
  
  
#### Url parameters
| type     | required | name                              | description      
|----------|----------|-----------------------------------|-------------
| `string` | yes      | id                                | Id

#### Post parameters
| type     | required | name                              | description      
|----------|----------|-----------------------------------|-------------
| `string` | optional | username                          | new username
| `string` | optional | password                          | new password
| `string` | optional | email                             | new email



#### Example Request
```javascript
`PUT /control-panel/users/{id}`
{
    "username": "admin",
    "password": "admin",
    "email": "admin@example.com"
}
```

#### Example Result
```javascript
{
    "errorCode": 0,
    "errorMessage": ""  
}
```