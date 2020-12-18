# 메뉴

## 등록

| METHOD |      URL      |   설명    |
| :----: | :-----------: | :-------: |
|  POST  | /api/v1/menus | 메뉴 등록 |

### Request

```java
{
  "name": "string",
  "price": 0,
  "restaurantId": 0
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

## 조회

| METHOD |          URL           |   설명    |
| :----: | :--------------------: | :-------: |
|  GET   | /api/v1/menus/{menuId} | 메뉴 조회 |

### Success Response

~~~java
{
  "data": {
    "id": 0,
    "menuStatus": "SALE",
    "name": "string",
    "price": 0
  },
  "message": "string",
  "statusCode": 0
}
~~~

***

## 레스토랑 메뉴 목록 조회

| METHOD |             URL              |               설명               |
| :----: | :--------------------------: | :------------------------------: |
|  GET   | /api/v1/menus/{restaurantId} | 레스토랑에 등록된 메뉴 목록 조회 |

### Success Response

~~~java
{
  "data": [
    {
      "id": 0,
      "menuStatus": "SALE",
      "name": "string",
      "price": 0
    }
  ],
  "message": "string",
  "statusCode": 0
}
~~~

***

## 수정

| METHOD |          URL           |   설명    |
| :----: | :--------------------: | :-------: |
|  PUT   | /api/v1/menus/{menuId} | 메뉴 수정 |

### Request

```java
{
  "menuStatus": "SALE",
  "name": "string",
  "price": 0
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

## 판매 상태로 변경

| METHOD |             URL             |         설명         |
| :----: | :-------------------------: | :------------------: |
|  PUT   | /api/v1/menus/{menuId}/sale | 판매중인 상태로 변경 |

### Success Response

~~~java
{
  "data": 0,
  "message": "string",
  "statusCode": 0
}
~~~

***

## 품절 상태로 변경

| METHOD |              URL               |       설명       |
| :----: | :----------------------------: | :--------------: |
|  PUT   | /api/v1/menus/{menuId}/soldout | 품절 상태로 변경 |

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

| METHOD |          URL           |   설명    |
| :----: | :--------------------: | :-------: |
| DELETE | /api/v1/menus/{menuId} | 메뉴 삭제 |

### Success Response

~~~java
{
  "data": 0,
  "message": "string",
  "statusCode": 0
}
~~~

## 