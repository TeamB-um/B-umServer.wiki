|  <center>메소드</center> |  <center>경로</center> |  <center> 설명 </center> |
|:--------:|:--------:|:--------:|
| <center>**GET**</center> | <center>/rewards</center> | <center>리워드 전체 조회</center> |

![](https://github.com/TeamB-um/B-umServer/blob/main/reward.JPG)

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
        "rewards": [
            {
                "_id": "60ed5f931fa7ca45d8f67cb6",
                "sentence": "큰 나무가 바람에 맞기 쉽다.",
                "context": "지금 불어오는 바람은 당신이 바로 큰 재목이라는 방증입니다.",
                "author": "-속담-",
                "user_id": "60ed480fbdb0953390d1ae5c",
                "index": 0,
                "created_date": "2021-07-13T18:40:35.981Z"
            },
            {
                "_id": "60ed67fe1fa7ca45d8f67cc0",
                "sentence": "독수리는 파리를 잡지 않는다.",
                "context": "하늘의 왕 독수리는 위상에 걸맞게 작은 파리에 신경 쓰지 않습니다. 사소한 걸림돌에 너무 스트레스받지 마세요. 더 큰 세상으로 날아갈 당신에게 스쳐 지나가는 바람일 뿐입니다.",
                "author": "-속담-",
                "user_id": "60ed480fbdb0953390d1ae5c",
                "index": 2,
                "created_date": "2021-07-13T19:16:30.587Z"
            },
            {
                "_id": "60ed6957d5eb2c95f0c2b62a",
                "sentence": "부러지는 것 보다\n휘어지는 것이 낫다.",
                "context": "너무 버티는 것보단, 한 번쯤 휘어지는 것은 어떨까요? 유연함의 힘을 믿어보세요.",
                "author": "-속담-",
                "user_id": "60ed480fbdb0953390d1ae5c",
                "index": 3,
                "created_date": "2021-07-13T19:22:15.474Z"
            },
            {
                "_id": "60ed69eb5ca39b612818dc7d",
                "sentence": "걱정은 고양이도 죽인다.",
                "context": "걱정을 덜어보세요! 걱정은 정신과 신체의 건강을 모두 해칠 뿐입니다. 걱정 대신 나 자신을 향한 칭찬 한마디로 내면을 치유해주세요.",
                "author": "-속담-",
                "user_id": "60ed480fbdb0953390d1ae5c",
                "index": 3,
                "created_date": "2021-07-13T19:24:43.750Z"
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

### Fail #2 빈 리워드
``` json
{
	//실패 status (통신 실패)
    	"status" : 404,
	"success": false,
	//실패 원인 메세지
	"msg": "리워드가 비어 있음"
}
```
