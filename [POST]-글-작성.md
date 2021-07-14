|  <center>메소드</center> |  <center>경로</center> |  <center> 설명 </center> |
|:--------:|:--------:|:--------:|
| <center>**POST**</center> | <center>/writings</center> | <center>글 작성</center> |

![](https://github.com/TeamB-um/B-umServer/blob/main/write_post.JPG)

### Request Header
``` json
{
        "x-auth-token": "eyJhbGciOiJIUzI1NiIsInR5cCI6Ikp"
}
```

### Request body
``` json
{
    //글 제목(필수값 아님 null 값 가능)
    "title" : "인간관계1",
    //글 내용
    "text" : "인간관계2",
    //글이 속한 카테고리 document ID
    "category_id" : "60eb90cd615269725c7468bc"
    //true면 보관함, false면 휴지통
    "iswriting" : true
}
```

### Respond Body #1 보관함으로 가는 경우
``` json
{
    "status" :201,
    "success": true,
    "data": {
        "writing": {
            "_id": "60ed6dacd467195564bc6997",
            "title": "인간123",
            "text": "인간123",
            "category": {
                "_id": "60ed480fbdb0953390d1ae62",
                "name": "인간관계",
                "user_id": "60ed480fbdb0953390d1ae5c",
                "index": 2,
                "count": 2,
                "img": "https://soptseminar5test.s3.ap-northeast-2.amazonaws.com/2-2.png",
                "created_date": "2021-07-13T17:00:15.619Z"
            },
            "created_date": "2021-07-13T19:40:44.268Z",
            "category_id": "60ed480fbdb0953390d1ae62"
        }
    }
}
```

### Respond Body #2 휴지통으로 가는 경우
``` json
{
    "status" :201,
    "success": true,
    "data": {
        "trash": {
            "_id": "60ed6e5ad467195564bc699f",
            "title": "인간1234",
            "text": "인간1234",
            "category": {
                "_id": "60ed480fbdb0953390d1ae62",
                "name": "인간관계",
                "user_id": "60ed480fbdb0953390d1ae5c",
                "index": 2,
                "count": 3,
                "img": "https://soptseminar5test.s3.ap-northeast-2.amazonaws.com/2-3.png",
                "created_date": "2021-07-13T17:00:15.619Z"
            },
            "created_date": "2021-07-13T19:43:38.322Z",
            "category_id": "60ed480fbdb0953390d1ae62",
            "delpeiod": 3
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