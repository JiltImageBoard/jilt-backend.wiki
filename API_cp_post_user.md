#### Resource URL
`POST /control-panel/users`

#### Description
  Adds new user.
  
#### Resource information:  
  Requires authentication: yes
  Response formats: `JSON`  

#### Post parameters

| type     | required | name                              | description      
|----------|----------|-----------------------------------|-------------
| `string` | yes      | username                          | Old password
| `string` | yes      | password                          | New password
| `string` | yes      | email                             | New password


#### Example Request
```javascript
`POST /control-panel/users`
{
   "username": "admin",
   "password": "admin22",
   "email": "asdasd@asd.ru"
}
```

#### Example Result
```javascript
{
    "errorCode": 0,
    "errorMessage": ""  
}
```