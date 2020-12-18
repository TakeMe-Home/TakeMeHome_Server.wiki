# 레스토랑

## 레스토랑 등록시 해당 레스토랑 점주 저장

| METHOD |         URL         |                        설명                        |
| :----: | :-----------------: | :------------------------------------------------: |
|  POST  | /api/v1/restaurants | 레스토랑 등록시 해당 레스토랑을 운영할 점주 알려줌 |

### Request

```java
{
  "address": "string",
  "location": {
    "x": 0,
    "y": 0
  },
  "name": "string",
  "number": "string",
  "ownerId": 0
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

| METHOD |                URL                 |        설명        |
| :----: | :--------------------------------: | :----------------: |
|  GET   | /api/v1/restaurants/{restaurantId} | 레스토랑 단일 조회 |

### Success Response

~~~java
{
  "data": {
    "address": "string",
    "id": 0,
    "location": {
      "x": 0,
      "y": 0
    },
    "name": "string",
    "number": "string",
    "owner": {
      "address": "string",
      "email": "string",
      "id": 0,
      "name": "string",
      "password": "string",
      "phoneNumber": "string"
    }
  },
  "message": "string",
  "statusCode": 0
}
~~~

***

## 단일 조회

| METHOD |                URL                 |        설명        |
| :----: | :--------------------------------: | :----------------: |
|  GET   | /api/v1/restaurants/{restaurantId} | 레스토랑 단일 조회 |

### Success Response

~~~java
{
  "data": {
    "address": "string",
    "id": 0,
    "location": {
      "x": 0,
      "y": 0
    },
    "name": "string",
    "number": "string",
    "owner": {
      "address": "string",
      "email": "string",
      "id": 0,
      "name": "string",
      "password": "string",
      "phoneNumber": "string"
    }
  },
  "message": "string",
  "statusCode": 0
}
~~~

***

## 모두 조회

| METHOD |         URL         |           설명            |
| :----: | :-----------------: | :-----------------------: |
|  GET   | /api/v1/restaurants | 등록된 모든 레스토랑 조회 |

### Success Response

~~~java
{
  "data": {
    "restaurantFindAllResponse": [
      {
        "address": "string",
        "id": 0,
        "location": {
          "x": 0,
          "y": 0
        },
        "name": "string",
        "number": "string"
      }
    ]
  },
  "message": "string",
  "statusCode": 0
}
~~~

***

## 점주가 등록한 레스토랑 목록 조회

| METHOD |              URL              |               설명               |
| :----: | :---------------------------: | :------------------------------: |
|  GET   | /api/v1/restaurants/{ownerId} | 점주가 등록한 레스토랑 목록 조회 |

### Success Response

~~~java
{
  "data": {
    "restaurantFindAllResponse": [
      {
        "address": "string",
        "id": 0,
        "location": {
          "x": 0,
          "y": 0
        },
        "name": "string",
        "number": "string"
      }
    ]
  },
  "message": "string",
  "statusCode": 0
}
~~~

***

## 배달비 조회

| METHOD |                             URL                              |                설명                 |
| :----: | :----------------------------------------------------------: | :---------------------------------: |
|  GET   | /api/v1/restaurants/{restaurantId}/{customerId}/delivery/price | 레스토랑에서 고객까지의 배달비 조회 |

### Success Response

~~~java
{
  "data": {
    "price": 0
  },
  "message": "string",
  "statusCode": 0
}
~~~

***

## 수정

| METHOD |                URL                 |        설명        |
| :----: | :--------------------------------: | :----------------: |
|  PUT   | /api/v1/restaurants/{restaurantId} | 레스토랑 정보 수정 |

### Request

```java
{
  "address": "string",
  "location": {
    "x": 0,
    "y": 0
  },
  "name": "string",
  "number": "string",
  "ownerId": 0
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

| METHOD |                URL                 |     설명      |
| :----: | :--------------------------------: | :-----------: |
| DELETE | /api/v1/restaurants/{restaurantId} | 레스토랑 삭제 |

### Success Response

~~~java
{
  "data": 0,
  "message": "string",
  "statusCode": 0
}
~~~

