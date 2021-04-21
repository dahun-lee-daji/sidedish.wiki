## URL 리스트
| 번호 | 기능 | 메서드 | url | 설명/리턴|사용 가능 여부|
|:---:|:---:|:---:|:---:|:---:|:---:|
|1| 카테고리별 반찬 목록 조회|GET|/categories/{best,main,soup,side}|JSON| X |
|2| 상세 반찬 조회|GET|categories/{best,main,soup,side}/{dish_id}|JSON| X |
|3| 반찬 주문 하기|PUT|categories/{best,main,soup,side}/{dish_id}?count={num}|상태코드+body에 메세지| X |


## json 데이터 형태
- 카테고리 조회
```
[{
    "category": "best",
    "name": "할인특가 세트상품",
    "dishes": [{
        "dishId": "H9881",
        "image": "https://cdn.bmf.kr/_data/product/H9881/f2a7b4df359c850b1a9eb57e17ddf6fc.jpg",
        "alt": "[소중한식사] 경상도 한상차림",
        "deliveryType": "새벽배송,전국택배"
        "title": "[소중한식사] 경상도 한상차림",
        "description": "경상도 명물 요리 세 가지를 한 상에!",
        "normalPrice": "39,000",
        "sellingPrice": "31,200",
        "badge": "이벤트특가"
      },
      {
        "dishId": "HDF4C",
        "image": "https://cdn.bmf.kr/_data/product/HDF4C/954b78f9111bbef54ede9fdcdf1298d8.jpg",
        "alt": "[딩고] 시그니처 3종 SET",
        "deliveryType": "새벽배송,전국택배"
        "title": "[딩고] 시그니처 3종 SET",
        "description": "오늘 저녁은 이상하게 안주빨을 세워보고 싶다!",
        "normalPrice"": "32,800",
        "sellingPrice": "24,000",
        "badge": "이벤트특가"
      }]
}]

```
- 반찬 상세 조회
```
[{  
     "dishDetail": {  
                       "dishId": "H9881",
                       "topImage": "https://cdn.bmf.kr/_data/product/H9881/910a01a81c49cb75414edb759237501f.jpg",
                       "thumbImages":"https://cdn.bmf.kr/_data/product/H9881/910a01a81c49cb75414edb759237501f.jpg, 
                                        https://cdn.bmf.kr/_data/product/H9881/b776c59544b516a184d1363c2c802789.jpg"
                       "productDescription": "경상도 명물 요리 세 가지를 한 상에!",
                       "point": "312원",
                       "deliveryInfo": "서울 경기 새벽배송 / 전국택배 (제주 및 도서산간 불가) [화 · 수 · 목 · 금 · 토] 수령 가능한 상품입니다.",
                       "deliveryFee": "2,500원 (40,000원 이상 구매 시 무료)",
                       "normalPrice"": "32,800",
                       "sellingPrice": "24,000",
                       "detailSection": "https://cdn.bmf.kr/_data/product/H9881/7fb1ddf1adeadc5410cecd79441f7b65.jpg, 
                                          https://cdn.bmf.kr/_data/product/H9881/cc2b4a61db410096db0e3c497096d63f.jpg"
               
        }
}]
```																									
- 반찬 주문  성공 시
```
HTTP/1.1 200 Success
{
"message" : "Success"
}
```
- 반찬 재고 부족
```
HTTP/1.1 400 Bad Request
{
"message" : "반찬 재고 부족"
}
```