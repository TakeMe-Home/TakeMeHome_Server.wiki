# 주문

## 접수

| METHOD |           URL            |         설명          |
| :----: | :----------------------: | :-------------------: |
|  POST  | /api/v1/orders/reception | 점주가 직접 주문 접수 |

### Request

```java
{
  "customerId": 0,
  "menuIdCounts": {
    "menuIdCounts": [
      {
        "count": 0,
        "menuId": 0
      }
    ]
  },
  "paymentStatus": "COMPLITE",
  "paymentType": "CARD",
  "requiredTime": 0,
  "restaurantId": 0,
  "totalPrice": 0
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

## 거절

| METHOD |               URL               |   설명    |
| :----: | :-----------------------------: | :-------: |
|  POST  | /api/v1/orders/{orderId}/refuse | 주문 거절 |

### Request

```java
{
  "customerId": 0,
  "reason": "string"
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

## 고객 주문 접수

| METHOD |                URL                 |          설명           |
| :----: | :--------------------------------: | :---------------------: |
|  POST  | /api/v1/orders/{orderId}/reception | 고객이 요청한 주문 접수 |

### Request

```java
{
  "requiredTime": 0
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

| METHOD |           URL            |      설명      |
| :----: | :----------------------: | :------------: |
|  GET   | /api/v1/orders/{orderId} | 단일 주문 조회 |

### Success Response

~~~java
{
  "data": {
    "cookingTime": 0,
    "menuNameCounts": {
      "menuNameCounts": [
        {
          "count": 0,
          "name": "string"
        }
      ]
    },
    "orderCustomer": {
      "id": 0,
      "name": "string",
      "phoneNumber": "string"
    },
    "orderDelivery": {
      "address": "string",
      "distance": 0,
      "price": 0,
      "status": "REQUEST"
    },
    "orderId": 0,
    "orderRestaurant": {
      "address": "string",
      "name": "string",
      "number": "string"
    },
    "orderRider": {
      "name": "string",
      "phoneNumber": "string"
    },
    "orderStatus": "REQUEST",
    "paymentStatus": "COMPLITE",
    "paymentType": "CARD",
    "requiredTime": 0,
    "totalPrice": 0
  },
  "message": "string",
  "statusCode": 0
}
~~~

***

## 레스토랑 주문 목록 조회

| METHOD |              URL              |           설명            |
| :----: | :---------------------------: | :-----------------------: |
|  GET   | /api/v1/orders/{restaurantId} | 레스토랑의 주문 목록 조회 |

### Success Response

~~~java
{
  "data": {
    "orderFindResponses": [
      {
        "cookingTime": 0,
        "menuNameCounts": {
          "menuNameCounts": [
            {
              "count": 0,
              "name": "string"
            }
          ]
        },
        "orderCustomer": {
          "id": 0,
          "name": "string",
          "phoneNumber": "string"
        },
        "orderDelivery": {
          "address": "string",
          "distance": 0,
          "price": 0,
          "status": "REQUEST"
        },
        "orderId": 0,
        "orderRestaurant": {
          "address": "string",
          "name": "string",
          "number": "string"
        },
        "orderRider": {
          "name": "string",
          "phoneNumber": "string"
        },
        "orderStatus": "REQUEST",
        "paymentStatus": "COMPLITE",
        "paymentType": "CARD",
        "requiredTime": 0,
        "totalPrice": 0
      }
    ]
  },
  "message": "string",
  "statusCode": 0
}
~~~

***

## 고객 주문 목록 조회

| METHOD |             URL             |         설명          |
| :----: | :-------------------------: | :-------------------: |
|  GET   | /api/v1/orders/{customerId} | 고객의 주문 목록 조회 |

### Success Response

~~~java
{
  "data": [
    {
      "menuNameCounts": {
        "menuNameCounts": [
          {
            "count": 0,
            "name": "string"
          }
        ]
      },
      "orderStatus": "string",
      "orderTime": "2020-12-17T16:09:50.091Z",
      "totalPrice": 0
    }
  ],
  "message": "string",
  "statusCode": 0
}
~~~

***

## 라이더 주문 목록 조회

| METHOD |              URL              |              설명              |
| :----: | :---------------------------: | :----------------------------: |
|  GET   | /api/v1/orders/{restaurantId} | 라이더가 접수한 주문 목록 조회 |

### Success Response

~~~java
{
  "data": [
    {
      "cookingTime": 0,
      "orderCustomer": {
        "id": 0,
        "name": "string",
        "phoneNumber": "string"
      },
      "orderDelivery": {
        "address": "string",
        "distance": 0,
        "price": 0,
        "status": "REQUEST"
      },
      "orderId": 0,
      "orderRestaurant": {
        "address": "string",
        "name": "string",
        "number": "string"
      },
      "orderRider": {
        "name": "string",
        "phoneNumber": "string"
      },
      "orderStatus": "REQUEST",
      "paymentStatus": "COMPLITE",
      "paymentType": "CARD",
      "requiredTime": 0,
      "totalPrice": 0
    }
  ],
  "message": "string",
  "statusCode": 0
}
~~~

***

## 라이더가 배차 잡은 주문 목록 조회

| METHOD |               URL               |               설명                |
| :----: | :-----------------------------: | :-------------------------------: |
|  GET   | /api/v1/orders/assign/{riderId} | 라이더가 배차 잡은 주문 목록 조회 |

### Success Response

~~~java
{
  "data": {
    "orderFindResponses": [
      {
        "cookingTime": 0,
        "menuNameCounts": {
          "menuNameCounts": [
            {
              "count": 0,
              "name": "string"
            }
          ]
        },
        "orderCustomer": {
          "id": 0,
          "name": "string",
          "phoneNumber": "string"
        },
        "orderDelivery": {
          "address": "string",
          "distance": 0,
          "price": 0,
          "status": "REQUEST"
        },
        "orderId": 0,
        "orderRestaurant": {
          "address": "string",
          "name": "string",
          "number": "string"
        },
        "orderRider": {
          "name": "string",
          "phoneNumber": "string"
        },
        "orderStatus": "REQUEST",
        "paymentStatus": "COMPLITE",
        "paymentType": "CARD",
        "requiredTime": 0,
        "totalPrice": 0
      }
    ]
  },
  "message": "string",
  "statusCode": 0
}
~~~

***

## 주문 요청 목록 조회

| METHOD |              URL              |              설명               |
| :----: | :---------------------------: | :-----------------------------: |
|  GET   | /api/v1/orders/status/request | 주문 요청 상태인 주문 목록 조회 |

### Success Response

~~~java
{
  "data": {
    "orderFindRequestStatusResponses": [
      {
        "cookingTime": 0,
        "orderCustomer": {
          "id": 0,
          "name": "string",
          "phoneNumber": "string"
        },
        "orderDelivery": {
          "address": "string",
          "distance": 0,
          "price": 0,
          "status": "REQUEST"
        },
        "orderId": 0,
        "orderRestaurant": {
          "address": "string",
          "name": "string",
          "number": "string"
        },
        "orderStatus": "REQUEST",
        "paymentStatus": "COMPLITE",
        "paymentType": "CARD",
        "requiredTime": 0,
        "totalPrice": 0
      }
    ]
  },
  "message": "string",
  "statusCode": 0
}
~~~

***

## 기간별 주문 목록 조회

| METHOD |                         URL                          |         설명          |
| :----: | :--------------------------------------------------: | :-------------------: |
|  GET   | /api/v1/orders/between?start=localdate&end=localdate | 기간별 주문 목록 조회 |

### Success Response

~~~java
{
  "data": {
    "ordersResponseWithoutMenu": [
      {
        "cookingTime": 0,
        "orderCustomer": {
          "id": 0,
          "name": "string",
          "phoneNumber": "string"
        },
        "orderDelivery": {
          "address": "string",
          "distance": 0,
          "price": 0,
          "status": "REQUEST"
        },
        "orderId": 0,
        "orderRestaurant": {
          "address": "string",
          "name": "string",
          "number": "string"
        },
        "orderRider": {
          "name": "string",
          "phoneNumber": "string"
        },
        "orderStatus": "REQUEST",
        "paymentStatus": "COMPLITE",
        "paymentType": "CARD",
        "requiredTime": 0,
        "totalPrice": 0
      }
    ]
  },
  "message": "string",
  "statusCode": 0
}
~~~

***

## 입력한 x, y 좌표에 대해 가까운 주문 목록 조회

| METHOD |                   URL                   |                       설명                       |
| :----: | :-------------------------------------: | :----------------------------------------------: |
|  GET   | /api/v1/orders/nearby?x=double&y=double | x, y 좌표값으로부터 거리상 가까운 주문 목록 조회 |

### Success Response

~~~java
{
  "data": [
    {
      "cookingTime": 0,
      "orderCustomer": {
        "id": 0,
        "name": "string",
        "phoneNumber": "string"
      },
      "orderDelivery": {
        "address": "string",
        "distance": 0,
        "price": 0,
        "status": "REQUEST"
      },
      "orderId": 0,
      "orderRestaurant": {
        "address": "string",
        "name": "string",
        "number": "string"
      },
      "orderRider": {
        "name": "string",
        "phoneNumber": "string"
      },
      "orderStatus": "REQUEST",
      "paymentStatus": "COMPLITE",
      "paymentType": "CARD",
      "requiredTime": 0,
      "totalDistance": 0,
      "totalPrice": 0
    }
  ],
  "message": "string",
  "statusCode": 0
}
~~~

***

## 수정

| METHOD |           URL            |   설명    |
| :----: | :----------------------: | :-------: |
|  PUT   | /api/v1/orders/{orderId} | 주문 수정 |

### Success Response

~~~java
{
  "customerName": "string",
  "orderDelivery": {
    "address": "string",
    "distance": 0,
    "price": 0,
    "status": "REQUEST"
  },
  "orderRider": {
    "name": "string",
    "phoneNumber": "string"
  },
  "orderStatus": "REQUEST",
  "paymentStatus": "COMPLITE",
  "paymentType": "CARD",
  "totalPrice": 0
}
~~~

***

## 취소

| METHOD |               URL               |         설명          |
| :----: | :-----------------------------: | :-------------------: |
|  PUT   | /api/v1/orders/{orderId}/cancel | 주문 취소 상태로 변경 |

### Success Response

~~~java
{
  "data": 0,
  "message": "string",
  "statusCode": 0
}
~~~

***

## 라이더 주문 배차

| METHOD |                     URL                     |         설명          |
| :----: | :-----------------------------------------: | :-------------------: |
|  PUT   | /api/v1/orders/{orderId}/assigned/{riderId} | 주문 배차 상태로 변경 |

### Success Response

~~~java
{
  "data": 0,
  "message": "string",
  "statusCode": 0
}
~~~

***

## 완료

| METHOD |                URL                |         설명          |
| :----: | :-------------------------------: | :-------------------: |
|  PUT   | /api/v1/orders/{orderId}/complete | 주문 완료 상태로 변경 |

### Success Response

~~~java
{
  "data": 0,
  "message": "string",
  "statusCode": 0
}
~~~

***

## 수정

| METHOD |               URL               |         설명          |
| :----: | :-----------------------------: | :-------------------: |
|  PUT   | /api/v1/orders/{orderId}/pickup | 주문 픽업 상태로 변경 |

### Success Response

~~~java
{
  "data": 0,
  "message": "string",
  "statusCode": 0
}
~~~

***

## 배달 요청

| METHOD |                    URL                    |            설명            |
| :----: | :---------------------------------------: | :------------------------: |
|  PUT   | /api/v1/orders/{orderId}/request/delivery | 주문 배달 요청 상태로 변경 |

### Request

```java
{
  "cookingTime": 0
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

| METHOD |           URL            |   설명    |
| :----: | :----------------------: | :-------: |
| DELETE | /api/v1/orders/{orderId} | 주문 삭제 |

### Success Response

~~~java
{
  "data": 0,
  "message": "string",
  "statusCode": 0
}
~~~

## 