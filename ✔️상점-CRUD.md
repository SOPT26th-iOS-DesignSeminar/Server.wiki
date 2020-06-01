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
  "name": "조스 떡볶이",
  "address": "서울시 노원구 공릉동 33-3",
  "avg-delivery-time": "30분",
  "cheeta-delivery": true,
  "rating": 4,
  "introduce": "세상에서 제일 맛있는 조스 떡볶이 입니다",
  "picture": "http://google.com/~~~",
  "delivery-money": "2천원",
  "category-1" : "한식",
  "category-2" : "찜/탕"
}
```
* name: 상점 아이디
* address: 상점 주소
* avg-delivery-time : 사용자 이름
* cheeta-delivery : 평균 배달 시간
* rating : 평점
* introduce : 소개
* picture : 사진
* delivery-money : 배달비
* category-1 : 대 카테고리
* category-2 : 중 카테고리


#### ㅤ
## Response

### < Success >
```json
{
    "status": 200,
    "success": true,
    "message": "상점 등록 성공"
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
    "message": "상점 정보 가져오기 성공"
}
```

#### ㅤ
### < Fail >

- 데이터 누락 
```json
{
    "status": 400,
    "success": false,
    "message": "store 값을 가져오는데 실패했습니다"
}
```

# GET BY NAME

| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | /store/:name | 상점 이름으로 상점 정보 가져오기|

ex) /store/조스떡볶이

## Response

### < Success >
```json
{
    "name": "조스 떡볶이",
    "address": "서울시 노원구 공릉동 33-3",
    "avg-delivery-time": "30분",
    "cheeta-delivery": true,
    "rating": 4,
    "introduce": "세상에서 제일 맛있는 조스 떡볶이 입니다",
    "picture": "http://google.com/~~~",
    "delivery-money": "2천원",
    "category-1" : "한식",
    "category-2" : "찜/탕"
    "status": 200,
    "success": true,
    "message": "상점 정보 가져오기 성공"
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
| PUT   | /store/:name | 상점 정보 업데이트|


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
  "name": "조스 떡볶이",
  "address": "서울시 노원구 공릉동 33-3",
  "avg-delivery-time": "30분",
  "cheeta-delivery": true,
  "rating": 4,
  "introduce": "세상에서 제일 맛있는 조스 떡볶이 입니다",
  "picture": "http://google.com/~~~",
  "delivery-money": "2천원",
  "category-1" : "한식",
  "category-2" : "찜/탕"
}
```
* name: 상점 아이디
* address: 상점 주소
* avg-delivery-time : 사용자 이름
* cheeta-delivery : 평균 배달 시간
* rating : 평점
* introduce : 소개
* picture : 사진
* delivery-money : 배달비
* category-1 : 대 카테고리
* category-2 : 중 카테고리


#### ㅤ
## Response

### < Success >
```json
{
    "status": 200,
    "success": true,
    "message": "상점 업데이트 성공"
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
| DELETE | /store/:name | 상점 이름으로 상점 정보 삭제하기|

ex) /store/조스떡볶이

### < Success >
```json
{
    "status": 200,
    "success": true,
    "message": "상점 삭제 성공"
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