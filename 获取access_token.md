
`https://api.fishsaying.com/oauth/token?client_id={client_id}&client_secret={client_secret}&grant_type=client_credentials&scope=read`

###HTTP方法
POST

###Request Parameters
   参数名  |      类型   | 描述 | 示例  | 是否必填
-------- | ----------- | ----------- | ---------- | --------
client_id  |  string   | 客户ID   | fs349330887550177281   | true
client_secret  |  string | 客户密钥   | JTbH3VYinLfvwMp8Aj88Z861bUSWYH1R| true
grant_type |string | 授权模式 `现只支持client_credentials模式`|client_credentials |true
scope  |  string | 权限范围 `现只支持read权限`     | read |true


###Response Example
```
{
  "access_token": "12d6daeb-b2d8-4b64-a20a-9772509ae62a",
  "token_type": "bearer",
  "expires_in": 3599,
  "scope": "read"
}
```

###Response Parameters
###响应参数
   参数名  |       描述 
-------- | ----------- 
access_token|   访问令牌
token_type  |   令牌类型
expires_in  |   过期时间(秒)
scope       |   访问权限范围