|  <center>메소드</center> |  <center>경로</center> |  <center> 설명 </center> |
|:--------:|:--------:|:--------:|
| <center>**GET**</center> | <center>/categories</center> | <center>전체 카테고리 조회</center> |

![](https://github.com/TeamB-um/B-umServer/blob/main/trash.JPG)

### Request Header
``` json
{
        "x-auth-token": "eyJhbGciOiJIUzI1NiIsInR5cCI6Ikp"
}
```

### Request Query
- start_date, end_date : 글 작성 기간 필터
- category_ids : 글 카테고리 필터

### Respond Body
``` json
{
    "status" : 200,
    "success": true,
    "data": {
        "categories": [
            {
                "_id": "60ed480fbdb0953390d1ae5e",
                "name": "취업",
                "index": 0,
                "count": 0,
                "img": "https://soptseminar5test.s3.ap-northeast-2.amazonaws.com/0-0.png",
                "created_date": "2021-07-13T17:00:15.210Z"
            },
            {
                "_id": "60ed480fbdb0953390d1ae60",
                "name": "학업",
                "index": 1,
                "count": 0,
                "img": "https://soptseminar5test.s3.ap-northeast-2.amazonaws.com/1-0.png",
                "created_date": "2021-07-13T17:00:15.411Z"
            },
            {
                "_id": "60ed480fbdb0953390d1ae62",
                "name": "인간관계",
                "index": 2,
                "count": 0,
                "img": "https://soptseminar5test.s3.ap-northeast-2.amazonaws.com/2-0.png",
                "created_date": "2021-07-13T17:00:15.619Z"
            },
            {
                "_id": "60ed480fbdb0953390d1ae64",
                "name": "건강",
                "index": 3,
                "count": 0,
                "img": "https://soptseminar5test.s3.ap-northeast-2.amazonaws.com/3-0.png",
                "created_date": "2021-07-13T17:00:15.813Z"
            },
            {
                "_id": "60ed4810bdb0953390d1ae66",
                "name": "금전",
                "index": 4,
                "count": 0,
                "img": "https://soptseminar5test.s3.ap-northeast-2.amazonaws.com/4-0.png",
                "created_date": "2021-07-13T17:00:16.013Z"
            },
            {
                "_id": "60ed4810bdb0953390d1ae68",
                "name": "개인",
                "index": 5,
                "count": 0,
                "img": "https://soptseminar5test.s3.ap-northeast-2.amazonaws.com/5-0.png",
                "created_date": "2021-07-13T17:00:16.210Z"
            },
            {
                "_id": "60ed4b22cd60e241cc4ddcf4",
                "name": "dds",
                "index": 6,
                "count": 0,
                "img": "https://soptseminar5test.s3.ap-northeast-2.amazonaws.com/6-0.png",
                "created_date": "2021-07-13T17:13:22.186Z"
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
