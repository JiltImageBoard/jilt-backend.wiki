#### Resource URL
`GET /control-panel/users/{id}/cp-rights`

#### Description
  Gets user rights for control panel.
  
#### Resource information:  
  Requires authentication: yes  
  Response formats: `JSON`  
  
  
#### Url parameters
| type     | required | name                              | description      
|----------|----------|-----------------------------------|-------------
| `string` | yes      | id                                | Id


#### Example Request
```javascript
`GET /control-panel/users/{id}/cp-rights`
```

#### Example Result
```javascript
{
  "can_create_boards": false,
  "can_delete_boards": false,
  "is_admin": false
}
```