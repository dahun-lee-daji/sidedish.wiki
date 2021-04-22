### DB설계

데이터베이스명은 `sidedish`로 한다.

![sidedish erd](https://user-images.githubusercontent.com/73640185/115662735-5e65ce80-a37a-11eb-926b-f4e9fefca24f.png)


Categories : dish = 1 : N 관계.

dishes : dish_detail = 1 : 1 관계.

- Category 테이블
  - id : 1, 2 ,..
  - name :베스트, 든든한

- dish 테이블 (반찬 하나하나) 
  - Category의 id를 외래키로 가진다 (1:N)
  - 컬럼들은 MockAPI-각 카테고리와 비슷하게.

- dish_detail 테이블 (반찬 상세정보)
  - 컬럼들은 MockAPI-반찬상세페이지정보 와 비슷하게.
  - 컬럼에 재고 갯수 정보를 추가한다.



