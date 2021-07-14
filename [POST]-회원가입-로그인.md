|  <center>메소드</center> |  <center>경로</center> |  <center> 설명 </center> |
|:--------:|:--------:|:--------:|
| <center>**POST**</center> | <center>/users</center> | <center>회원가입/로그인</center> |

![](https://github.com/TeamB-um/B-umServer/blob/main/home.JPG)

### Request Header
``` json
{
        "x-auth-token": "eyJhbGciOiJIUzI1NiIsInR5cCI6Ikp"
}
```

### Request body
``` json
{
	//user 식별을 위한 디바이스 ID
	"device_id" : "abc123"
}
```

### Respond Body #1 앱 첫 접속 시
``` json
{
    "status" : 200,
    "success": true,
    "data": {
        "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyIjp7ImlkIjoiNjBlZDEwZWRhOTlkZjczNGQwZjQxOTA3In0sImlhdCI6MTYyNjE0OTk3MCwiZXhwIjoxNjI2NTA5OTcwfQ.EJ6qQYNcK8pJQOau0-Zr280ReBcd7eNp2eAvddfZ5XU"
    }
}
```

### Respond Body #2 앱 접속 이력 있을 시
``` json
{
    "status" : 200,
    "success": true,
    "data": {
        "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyIjp7ImlkIjoiNjBlZDEwZWRhOTlkZjczNGQwZjQxOTA3In0sImlhdCI6MTYyNjE0OTk3MCwiZXhwIjoxNjI2NTA5OTcwfQ.EJ6qQYNcK8pJQOau0-Zr280ReBcd7eNp2eAvddfZ5XU"
    }
}
```