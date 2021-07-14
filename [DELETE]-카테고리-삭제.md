|  <center>메소드</center> |  <center>경로</center> |  <center> 설명 </center> |
|:--------:|:--------:|:--------:|
| <center>**DELETE**</center> | <center>/categories</center> | <center>카테고리 삭제</center> |

![](https://github.com/TeamB-um/B-umServer/blob/main/trash_del.JPG)

### Request Header
``` json
{
        "x-auth-token": "eyJhbGciOiJIUzI1NiIsInR5cCI6Ikp"
}
```

### Request Body
- category_id : 삭제하고자 하는 카테고리의 id  / String

### Fail #1 내부 서버 오류
``` json
{
    //실패 status (저장 실패)
    "status" : 500
    "success": false,
    "message": "서버 오류"
}
```