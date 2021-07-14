|  <center>메소드</center> |  <center>경로</center> |  <center> 설명 </center> |
|:--------:|:--------:|:--------:|
| <center>**PATCH**</center> | <center>/users</center> | <center>회원정보 수정</center> |

![](https://github.com/TeamB-um/B-umServer/blob/main/setting.JPG)

### Request Header
``` json
{
        "x-auth-token": "eyJhbGciOiJIUzI1NiIsInR5cCI6Ikp"
}
```

### Request Body
``` json
{
    "delperiod" : 7
}
```

### Respond Body
``` json
{
    "success": true,
    "data": {
        "user": {
            "ispush": true,
            "delperiod": 3
        }
    }
}
```

### Fail #1 내부 서버 오류
``` json
{
	//실패 status (통신 실패)
    	"status" : 500,
	"success": false,
	//실패 원인 메세지
	"msg": "서버 오류"
}
```

### Fail #2 잘못된 요청
``` json
{
	//실패 status (해당 user에 대한 collection이 존재하지 않음)
	"status" : 400,
	"success": false,
	//실패 원인 메세지
        "msg": "조건에 맞지 않는 요청"
}
```