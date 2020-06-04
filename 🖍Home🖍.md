-----------
BASE URL
-----------
## 13.209.128.238:3000/


# *수정해야하는 부분

1. users location에 값 넣을 때 0으로 넣어짐
2. filter sort_type 넣는 법
3. 외래키 설정
4. 코드 리팩토링

### [1. 상점](https://github.com/SOPT26th-iOS-DesignSeminar/Server/wiki/%E2%9C%94%EF%B8%8F%EC%83%81%EC%A0%90-CRUD)
#### 등록 /store/signup  : post
#### 조회 /store/ : get
#### 인덱스로 조회 /store/idx : get
#### 수정 /store/idx : put
#### 삭제 /store/idx  : delete


***

### [2. 광고배너 ](https://github.com/SOPT26th-iOS-DesignSeminar/Server/wiki/%E2%9C%94%EF%B8%8F%EA%B4%91%EA%B3%A0%EB%B0%B0%EB%84%88)
#### 조회 /ads : get
***

### [3. 필터 값에 따라 값 받아오기](https://github.com/SOPT26th-iOS-DesignSeminar/Server/wiki/%E2%9C%94%EF%B8%8F%ED%95%84%ED%84%B0)
#### /filter : get
***

### [4. 광고배너](https://github.com/SOPT26th-iOS-DesignSeminar/Server/wiki/%E2%9C%94%EF%B8%8F%EA%B4%91%EA%B3%A0%EB%B0%B0%EB%84%88)
#### /ads
***

### [5. 주소 입력](https://github.com/SOPT26th-iOS-DesignSeminar/Server/wiki/%E2%9C%94%EF%B8%8F%EC%A3%BC%EC%86%8C%EC%B0%BD%EC%97%90%EC%84%9C-%EC%A3%BC%EC%86%8C-%EB%B0%9B%EC%95%84%EC%98%A4%EA%B8%B0)
#### /user : post
***

### [5. 카테고리](https://github.com/SOPT26th-iOS-DesignSeminar/Server/wiki/%E2%9C%94%EF%B8%8F%EC%B9%B4%ED%85%8C%EA%B3%A0%EB%A6%AC)
#### 대 카테고리 반환 : /category
#### 중 카테고리 반환 : /category/idx
