|  <center>메소드</center> |  <center>경로</center> |  <center> 설명 </center> |
|:--------:|:--------:|:--------:|
| <center>**GET**</center> | <center>/writings</center> | <center>전체 글 조회</center> |

![](https://github.com/TeamB-um/B-umServer/blob/main/write_1.JPG)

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
//writings ID가 주어지지 않았으므로 전체글 or 필터링 조회

{
    //성공 status (조회 성공)
    "status" : 200,
    "success": true,
    //조회한 글의 데이터
    "writings": [
        {
	    //조회한 글의 document ID
            "_id": "60eb9349615269725c7468e0",
	    //조회한 글의 제목
            "title": "학업1",
	    //조회한 글의 내용
            "text": "학업1",
	    //사용자 ID
            "user_id": "60eb90ca615269725c7468b6",
	    //조회한 글의 카테고리
            "category": {
		//조회한 글이 속한 카테고리의 document ID
                "_id": "60eb90cb615269725c7468ba",
		//조회한 글이 속한 카테고리의 이름
                "name": "학업",
		//조회한 글이 속한 카테고리의 소유자의 디바이스 ID
                "user_id": "60eb90ca615269725c7468b6",
	        //조회한 글이 속한 카테고리의 인덱스(몇번째 카테고리인지)
                "index": 1,
		//조회한 글이 속한 카테고리의 글 개수
                "count": 1,
	        //조회한 글의 카테고리의 시그니처 컬러와 이미지
                "img": "https://soptseminar5test.s3.ap-northeast-2.amazonaws.com/1-1.png",
                //조회한 글의 카테고리가 생성된 날짜
		"created_date": "2021-07-12T09:46:03.466Z",
                "__v": 0
            },
	    //조회한 글이 작성된 날짜
            "created_date": "2021-07-12T09:56:41.926Z",
	    //조회한 글이 속한 카테고리의 document ID 
            "category_id": "60eb90writingresultcb615269725c7468ba",
            "__v": 0
        },
        {
	    //조회한 글의 document ID
            "_id": "60eb9349615269725c7468e0",
	    //조회한 글의 제목
            "title": "학업1",
	    //조회한 글의 내용
            "text": "학업1",
	    //사용자 ID
            "user_id": "60eb90ca615269725c7468b6",
	    //조회한 글의 카테고리
            "category": {
		//조회한 글이 속한 카테고리의 document ID
                "_id": "60eb90cb615269725c7468ba",
		//조회한 글이 속한 카테고리의 이름
                "name": "학업",
		//조회한 글이 속한 카테고리의 소유자의 디바이스 ID
                "user_id": "60eb90ca615269725c7468b6",
	        //조회한 글이 속한 카테고리의 인덱스(몇번째 카테고리인지)
                "index": 1,
		//조회한 글이 속한 카테고리의 글 개수
                "count": 1,
	        //조회한 글의 카테고리의 시그니처 컬러와 이미지
                "img": "https://soptseminar5test.s3.ap-northeast-2.amazonaws.com/1-1.png",
                //조회한 글의 카테고리가 생성된 날짜
		"created_date": "2021-07-12T09:46:03.466Z",
                "__v": 0
            },
	    //조회한 글이 작성된 날짜
            "created_date": "2021-07-12T09:56:41.926Z",
	    //조회한 글이 속한 카테고리의 document ID 
            "category_id": "60eb90writingresultcb615269725c7468ba",
            "__v": 0
        }
        
    ]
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
