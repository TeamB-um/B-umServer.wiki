|  <center>메소드</center> |  <center>경로</center> |  <center> 설명 </center> |
|:--------:|:--------:|:--------:|
| <center>**POST**</center> | <center>/categories</center> | <center>카테고리 생성</center> |

![](https://github.com/TeamB-um/B-umServer/blob/main/trash_post.JPG)

### Request Header
``` json
{
        "x-auth-token": "eyJhbGciOiJIUzI1NiIsInR5cCI6Ikp"
}
```

### Request body
``` json
{
    "name" : "인간",
}
```

### Respond Body 
``` json
{
    "status" : 201,
		"success": true,
    "data": {
        "category": {
            "_id": "60ed553dc5e6987508a7c266",
            "name": "인간",
            "img": "https://soptseminar5test.s3.ap-northeast-2.amazonaws.com/1-0.png",
            "index": 1,
            "count": 0,
            "created_date": "2021-07-13T17:56:29.141Z"
        }
    }
}
```

### Fail #1 내부 서버 오류
``` json
{
    //실패 status (저장 실패)
    "status" : 500
    "success": false,
    "message": "서버 오류"
}
```