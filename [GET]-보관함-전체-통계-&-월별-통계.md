|  <center>메소드</center> |  <center>경로</center> |  <center> 설명 </center> |
|:--------:|:--------:|:--------:|
| <center>**GET**</center> | <center>/writings/stat/graph</center> | <center>보관함 전체 통계 & 월별 통계</center> |

![](https://github.com/TeamB-um/B-umServer/blob/main/write_stat.JPG)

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
        "allstat": [
            {
                "name": "건강",
                "index": 3,
                "percent": 50
            },
            {
                "name": "취업",
                "index": 0,
                "percent": 25
            },
            {
                "name": "학업",
                "index": 1,
                "percent": 25
            },
            {
                "name": "인간관계",
                "index": 2,
                "percent": 0
            },
            {
                "name": "금전",
                "index": 4,
                "percent": 0
            },
            {
                "name": "개인",
                "index": 5,
                "percent": 0
            }
        ],
        "monthstat": [
            {
                "name": "취업",
                "index": 0,
                "percent": 25
            },
            {
                "name": "학업",
                "index": 1,
                "percent": 25
            },
            {
                "name": "건강",
                "index": 3,
                "percent": 12
            },
            {
                "name": "인간관계",
                "index": 2,
                "percent": 0
            },
            {
                "name": "금전",
                "index": 4,
                "percent": 0
            },
            {
                "name": "개인",
                "index": 5,
                "percent": 0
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
