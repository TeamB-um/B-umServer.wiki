|  <center>메소드</center> |  <center>경로</center> |  <center> 설명 </center> |
|:--------:|:--------:|:--------:|
| <center>**GET**</center> | <center>/trashcans</center> | <center>전체 휴지통 조회</center> |

![](https://github.com/TeamB-um/B-umServer/blob/main/trashcan.JPG)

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
        "trashresult": [
            {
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
                "d_day": 0
            },
            {
                "_id": "60ed702c3d25306014aca719",
                "title": "힘내",
                "text": "힘내라구",
                "category": {
                    "_id": "60ed480fbdb0953390d1ae62",
                    "name": "인간관계",
                    "user_id": "60ed480fbdb0953390d1ae5c",
                    "index": 2,
                    "count": 4,
                    "img": "https://soptseminar5test.s3.ap-northeast-2.amazonaws.com/2-4.png",
                    "created_date": "2021-07-13T17:00:15.619Z"
                },
                "d_day": 3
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

### Fail #2 빈 휴지통
``` json
{
	//실패 status 
    	"status" : 400,
	"success": false,
	//실패 원인 메세지
	"msg": "휴지통이 비어 있음"
}
```
