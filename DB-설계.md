### DB설계

데이터베이스명은 `sidedish`로 한다.

![123](https://user-images.githubusercontent.com/73640185/115678813-e2c14d00-a38c-11eb-83ab-4b784309a6a0.png)

category : dish = 1 : N 관계.

- category 테이블
  - id : 1, 2 ,..
  - name :베스트, 든든한

- dish 테이블 (반찬 하나하나) 
  - id는 해시코드를 갖는다
  - categories의 id를 외래키로 가진다 (1:N)
  - 컬럼들은 MockAPI-각 카테고리와 비슷하게.
  - 컬럼들은 MockAPI-반찬상세페이지정보 와 비슷하게.
  - 컬럼에 재고 갯수 정보를 추가한다.





