> 자바 ORM 표준 JPA 프로그래밍 12장을 요약한 내용 입니다.

# 스프링 데이터 JPA

대부분의 데이터 접근 계층은 일명(CRUD)로 불리는 유사한 등록, 수정, 삭제, 조회 코드를 반복해서 개발해야 한다. Jpa를 사용해서 개발할때도 이와 같은 문제가 반복 된다

```java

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
  Public Member findByUsername(String username) { ... }

}

```

스프링 데이터 jpa는 스프링 프레임워크에서 jpa를 편리하게 사용할 수 있도록 지원하는 프로젝트다.

이 프로젝트는 데이터 접근 계층을 개발할 때 지루하게 반복되는 crud 문제를 해결했다.  Curd처리를 위해 공통된 인터페이스를 제공한다. 그리고 레포지토리를 개발할 때 인터페이스만 작성하면 실행 시점에 jpa가 동적으로 구현 객체를 생성해 주입해준다. **따라서 데이터 접근 계층을 개발할 대 구현 클래스 없이 인터페이스만 작성해도 개발을 완료할 수 있다**

```java

public interface MemberRepository extends JpaRepository<Member, Long> {
  Member findByUsername(String username);
}

public interface ItemRepository extends JpaRepository<Item, Long> {

}


```


![image](https://user-images.githubusercontent.com/19490925/84344727-83c86e80-abe6-11ea-9d6f-54cb7b7e1bcd.png)

일반적인 Curd기능은 jpaRepository 인터페이스가 공통으로 제공하므로 문제가 없다. 

하지만 findByUsername처럼 직접 작성한 메서드는 어떻게 해야 될까? 

놀랍게도 JPA는 메소드 이름을 분석해 다음 JPQL을 실행한다.


select m from Member m where username =:username


### 스프링 데이터 프로젝트


스프링 데이터 JPA는 스프링 데이터 프로젝트의 하위 프로젝트 중 하나다. 

![image](https://user-images.githubusercontent.com/19490925/84345075-592ae580-abe7-11ea-8837-a7ccc7c6c1d6.png)


스프링 데이터spr,ng Data 프로젝트는 JPA, 몽고DB, NE04J, REDIS, HADOOP  GEMFIRE 같은 다양한 데이터 저장소에 대한 접근을 추상화해서 개발자 편의를 제공하고 지루하게 반복하는 데이터 접근 코드를 줄여준다.

여기서 스프링 데이터 JPA프로젝트는 JPA에 특화된 기능을 제공한다. 스프링 프레임워크와 JPA를 함께 사용한다면 스프링 데이터 JPA의 사용을 적극 추천한다.

### 스프링 데이터 JPA 설정

### 공통 인터페이스 기능

스프링 데이터 JPA는 간단한 CRUD 기능을 공통으로 처리하는JpaRepository 인터페이스를 제공한다. 스프링 데이터 JPA를 사용하는 가장 단 순한 방법은 이 인터페이스를 상속받는 것이다. 그리고 제네릭에 엔티티 클래스와 엔티티 클래스가 사용하는 식별자 타입을 지정하면 된다.

```java

public interface JpaRepository<T, Id extends Serializable> extends PagingAndSortingRepository<T, ID> {
  ...
}

public interface MemberRepository extends JpaRepository<Member, Long> {
  
} 


```

JpaRepository의 인터페이스 구조를 살펴보자.


![image](https://user-images.githubusercontent.com/19490925/84346166-5382cf00-abea-11ea-8140-96f92ab674fd.png)



위 그림을 보면 윗부분에 스프링 데이터 모듈이 있고 그 안에 Repository, CrudRepos1tory, PagingAndSortingRepositry가 있는데 이것은 스프링 데이터 프로젝트가 공통으로 사용하는 인터페이스다. 스프링 데이터 JPA가 제공하는 JpaRepository 인터페이스는 여기에 추가로JPA에 특화된 기능을 제공한다. 참고로 T는 엔티티, ID는 엔티티의 식별자 타입, s는 엔티 티와 그 자식 타입을 뜻한다. 


주요 메소드


* save(S) : 새로운 엔티티는 저장하고 이미 있는 엔티티는 수정한다.
* delete(T) : 엔티티 하나를 삭제한다. 내부에서  EntityManager.remove()를 호출한다
* findOne(ID) : 엔티티 하니를 조회한다. 내부에서 EntityManager.find()를 호출 한다.
* getOne(ID): 엔티티를 프록시로 조회한다. 내부에서 EntityManager.getReference()를 호출한다.
* findAll() : 모든 엔티티를 조회한다. 정렬(sort)이나 페이지(pageab1e) 조건을 파라미터로 제공할 수 있다.

**참고
[getOne vs findOne](https://medium.com/@circlee7/jpa-getone-id-findone-id-aa9676dc666d)


save(S) 메소드는 엔티티에 식별자 값이 없으면(null이면) 새로운 엔티티로 판단해서 EntityManager.persist()를 호출하고 식별자 값이 있으면 이미 있는 엔티티로 판단해서 EntityManager.merge () 를 호출한다. 필요하다면 스프링 데이터 JPA의 기능을 확장해서 신규 엔티티 판단 전략을 변경할 수 있다. JpaRepository 공통 인터페이스를 사용하면 일반적인 CRUD를 해결할 수 있다. 


### 쿼리 메소드 기능








## 스프링 컨테이너의 기본 전략