# 11장. 웹 애플리케이션 제작

해당 챕터는 실습으로 진행됩니다.

![ERD](https://user-images.githubusercontent.com/28971015/83654512-30f42300-a5f8-11ea-82de-f074fd1cdd46.png)

![test](https://user-images.githubusercontent.com/28971015/83654544-3baeb800-a5f8-11ea-9a97-f90dd9996e94.png)

![UML](https://user-images.githubusercontent.com/28971015/83654571-42d5c600-a5f8-11ea-8798-c909ebf55ac0.png)

## 요구 사항

- 회원 기능
  - 회원 등록
  - 회원 목록 조회
- 상품 기능
  - 상품 등록
  - 상품 목록 조회
  - 상품 수정
- 주문 기능
  - 상품 주문
  - 주문 내역 조회
  - 주문 취소

### 다음은  구현하지 않음

- 로그인과 권한 관리
- 파라미터 검증 및 예외처리
- 상품은 도서만 사용
- 카테고리 사용X
- 배송 정보 사용X



## 상품 수정

ModelAttribute로 넘어온 Entity는 준영속 상태인데, 이를 처리하는 방법은 다음과 같다

- 변경 감지 기능 사용
  - 영속 상태의 Entity를 조회하고 준영속 상태의 값을 넣는 방법
  - 원하는 속성만 선택해서 변경
- 병합 사용
  - 식별자 값으로 영속 엔티티를 조회, 준영속 상태의 값을 채워 넣음
  - 모든 속성이 변경

예제 코드
https://github.com/ddd4117/jpa-study