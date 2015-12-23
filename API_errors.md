#### errorCode
type: `int`  
`0` - Success  
`1` - Auth requied  
`2` - Not allowed  
`3` - Resource not found  
`4` - Banned

#### errorMessage
type: `string|array`



#### Examples
```javascript
{
   "errorCode": 1,
   "errorMessage": "You need login",
}
```

```javascript
{
    "errorCode": 4,
    "errorMessage": {
      "BanReason": "Reason",
      "BanMessage": "Message",
      "BanDate": "22:22:22 2017/05/05"
    }
}
```