#### errorCode
type: `int`  
`0` - Success  
`1` - Auth requied  
`2` - Not allowed  
`3` - Banned  
`4` - Resource not found  

#### errorMessage
type: `string|array`


#### Examples
```javascript
{
  "errorCode": 1,
    "errorMessage": "You need to login",
    
}
```

```javascript
{
  "errorCode": 3,
	"errorMessage": {
	"BanReason": "Reason",
      "BanMessage": "Message",
      "BanDate": "22:22:22 2017/05/05",
      "BannedBy": "Admin"
    }
}
```