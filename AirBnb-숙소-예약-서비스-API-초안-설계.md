### Airbnb 숙소 예약 서비스 `API 설계`
---
#### Postman API 명세서 링크 
https://documenter.getpostman.com/view/15992987/Uz5FLcUQ


1. Http Method, URL 설계 (통합 컨트롤러 하나로 처리하는 방식)

|   | Http Method   | URL                                                                  |
|     ---    |---|     ---                                                                 |
| 메인 레이아웃  |GET| /api/main                                                               |   
| 검색: 위치입력(검색어 입력 전) |GET| /api/search                                                    |   
| 검색: 위치입력(검색어 입력 후) |GET| /api/search{region}                                                    |   
| 통합         |GET| /api/search/region=?&checkIn=?&checkOut=?&minPrice=?&maxPrice=?&guest=?|  
| 예약 확인     |GET| /api/reservations|   

---

2. Json Data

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

2-1. 검색: 위치입력 (검색 전)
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

2-2. 검색: 위치입력 (검색 후 / 예) 양재)
{
  "검색 지역 목록":[
    {
      "name":"양재동, 서초구, 서울특별시"
    },

    {
      "name":"양재역 사거리, 양재1동"
    },

    {
      "name":"서울특별시 양재2동 시민의 숲 앞"
    },

    {
      "name":"서울특별시 양재2동 양재 IC"
    },

    {
      "name":"강릉시, 강원도"
    },
  ]
}

3. 검색 결과: 카드 리스트 (수정 필요)
{
 // 협의 필요 (300개 가 상한선인지 ?)
 "AccommodationCount","300개 이상의 숙소",
  "검색 결과 목록":[
    {
      "img":"~",
      "scope":"4.80",
      "reviewCount":"127개",
      "roomCharge":"₩82,953",
      "totalCharge":"₩1,493,154"
    }
    .... 중략 ....
  ]
}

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
