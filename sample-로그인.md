### ㅤ

| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| POST    | /user/signin| 로그인|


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
  "id": "aaa",
  "password": "sopt"
}
```
* id : 사용자 아이디
* password : 사용자 비밀번호


#### ㅤ
## Response

### < Success >
```json
{
    "status": 200,
    "success": true,
    "message": "로그인 성공",
    "data": {       
 "jwt":"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZHgiOjEsIm5hbWUiOiJnbmdzbiIsImlhdCI6MTU4ODU5NjEwOH0.ZvAXsth9RgtwvJRXdjuO3XC6A7uyeFNefhNxi2ok6R4"
    }
}
```

#### ㅤ
### < Fail >

- 비밀번호 오류

```json
{
    "status": 400,
    "success": false,
    "message": "비밀번호가 일치하지 않습니다"
}
```


- 존재하지 않는 아이디
```json
{
    "status": 200,
    "success": false,
    "message": "존재하지 않는 유저 입니다."
}
```


- 데이터 누락
```json
{
    "status": 400,
    "success": false,
    "message": "필요한 값이 없습니다. password"
}
```
### ㅤ
### ㅤ