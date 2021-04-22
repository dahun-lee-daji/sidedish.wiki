### DB설계

데이터베이스명은 `sidedish`로 한다.

![new db](https://user-images.githubusercontent.com/73640185/115669712-8574ce00-a383-11eb-9975-71b4201442e5.png)


categories : dishes = 1 : N 관계.

- categories 테이블
  - id : 1, 2 ,..
  - name :베스트, 든든한

- dishes 테이블 (반찬 하나하나) 
  - id는 해시코드를 갖는다
  - categories의 id를 외래키로 가진다 (1:N)
  - 컬럼들은 MockAPI-각 카테고리와 비슷하게.
  - 컬럼들은 MockAPI-반찬상세페이지정보 와 비슷하게.
  - 컬럼에 재고 갯수 정보를 추가한다.





