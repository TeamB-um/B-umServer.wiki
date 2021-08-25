|  <center>메소드</center> |  <center>경로</center> |  <center> 설명 </center> |
|:--------:|:--------:|:--------:|
| <center>**POST**</center> | <center>/pushtokens</center> | <center>푸쉬알림 토큰 디비</center> |



### Request body
``` json
{
	//fcm에서 발급한 디바이스 토큰
	"pushtoken":"abc123",
       
}
```

### Respond Body #1 앱 첫 접속 시 status : 201
``` json
{
    "success": true,
}
```
