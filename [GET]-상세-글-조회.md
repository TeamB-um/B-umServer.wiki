|  <center>메소드</center> |  <center>경로</center> |  <center> 설명 </center> |
|:--------:|:--------:|:--------:|
| <center>**GET**</center> | <center>/writings/:writings_id</center> | <center>상세 글 조회</center> |

![](https://github.com/TeamB-um/B-umServer/blob/main/write_2.JPG)

### Request Header
``` json
{
        "x-auth-token": "eyJhbGciOiJIUzI1NiIsInR5cCI6Ikp"
}
```

### Request Query
- writing_id :  상세 조회할 글 아이디

### Respond Body
``` json
{
    "success": true,
    "data": {
        "writing": [
            {
            "_id": "60ed7c36e175548e7015aecd",
            "title": "개인1",
            "text": "개인1",
            "user_id": "60ed7b0ee175548e7015aeb5",
            "category": {
                "_id": "60ed7b10e175548e7015aec1",
                "name": "개인",
                "user_id": "60ed7b0ee175548e7015aeb5",
                "index": 5,
                "count": 1,
                "img": "https://soptseminar5test.s3.ap-northeast-2.amazonaws.com/5-1.png",
                "created_date": "2021-07-13T20:37:52.320Z"
            },
            "created_date": "2021-07-13T20:42:46.212Z",
            "category_id": "60ed7b10e175548e7015aec1",
        }
       ]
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
