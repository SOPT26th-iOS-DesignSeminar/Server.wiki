### ㅤ

| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| POST    | /user/signup| 회원가입|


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
  "id": "gngsn",
  "password": "qwerty",
  "name": "gyeongseon",
  "email": "rudts4540@gmail.com",
  "phone": "000-0000-0000"
}
```
* id : 사용자 아이디
* password : 사용자 비밀번호
* name : 사용자 이름
* email : 사용자 이메일
* phone : 사용자 핸드폰 번호


#### ㅤ
## Response

### < Success >
```json
{
    "status": 204,
    "success": true,
    "message": "회원가입 성공"
}
```

#### ㅤ
### < Fail >

- 아이디 중복

```json
{
    "status": 200,
    "success": false,
    "message": "존재하는 ID 입니다."
}
```


- 데이터 누락 
```json
{
    "status": 400,
    "success": false,
    "message": "필요한 값이 없습니다. phone"
}
```
### ㅤ
### ㅤ