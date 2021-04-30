### DB설계

데이터베이스명은 `sidedish`로 한다.

## 머릿 속 db 설계
![real Erd](https://user-images.githubusercontent.com/73640185/116643631-7063f480-a9ac-11eb-88ec-9ccbb72bbb46.png)

## 현실
![진짜 db](https://user-images.githubusercontent.com/73640185/115680883-f1106880-a38e-11eb-9ef2-2ac7b9caba8b.png)

category : dish = 1 : N 관계.

- category 테이블
  - id : 1, 2, 3
  - name : 모두가 좋아하는 든든한 메인요리, 정성이 담긴 뜨끈뜨끈 국물요리, 식탁을 풍성하게 하는 정갈한 밑반찬
  - type : main, soup, side

- dish 테이블 (반찬 하나하나) 
  - id는 해시코드를 갖는다
  - category의 id를 외래키로 가진다 (1:N)
  - 컬럼에 재고 갯수 정보(stock)를 추가한다.





