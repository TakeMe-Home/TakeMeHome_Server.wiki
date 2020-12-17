# 고객

## 가입

| METHOD |        URL        |   설명    |
| :----: | :---------------: | :-------: |
|  POST  | /api/v1/customers | 회원 가입 |

### Request

```java
{
  "address": "string",
  "email": "string",
  "location": {
    "x": 0,
    "y": 0
  },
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

</br>

## 로그인

| METHOD |           URL           |  설명  |
| :----: | :---------------------: | :----: |
|  POST  | /api/v1/customers/login | 로그인 |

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

</br >

## 로그아웃

| METHOD |                  URL                  |   설명   |
| :----: | :-----------------------------------: | :------: |
|  POST  | /api/v1/customers/{customerId}/logout | 로그아웃 |

### Success Response

~~~java
{
  "data": 0,
  "message": "string",
  "statusCode": 0
}
~~~

</br >

## 조회

| METHOD |              URL               |   설명    |
| :----: | :----------------------------: | :-------: |
|  GET   | /api/v1/customers/{customerId} | 회원 조회 |

### Success Response

~~~java
{
  "data": {
    "address": "string",
    "email": "string",
    "id": 0,
    "location": {
      "x": 0,
      "y": 0
    },
    "name": "string",
    "password": "string"
  },
  "message": "string",
  "statusCode": 0
}
~~~

</br >

## 수정

| METHOD |              URL               |      설명      |
| :----: | :----------------------------: | :------------: |
|  PUT   | /api/v1/customers/{customerId} | 회원 정보 수정 |

### Request

```java
{
  "address": "string",
  "email": "string",
  "location": {
    "x": 0,
    "y": 0
  },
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

</br >

## 탈퇴

| METHOD |              URL               |   설명    |
| :----: | :----------------------------: | :-------: |
| DELETE | /api/v1/customers/{customerId} | 회원 탈퇴 |

### Success Response

~~~java
{
  "data": 0,
  "message": "string",
  "statusCode": 0
}
~~~

</br >

## 주문

| METHOD |               URL                |      설명      |
| :----: | :------------------------------: | :------------: |
|  POST  | /api/v1/customers/customer/order | 회원 음식 주문 |

### Request

```java
{
  "customerId": 0,
  "menuNameCounts": {
    "menuNameCounts": [
      {
        "count": 0,
        "name": "string"
      }
    ]
  },
  "paymentStatus": "COMPLITE",
  "paymentType": "CARD",
  "restaurantId": 0,
  "totalPrice": 0
}
```

### Success Response

~~~java
{
  "data": {
    "customerAddress": "string",
    "menuNameCounts": {
      "menuNameCounts": [
        {
          "count": 0,
          "name": "string"
        }
      ]
    },
    "totalPrice": 0
  },
  "message": "string",
  "statusCode": 0
}
~~~

