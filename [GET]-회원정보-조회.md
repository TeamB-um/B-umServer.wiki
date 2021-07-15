|  <center>메소드</center> |  <center>경로</center> |  <center> 설명 </center> |
|:--------:|:--------:|:--------:|
| <center>**GET**</center> | <center>/users</center> | <center>회원정보 조회</center> |

![](https://github.com/TeamB-um/B-umServer/blob/main/setting.JPG)

### Request Header
``` json
{
        "x-auth-token": "eyJhbGciOiJIUzI1NiIsInR5cCI6Ikp"
}
```

### Respond Body #1 앱 첫 접속 시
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

### Fail #1 내부 서버 오류  / status : 500
``` json
{
	"success": false,
	//실패 원인 메세지
	"msg": "서버 오류"
}
```

### Fail #2 사용자 관련 정보가 존재하지 않을 경우  / status : 404
``` json
{
	"success": false,
	//실패 원인 메세지
        "msg": "사용자 조회 실패"
}
```