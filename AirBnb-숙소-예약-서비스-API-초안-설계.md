### Airbnb 숙소 예약 서비스 `API 설계`
---
#### Postman API 명세서 링크 
https://documenter.getpostman.com/view/15992987/Uz5FLcUQ


1. Http Method, URL 설계 (통합 컨트롤러 하나로 처리하는 방식)

|   | Http Method   | URL                                                                  |
|     ---    |---|     ---                                                                 |
| 메인 레이아웃  |GET| /api/main                                                               |   
| 검색: 위치입력(검색어 입력 전) |GET| /api/search                                                    |                                                     
| 필터링 검색         |GET| /api/filterSearch?checkinTime=?&checkoutTime=?&minPrice=?&maxPrice=?&maxGuest=?|  
| 예약 확인     |GET| /api/reservations|   

---

2. 필터링 검색 API 호출 시, 건너뛰기를 클릭한다면 `(시간, 가격, 게스트에서 건너뛰기 가능)` 기본 값을 담아서 호출 !
예) 체크인, 체크아웃 건너뛰기 시 기본 값
- `checkinTime` = 2999-01-01 
- `checkoutTime` = 2999-01-01

예) 최소, 최대 가격에서 건너뛰기 시 기본 값
- `minPrice` = 0
- `minPrice` = int 타입 최대 값

예) 최대 게스트 수 건너뛰기 시 기본 값
- `maxGuest` = int 타입 최대 값

3. Json Data

```json
1. 메인 레이아웃
{
  "가까운 여행지 둘러보기" :[
    {
       "name":"서울",
       "img":"~",
       "distance":"차로 30분 거리"
    },

    {
       "name":"광주",
       "img":"~"
       "distance:"차로 4시간 거리"
    },

    {
       "name":"의정부",
       "img":"~",
       "distance":"차로 30분 거리"
    },

    {
       "name":"수원",
       "img":"~",
       "distance":"차로 45분 거리"
    },

    {
       "name":"대구",
       "img":"~",
       "distance":"차로 3.5시간 거리"
    }, 

    {
       "name":"울산",
       "img":"~",
       "distance":"차로 4.5시간 거리"
    },

    {
       "name":"대전",
       "img":"~",
       "distance":"차로 2시간 거리"
    },

    {
       "name":"부천",
       "img":"~",
       "distance":"차로 30분 거리"
    }
  ],

  "어디에서나, 여행은 살아보는거야!" : [
    {
      "img":"~",
      "title":"자연생활을 만끽할 수 있는 숙소"
    },

    {
      "img":"~",
      "title":"독특한 공간"
    }
  ]
}

2. 검색: 위치입력 (검색 전)
{
  "근처의 인기 여행지":[
    {
       "name":"서울",
       "img":"~",
       "distance":"차로 30분 거리"
    },

    {
       "name":"광주",
       "img":"~"
       "distance:"차로 4시간 거리"
    },

    {
       "name":"의정부",
       "img":"~",
       "distance":"차로 30분 거리"
    },

    {
       "name":"수원",
       "img":"~",
       "distance":"차로 45분 거리"
    },

    {
       "name":"대구",
       "img":"~",
       "distance":"차로 3.5시간 거리"
    }, 

    {
       "name":"울산",
       "img":"~",
       "distance":"차로 4.5시간 거리"
    },

    {
       "name":"대전",
       "img":"~",
       "distance":"차로 2시간 거리"
    },

    {
       "name":"부천",
       "img":"~",
       "distance":"차로 30분 거리"
    }
  ]
}

3. 검색 결과: 카드 리스트 (수정 필요)
[
  {
    "mainImageUrl": "두 번째 숙소 메인 이미지",
    "startPoint": 4.8,
    "reviewCount": 120,
    "accommodationName": "남현호텔",
    "amountOfDay": 80000,
    "totalAmountOfReservation": 706000
  },
  {
    "mainImageUrl": "세 번째 숙소 메인 이미지",
    "startPoint": 4.8,
    "reviewCount": 120,
    "accommodationName": "역삼컬리넘",
    "amountOfDay": 65000,
    "totalAmountOfReservation": 586000
  },
  {
    "mainImageUrl": "여섯 번째 숙소 메인 이미지",
    "startPoint": 4.8,
    "reviewCount": 120,
    "accommodationName": "신림뜨랑블루",
    "amountOfDay": 90000,
    "totalAmountOfReservation": 786000
  },
  {
    "mainImageUrl": "일곱 번째 숙소 메인 이미지",
    "startPoint": 4.8,
    "reviewCount": 120,
    "accommodationName": "노량진브릭12",
    "amountOfDay": 90000,
    "totalAmountOfReservation": 786000
  },
  {
    "mainImageUrl": "아홉 번째 숙소 메인 이미지",
    "startPoint": 4.8,
    "reviewCount": 120,
    "accommodationName": "여의도벤허",
    "amountOfDay": 65000,
    "totalAmountOfReservation": 586000
  },
  {
    "mainImageUrl": "열 번째 숙소 메인 이미지",
    "startPoint": 4.8,
    "reviewCount": 120,
    "accommodationName": "호텔그곳에",
    "amountOfDay": 80000,
    "totalAmountOfReservation": 706000
  },
  {
    "mainImageUrl": "열 한 번째 메인 이미지",
    "startPoint": 4.8,
    "reviewCount": 120,
    "accommodationName": "대림캐슬론",
    "amountOfDay": 85000,
    "totalAmountOfReservation": 746000
  }
]

4. 예약 확인
[
    {
        "checkInTime": "2022-05-23T00:00:00",
        "checkoutTime": "2022-06-10T00:00:00",
        "accommodationAddress": {
            "si": "서울특별시",
            "gun": null,
            "gu": "서초구",
            "dong": "양재동",
            "eup": null
        },
        "accommodationName": "신라호텔",
        "totalAmountOfDay": 1488195,
        "totalGuest": 3,
        "nchild": 1,
        "ninfant": 0,
        "nadult": 2
    }
]
```
