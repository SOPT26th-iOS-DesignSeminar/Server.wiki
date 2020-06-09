# CREATE


| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| POST    | /store/signup| 상점 정보 입력|


### ㅤ
## Request Header

```json
{
    "Content-Type": "application/json"
}
```

### ㅤ
## Request Body

```json
{
"sub_category_name":"아구찜",
"name": "조스 떡볶이2",
"address": "서울시 노원구 공릉동 33-3",
"avg_delivery_time": "30분",
"cheeta_delivery": true,
"rating": 4,
"introduce": "세상에서 제일 맛있는 조스 떡볶이 입니다",
"picture": "http://google.com/~~~",
"delivery_fee": 2000
}
```
* sub_category_name: 소분류 (찜,탕 등등)
* name: 상점 이름
* address: 상점 주소
* avg_delivery_time : 평균 배달 시간
* cheeta_delivery : 치타 배달 가능한지
* rating : 평점
* introduce : 소개
* picture : 사진
* delivery_fee : 배달비


#### ㅤ
## Response

### < Success >
```json
{
    "status": 200,
    "success": true,
    "message": "상점 등록 성공",
    "data": {
        "insertIdx": 9
    }
}
```

#### ㅤ
### < Fail >

- 상점 이름 중복

```json
{
    "status": 400,
    "success": false,
    "message": "존재하는 상점 이름 입니다."
}
```


- 데이터 누락 
```json
{
    "status": 400,
    "success": false,
    "message": "상점을 개설하는데 필요한 값이 없습니다"
}
```
 ㅤ
# READ

| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | /store | 모든 상점 정보 가져오기|

## Response

### < Success >
```json
{
    "status": 200,
    "success": true,
    "message": "상점 정보 가져오기 성공",
    "data": {
        "result": [
            {
                "idx": 1,
                "name": "조스 떡볶이2",
                "address": "서울시 노원구 공릉동 33-3",
                "avg_delivery_time": "30분",
                "cheeta_delivery": true,
                "rating": 4,
                "introduce": "세상에서 제일 맛있는 조스 떡볶이 입니다",
                "picture": "http://google.com/~~~",
                "delivery_fee": 2000
            },
            {
                "idx": 2,
                "name": "찜탕집",
                "address": "행당동",
                "avg_delivery_time": 20,
                "cheeta_delivery": true,
                "rating": 3,
                "introduce": "세상에서 제일 맛있는 찜탕집 입니다",
                "picture": "https://recipe1.ezmember.co.kr/cache/recipe/2017/12/11/8abb7bc5ceede607442029340e1b72011.jpg",
                "delivery_fee": 2000
            },
            {
                "idx": 3,
                "name": "돈까스",
                "address": "신당동",
                "avg_delivery_time": 30,
                "cheeta_delivery": true,
                "rating": 2,
                "introduce": "세상에서 제일 맛있는 돈까스 입니다",
                "picture": "https://recipe1.ezmember.co.kr/cache/recipe/2019/01/12/b9343d314206275c1b6d0d0c4fcc2ce71.jpg",
                "delivery_fee": 3000
            },
            {
                "idx": 4,
                "name": "제육제육",
                "address": "신사동",
                "avg_delivery_time": 40,
                "cheeta_delivery": true,
                "rating": 1,
                "introduce": "세상에서 제일 맛있는 제육제육 입니다",
                "picture": "https://recipe1.ezmember.co.kr/cache/recipe/2018/07/12/5e6a64f7aef8a0b3929498384137c6b91.jpg",
                "delivery_fee": 4000
            }
        ]
    }
}
```

#### ㅤ
### < Fail >

- 데이터 누락 
```json
{
    "status": 400,
    "success": false,
    "message": "상점 정보 값을 가져오는데 실패했습니다"
}
```

# GET BY NAME

| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | /store/name| 상점명으로 상점 정보 가져오기|


### ㅤ
## Request Header

```json
{
    "Content-Type": "application/json"
}
```

### ㅤ
## Request Body

```json
{
"name": "조스 떡볶이2"
}
```
* name: 상점 이름


## Response

### < Success >
```json
{
    "status": 200,
    "success": true,
    "message": "상점 정보 가져오기 성공",
    "data": {
        "data": [
            {
                "idx": 1,
                "sub_category_idx": 1,
                "name": "조스 떡볶이2",
                "address": "서울시 노원구 공릉동 33-3",
                "avg_delivery_time": 30,
                "cheeta_delivery": 1,
                "rating": 1,
                "introduce": "세상에서 제일 맛있는 조스 떡볶이 입니다",
                "picture": "http://google.com/~~~",
                "delivery_fee": 2000
            }
        ]
    }
}
```

#### ㅤ
### < Fail >

- 데이터 누락 
```json
{
    "status": 400,
    "success": false,
    "message": "특정 상점 값을 가져오는데 실패했습니다"
}
```

# UPDATE

| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| PUT   | /store/:idx | 상점 정보 업데이트|

ex) store/1

### ㅤ
## Request Header

```json
{
    "Content-Type": "application/json"
}
```

### ㅤ
## Request Body

```json
{
"sub_category_idx":1,
"name": "조스 떡볶이",
"address": "서울시 노원구 공릉동 33-3",
"avg_delivery_time": "30분",
"cheeta_delivery": true,
"rating": 4,
"introduce": "세상에서 제일 맛있는 조스 떡볶이 입니다",
"picture": "http://google.com/~~~",
"delivery_fee": 2000
}
```

#### ㅤ
## Response

### < Success >
```json
{
    "status": 200,
    "success": true,
    "data": {
        "changedData": [
            {
                "idx": 1,
                "sub_category_idx": 1,
                "name": "조스 떡볶이",
                "address": "서울시 노원구 공릉동 33-3",
                "avg_delivery_time": 30,
                "cheeta_delivery": 0,
                "rating": 4,
                "introduce": "세상에서 제일 맛있는 조스 떡볶이 입니다",
                "picture": "http://google.com/~~~",
                "delivery_fee": 2000
            }
        ]
    }
}
```

#### ㅤ
### < Fail >

- 상점 이름 중복

```json
{
    "status": 400,
    "success": false,
    "message": "존재하는 상점 이름 입니다."
}
```


- 데이터 누락 
```json
{
    "status": 400,
    "success": false,
    "message": "필요한 값이 없습니다."
}
```
 ㅤ
# DELETE

| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| DELETE | /store/:idx| 상점 인덱스로 상점 정보 삭제하기|

ex) /store/1

### < Success >
```json
{
    "status": 200,
    "success": true,
    "data": {
        "deleteIdx": {
            "fieldCount": 0,
            "affectedRows": 1,
            "insertId": 0,
            "serverStatus": 2,
            "warningCount": 0,
            "message": "",
            "protocol41": true,
            "changedRows": 0
        }
    }
}
```

### < Fail >


```json
{
    "status": 400,
    "success": false,
    "message": "상점 삭제 실패."
}
```