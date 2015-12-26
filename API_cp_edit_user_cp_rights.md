#### Resource URL
`PUT /control-panel/users/{id}/cp-rights`

#### Description
  Edits user rights for control panel.
  
#### Resource information:  
  Requires authentication: yes  
  Response formats: `JSON`  
  
  
#### Url parameters
| type     | required | name                              | description      
|----------|----------|-----------------------------------|-------------
| `string` | yes      | id                                | Id


#### Example Request
```javascript
PUT /control-panel/users/{id}/cp-rights
{
  "can_create_boards": false,
  "can_delete_boards": false,
  "is_admin": false
}
```

#### Example Result
```javascript
{
    "errorCode": 0,
    "errorMessage": ""  
}
```