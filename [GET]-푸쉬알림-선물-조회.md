|  <center>메소드</center> |  <center>경로</center> |  <center> 설명 </center> |
|:--------:|:--------:|:--------:|
| <center>**GET**</center> | <center>/presents</center> | <center>푸쉬알림 선물 조회</center> |

![](https://github.com/TeamB-um/B-umServer/blob/main/write_post.JPG)

### Request Header
``` json
{
        "x-auth-token": "eyJhbGciOiJIUzI1NiIsInR5cCI6Ikp"
}
```


### Respond Body #1 보관함으로 가는 경우 / status : 201
``` json
{
    {
    "success": true,
    "data": {
        "present": {
            "_id": "61226203f5640c255c33108f",
            "sentence": "안녕 클레오파트라"
        }
    }
}  
```


### Fail #1 내부 서버 오류 / status : 500
``` json
{
    "success": false,
    "message": "서버 오류"
}
```