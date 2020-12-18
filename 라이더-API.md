# 라이더

## 회원 가입

| METHOD |      URL       |   설명    |
| :----: | :------------: | :-------: |
|  POST  | /api/v1/riders | 회원 가입 |

### Request

```java
{
  "email": "string",
  "name": "string",
  "password": "string",
  "phoneNumber": "string"
}
```

### Success Response

~~~java
{
  "data": 0,
  "message": "string",
  "statusCode": 0
}
~~~

___

## 로그인

| METHOD |         URL          |  설명  |
| :----: | :------------------: | :----: |
|  POST  | /api/v1/riders/login | 로그인 |

### Request

```java
{
  "email": "string",
  "password": "string",
  "token": "string"
}
```

### Success Response

~~~java
{
  "data": 0,
  "message": "string",
  "statusCode": 0
}
~~~

***

## 단일 조회

| METHOD |           URL            |   설명    |
| :----: | :----------------------: | :-------: |
|  GET   | /api/v1/riders/{riderId} | 단일 조회 |

### Success Response

~~~java
{
  "data": {
    "email": "string",
    "id": 0,
    "name": "string",
    "password": "string",
    "phoneNumber": "string"
  },
  "message": "string",
  "statusCode": 0
}
~~~

***

## 모두 조회

| METHOD |      URL       |          설명           |
| :----: | :------------: | :---------------------: |
|  GET   | /api/v1/riders | 등록된 모든 라이더 조회 |

### Success Response

~~~java
{
  "data": [
    {
      "email": "string",
      "id": 0,
      "name": "string",
      "password": "string",
      "phoneNumber": "string"
    }
  ],
  "message": "string",
  "statusCode": 0
}
~~~

***

## 수정

| METHOD |           URL            |       설명       |
| :----: | :----------------------: | :--------------: |
|  PUT   | /api/v1/riders/{riderId} | 라이더 정보 수정 |

### Request

```java
{
  "email": "string",
  "name": "string",
  "password": "string",
  "phoneNumber": "string"
}
```

### Success Response

~~~java
{
  "data": 0,
  "message": "string",
  "statusCode": 0
}
~~~

***

## 삭제

| METHOD |           URL            |    설명     |
| :----: | :----------------------: | :---------: |
| DELETE | /api/v1/riders/{riderId} | 라이더 삭제 |

### Success Response

~~~java
{
  "data": 0,
  "message": "string",
  "statusCode": 0
}
~~~

