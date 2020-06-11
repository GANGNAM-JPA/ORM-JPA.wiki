> 자바 ORM 표준 JPA 프로그래밍 12장을 요약한 내용 입니다.

# 스프링 데이터 JPA

대부분의 데이터 접근 계층은 일명(CRUD)로 불리는 유사한 등록, 수정, 삭제, 조회 코드를 반복해서 개발해야 한다. Jpa를 사용해서 개발할때도 이와 같은 문제가 반복 된다

‘’’java

Public class MemberRepository {

  @PersistentContext
  EntityManager em;


  Public void save(Member member) { ... }
  Public Member findOne(Long id) { ... }
  Public List<Member> findAll() { ... }


}

Public class ItemRepository {

  @PersistentContext
  EntityManager em;


  Public void save(Item item) { ... }
  Public Item findOne(Long id) { ... }
  Public List<Item> findAll() { ... }
}

‘’’

순수하게 J2SE 환경에서 JPA를 사용하면 개발자가 직접 엔티티 매니저를 생성하고 트랜잭션도 관리해야 한다. 하지만 스프링이나 J2EE 컨테이너 환경에서 JPA를 사용하면 컨테이너가 제공하는 전략을 따라야 한다. 

## 스프링 컨테이너의 기본 전략