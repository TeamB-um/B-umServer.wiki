|  <center>메소드</center> |  <center>경로</center> |  <center> 설명 </center> |
|:--------:|:--------:|:--------:|
| <center>**GET**</center> | <center>/categories/:category_id/rewards</center> | <center>리워드 반환</center> |

![](https://github.com/TeamB-um/B-umServer/blob/main/trash.JPG)

### Request Header
``` json
{
        "x-auth-token": "eyJhbGciOiJIUzI1NiIsInR5cCI6Ikp"
}
```

### Respond Body
``` json
{
    "success": true,
    "data": {
        "reward": {
            "sentence": "걱정은 고양이도 죽인다.",
            "context": "걱정을 덜어보세요! 걱정은 정신과 신체의 건강을 모두 해칠 뿐입니다. 걱정 대신 나 자신을 향한 칭찬 한마디로 내면을 치유해주세요.",
            "author": "-속담-",
            "user_id": "60ed480fbdb0953390d1ae5c",
            "index": 3,
            "created_date": "2021-07-13T19:24:44.047Z"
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

### Fail #2 요청 오류
``` json
{
    "status" : 400,
    "success": false,
    "message": "유저에 해당하는 카테고리 id가 아님"
}
```
