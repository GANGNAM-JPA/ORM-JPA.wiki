## 10.4 QueryDSL
+ JPA Criteria는 문자가 아닌 코드로 JPQL 작성
  + 문법 오류를 컴파일 단계에서 잡을 수 있다
  + IDE 자동완성 기능의 도움을 받을 수 있다
  + 너무 복잡하고 어렵다. JPQL이 어떻게 생성될지 파악하기 쉽지 않다
+ QueryDSL은 JPQL 빌더 역할을 하며 Criteria 대체 가능
  + 쉽고 간결하며 모양도 쿼리와 비슷하게 개발 가능
  + 오픈소스 프로젝트이며 JPA, JDBC, Hibernate Search 등 다양하게 지원
  + 데이터 조회에 기능이 특화되어 있다
  
### **10.4.1 QueryDSL 설정**
#### 필요 라이브러리(pom.xml)
+ querydsl-jpa : QueryDSL JPA 라이브러리
+ querydsl-apt : 쿼리 타입(Q)을 생성할 때 필요한 라이브러리

#### 환경설정
+ QueryDSL을 사용하려면 엔티티를 기반으로 쿼리 타입이라는 쿼리용 클래스를 생성해야 함
+ 쿼리 타입 생성용 플러그인을 pom.xml에 추가
  + 콘솔에서 `mvn compile`을 입력하면 outputDirectory에 지정한 target/generated-sources 위치에 QMember.java처럼 Q로 시작하는 쿼리 타입들이 생성

### **10.4.2 시작 - 예제**
+ QueryDSL 사용법 
  1. JPAQuery 객체를 생성. 이 때 엔티티 매니저를 생성자에 넘겨준다
  2. 사용할 쿼리 타입(Q) 생성. 생성자에는 별칭을 준다(JPQL에서 사용)

#### 기본 Q 생성
+ 쿼리 타입(Q)은 사용하기 편리하도록 기본 인스턴스를 보관하고 있다
+ 같은 엔티티를 조인하거나 같은 엔티티를 서브쿼리에 사용하면 같은 별칭이 사용되므로 이때는 별칭을 직접 지정해서 사용
  ``` java
    QMember qMember = new QMember("m");     // 직접 지정
    QMember qMember2 = QMember.member;      // 기본 인스턴스 사용
  ```
+ import static 기본 인스턴스를 사용시 코드를 더 간결하게 작성할 수 있다 - 예제

### **10.4.3 검색 조건 쿼리 - 예제**
+ where 절에는 and, or을 사용할 수 있다. 여러 검색 조건을 사용해도 된다(and 연산)
+ 쿼리 타입의 필드는 필요한 대부분의 메소드를 명시적으로 제공한다
+ where에서 사용되는 메소드 : between, contains, startsWith

### **10.4.4 결과 조회**
+ 쿼리 작성이 끝나고 결과 조회 메소드를 호출하면 실제 데이터베이스를 조회
+ uniqueResult(), list() 사용. 파라미터로 프로젝션 대상을 넘겨준다
+ 결과 조회 메소드
  + uniqueResult() : 조회 결과가 한 건일 때 사용. 결과가 없으면 null을 반환, 하나 이상이면 NonUniqueResultException 예외 발생
  + singleResult() : uniqueResult()와 같지만 결과가 하나 이상이면 처음 데이터를 반환
  + list() : 결과가 하나 이상일 때 사용. 결과가 없으면 빈 컬렉션을 반환
  
### **10.4.5 페이징과 정렬**
+ 정렬은 orderBy에 asc, desc를 사용
+ 페이징은 offset과 limit를 적절히 조합해서 사용. restrict()에 QueryModifiers를 파라미터로 사용해도 됨
+ listResults() : 전체 데이터 조회를 위한 count 쿼리를 한 번 더 실행하여 실제 페이징 처리시 검색된 전체 데이터 수를 알려준다. 그리고 반환하는 SearchResults 객체로 전체 데이터 수를 조회할 수 있다

``` java 
  QItem item = QItem.item;
  
  query.from(item)
    .where(item.price.gt(20000))
    .orderBy(item.price.desc(), item.stockQuantity.asc())
    .offset(10).limit(20)
    .list(item);
    
  QueryModifiers queryModifiers = new QueryModifiers(20L, 10L);     // limit, offset
  List<Item> list = query.from(item)
                        .restrict(queryModifiers)
                        .list(item);
```

### **10.4.6 그룹**
+ groupBy를 사용하고 having을 사용한다

### **10.4.7 조인**
+ innerJoin, leftJoin, rightJoin, fullJoin을 사용할 수 있다
+ JPQL의 on, 성능 최적화를 위한 fetch 조인도 사용할 수 있다
+ 첫 번째 파라미터에 조인 대상을 지정하고, 두 번째 파라미터에 별칭으로 사용할 쿼리 타입을 지정
  ``` sql
    join(order.member, member)
    
    leftJoin(order.orderItems, orderItem)
    .on(orderItem.count.gt(2))
    
    innerJoin(order.member, member).fetch()
    
    query.from(order, member)   // from 절에 여러 조인을 사용하는 세타 조인
  ```
  
### **10.4.8 서브 쿼리**
+ 서브 쿼리는 JPASubQuery를 생성해서 사용
+ 결과가 하나이면 unique(), 여러 건이면 list() 사용
  ``` sql
    QItem item = QItem.item;
    QItem itemSub = new QItem("itemSub");
    
    query.from(item)
        .where(item.in(new JPASubQuery().from(itemSub)
                    .where(item.name.eq(itemSub.name))
                    .list(itemSub)
        ))
        .list(item);
  ```
  
### **10.4.9 프로젝션과 결과 반환**
+ select 절에 조회 대상을 지정하는 것을 프로젝션이라 한다

#### 프로젝션 대상이 하나
+ 프로젝션 대상이 하나이면 해당 타입으로 반환한다

#### 여러 컬럼 반환과 튜플
+ 프로젝션 대상으로 여러 필드를 선택하면 QueryDSL은 기본으로 Tuple이라는 Map과 비슷한 내부 타입을 사용
+ 조회 결과는 tuple.get() 메소드에 조회한 쿼리 타입을 지정

#### 빈 생성
+ 쿼리 결과를 엔티티가 아닌 특정 객체로 받고 싶으면 빈 생성(Bean population) 기능 사용
+ 프로퍼티 접근, 필드 직접 접근, 생성자 사용
  ``` java
    QItem item = QItem.item;
    
    // 프로퍼티 접근
    List<ItemDTO> result = query.from(item)
                                .list(Projections.bean(ItemDTO.class, item.name.as("username"), item.price)); 
 
    // 필드 직접 접근
    List<ItemDTO> result = query.from(item)
                                .list(Projections.fields(ItemDTO.class, item.name.as("username"), item.price));
                                
    // 생성자 사용
    List<ItemDTO> result = query.from(item)
                                .list(Projections.constructor(ItemDTO.class, item.name, item.price));
  ```
  
#### DISTINCT
+ query.distinct().from(item)...
 
### **10.4.10 수정, 삭제 배치 쿼리**
+ JPQL 배치 쿼리와 같이 영속성 컨텍스트를 무시하고 데이터베이스를 직접 쿼리한다는 점에 유의
+ 수정 배치 쿼리는 JPAUpdateClause를, 삭제 배치 쿼리는 JPADeleteClause를 사용
``` java    
  QItem item = QItem.item;
  
  JPAUpdateClause updateClause = new JPAUpdateClause(em, item);
  long count = updateClause.where(item.name.eq("JPA책"))
                        .set(item.price, item.price.add(100))
                        .execute();
                        
  JPADeleteClause deleteClause = new JPADeleteClause(em, item);
  long count = deleteClause.where(item.name.eq("JPA책"))
                           .execute();
```

### **10.4.11 동적 쿼리**
+ BooleanBuilder를 사용하면 특정 조건에 따른 동적 쿼리를 편리하게 생성할 수 있다

``` java
  QItem item = QItem.item;
  
  BooleanBuilder builder = new BooleanBuilder();
  
  if(StringUtils.hasText("개발자")) {
    builder.and(item.name.contains("개발자"));
    builder.and(item.price.gt(10000));
  }
  List<Item> result = query.from(item)
                            .where(builder)
                            .list(item)
```

### **10.4.12 메소드 위임 - 예제**
+ 메소드 위임 기능을 사용하면 쿼리 타입에 검색 조건을 직접 정의할 수 있다
+ static(정적) 메소드를 만들고 `@QueryDelegate` 어노테이션 속성으로 기능을 적용할 엔티티를 지정한다. 정적 메소드의 첫 번째 파라미터에는 대상 엔티티의 쿼리 타입을 지정, 나머지는 필요한 파라미터를 정의
+ String, Date 같은 자바 기본 내장 타입에도 메소드 위임 기능 사용 가능

``` java
  public class ItemExpression {
    
    @QueryDelegate(Item.class)
    public static BooleanExpression isExpensive(QItem item, Integer price) {
        return item.price.gt(price);
    }
    
    @QueryDelegate(String.class)    // ext/java/lang에 QString 생성
    public static BooleanExpression isHelloStart(StringPath stringPath) {
        return stringPath.startsWith("Hello");
    }
  }
```

## 10.5 네이티브 SQL
+ JPQL은 표준 SQL이 지원하는 대부분의 문법과 SQL 함수들을 지원하지만 특정 데이터베이스에 종속적인 기능은 지원하지 않는다
  + 특정 데이터베이스만 지원하는 함수, 문법, SQL 쿼리 힌트
  + 인라인 뷰(from 절 서브쿼리), UNION, INTERSECT
  + 스토어드 프로시저
+ 특정 데이터베이스에 종속적인 기능을 지원하는 방법
  + 특정 데이터베이스만 사용하는 함수
    + JPQL에서 네이티브 SQL 함수 호출
    + 하이버네이트는 데이터베이스 방언에 각 데이터베이스에 종속적인 함수들을 정의. 직접 호출할 함수를 정의할 수도 있다
  + 특정 데이터베이스만 지원하는 SQL 쿼리 힌트
    + 하이버네이트를 포함한 JPA 구현체들이 지원
  + 인라인뷰, UNION, INTERSECT
    + 하이버네이트는 지원하지 않음. 일부 JPA 구현체들이 지원
  + 스토어드 프로시저
    + JPQL에서 호출 가능
  + 특정 데이터베이스만 지원하는 문법
    + 오라클의 CONNECT BY 같은 SQL 문법은 지원하지 않음. 이때 네이티브 SQL을 사용
+ 다양한 이유로 JPQL을 사용할 수 없을 때 SQL을 직접 사용할 수 있는 네이티브 SQL을 제공.
+ 네이티브 SQL을 사용하면 엔티티를 조회할 수 있고 JPA가 지원하는 영속성 컨텍스트의 기능을 그대로 사용할 수 있다
+ JDBC API를 직접 사용하면 단순히 데이터의 나열을 조회한다

### **10.5.1 네이티브 SQL 사용**
+ 네이티브 쿼리 API의 종류
  + 엔티티 조회
  + 값 조회
  + 결과 매핑 사용

#### 엔티티 조회
+ em.createNativeQuery(SQL, 결과 클래스)
+ JPQL 사용과 비슷하지만 실제 데이터베이스 SQL을 사용한다는 것과 위치기반 파라미터만 지원한다는 차이가 있다
+ 네이티브 SQL로 SQL만 직접 사용할 뿐이지 나머지는 JPQL을 사용할 때와 같다
+ 하이버네이트는 네이티브 SQL에 이름 기반 파라미터를 사용할 수 있다

#### 값 조회
+ em.createNativeQuery(SQL)
+ JPA는 조회한 값들을 Object[]에 담아서 반환한다. 영속성 컨텍스트가 관리하지 않는다

#### 결과 매핑 사용
+ em.createNativeQuery(SQL, String resultSetMapping)
+ 엔티티와 스칼라 값을 함께 조회하는 것처럼 매핑이 복잡해지면 `@SqlResultSetMapping`을 정의해서 결과 매핑을 사용해야 함
+ 쿼리 결과에서 id, age, name, team_id는 Member 엔티티와 매핑, order_count는 단순히 값으로 매핑

``` java
  // SQL
  String sql = "SELECT M.ID, AGE, NAME, TEAM_ID, I.ORDER_COUNT "
            + "FROM MEMBER M LEFT JOIN "
            + "(SELECT IM.ID, COUNT(*) AS ORDER_COUNT "
            + "FROM ORDERS O, MEMBER IM WHERE O.MEMBER_ID = IM.ID) I "
            + "ON M.ID = I.ID";
       
  // 매핑 정보          
  @Entity
  @SqlResultSetMapping(name = "memberWithOrderCount",
    entities = {@EntityResult(entityClass = Member.class)},
    columns = {@ColumnResult(name = "ORDER_COUNT")}
  )
  public class Member { ... }
```

+ `@FieldResult`를 사용해서 컬럼명과 필드명을 직접 매핑 가능. 엔티티 필드에 정의한 `@Column`보다 앞선다. `@FieldResult`를 한 번이라도 사용하면 전체 필드를 매핑해야 한다
+ 엔티티 조회시 컬럼명이 중복될 때도 `@FieldResult`를 사용

``` java
  // SQL
  String sql = "SELECT o.id AS order_id, o.quantity AS order_quantity, o.item AS order_item, i.name AS item_name "
                + "FROM Order o, Item i WHERE (order_quantity > 25) AND (order_item = i.id)"
            
  // 매핑 정보
  @SqlResultSetMapping(name = "OrderResults",
    entities = {
        @EntityResult(entityClass=com.acme.Order.class, fields = {
            @FieldResult(name="id", column="order_id"),
            @FieldResult(name="quantity", column="order_quantity"),
            @FieldResult(name="item", column="order_item")})},
    columns = {
        @ColumnResult(name="item_name")})
```

#### 결과 매핑 어노테이션
<img width="500" src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fk.kakaocdn.net%2Fdn%2FLs6et%2FbtqECv775bg%2FcRTXS3FNz15oOUGh5OtL21%2Fimg.png">

### **10.5.2 Named 네이티브 SQL**
+ JPQL처럼 네이티브 SQL도 Named 네이티브 SQL을 사용해서 정적 SQL을 작성할 수 있다
+ JPQL Named 쿼리와 같은 createNamedQuery 메소드를 사용한다(TypeQuery 사용 가능)
``` java
  @Entity
  @NamedNativeQuery(
        name = "Member.memberSQL",
        query = "SELECT ID, AGE, NAME, TEAM_ID "
            + "FROM MEMBER WHERE AGE > ?",
        resultClass = Member.class
  )
  public class Member { ... }
  
  // 엔티티 조회
  TypedQuery<Member> nativeQuery = em.createNamedQuery("Member.memberSQL", Member.class)
                                    .setParameter(1, 20);
```

+ Named 네이티브 SQL에서 결과 매핑 사용이 가능하다
``` java
  @Entity
  @SqlResultSetMapping(name = "memberWithOrderCount",
        entities = {@EntityResult(entityClass = Member.class)},
        columns = {@ColumnResult(name = "ORDER_COUNT")}
  )
  @NamedNativeQuery(
    name = "Member.memberWithOrderCount",
    query = "SELECT M.ID, AGE, NAME, TEAM_ID, I.ORDER_COUNT "
            + "FROM MEMBER M LEFT JOIN "
            + "(SELECT IM.ID, COUNT(*) AS ORDER_COUNT "
            + "FROM ORDERS O, MEMBER IM WHERE O.MEMBER_ID = IM.ID) I "
            + "ON M.ID = I.ID",
    resultSetMapping = "memberWithOrderCount"
  )
  public class Member { ... }
  
  // 엔티티 조회
  List<Object[]> resultList = em.createNamedQuery("Member.memberWithOrderCount")
                                .getResultList();
```

#### @NamedNativeQuery
<img width="600" src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fk.kakaocdn.net%2Fdn%2FoZQTi%2FbtqEACVkMRC%2FfuUEr3TOlxuhBbZfodkfa1%2Fimg.png">

+ 여러 Named 네이티브 쿼리를 선언하는 방법

  ``` 
    @NamedNativeQueries({
        @NamedNativeQuery(...),
        @NamedNativeQuery(...)
    })
  ```
  
### **10.5.3 네이티브 SQL XML에 정의**
+ XML에 정의할 때는 순서대로 `<named-native-query>`를 먼저 정의하고 `<sql-result-set-mapping>`을 정의해야 한다
+ 네이티브 SQL의 쿼리들은 대체로 복잡하고 라인수가 많아 XML을 사용하는 것이 편리하다
``` xml
  <entity-mappings ...>
    <named-native-query name="Member.memberWithOrderCountXml"
        result-set-mapping="memberWithOrderCountResultMap">
        <query> ... </query>
    </named-native-query>
    
    <sql-result-set-mapping name="memberWithOrderCountResultMap">
        <entity-result entity-class="jpabook.domain.Member"/>
        <column-result name="ORDER_COUNT"/>
    </sql-result-set-mapping>
  </entity-mappings>
```

### **10.5.4 네이티브 SQL 정리**
+ 네이티브 SQL도 JPQL을 사용할 때와 마찬가지로 Query, TypedQuery를 반환한다.
+ 페이징 처리와 같은 JPQL API를 그대로 사용할 수 있다
+ 네이티브 SQL은 JPQL이 자동 생성하는 SQL을 수동으로 직접 정의하는 것. JPA 제공 기능 대부분을 그대로 사용 가능
+ 네이티브 SQL은 관리하기 쉽지 않고 자주 사용시 특정 데이터베이스에 종속적인 쿼리가 많아져 이식성이 떨어진다
+ 표준 JPQL 사용 -> 하이버네이트 같은 JPA 구현체가 제공하는 기능 사용 -> 네이티브 SQL 순서로 사용 -> MyBatis...

### **10.5.5 스토어드 프로시저(JPA 2.1)**
#### 스토어드 프로시저 사용
+ em.createStoredProcedureQuery() 메소드에 사용할 스토어드 프로시저 이름을 입력
+ registerStoredProcedureParameter() 메소드를 사용해서 프로시저에서 사용할 파라미터를 순서, 타입, 파라미터 모드 순으로 정의
+ ParameterMode는 IN, INOUT, OUT, REF_CURSOR가 있다
+ 파라미터에 순서 대신 이름 사용도 가능

``` java
  // 순서 기반 파라미터
  StoredProcedureQuery spq = em.createStoredProcedureQuery("proc_multiply");
  spq.registerStoredProcedureParameter(1, Integer.class, ParameterMode.IN);
  spq.registerStoredProcedureParameter(2, Integer.class, ParameterMode.OUT);
  
  spq.setParameter(1, 100);
  spq.execute();
  
  Integer out = (Integer)spq.getOutputParameterValue(2);
  System.out.println("out = " + out);   // 결과 = 200
  
  // 이름 기반 파라미터
  StoredProcedureQuery spq = em.createStoredProcedureQuery("proc_multiply");
  spq.registerStoredProcedureParameter("inParam", Integer.class, ParameterMode.IN);
  spq.registerStoredProcedureParameter("outParam", Integer.class, ParameterMode.OUT);
    
  spq.setParameter("inParam", 100);
  spq.execute();
    
  Integer out = (Integer)spq.getOutputParameterValue("outParam");
  System.out.println("out = " + out);   // 결과 = 200
```

#### Named 스토어드 프로시저 사용
+ 스토어드 프로시저 쿼리에 이름을 부여해서 사용하는 것을 Named 스토어드 프로시저라 한다
+ `@NamedStoredProcedureQuery`로 정의하고 name 속성으로 이름을 부여
+ procedureName 속성에 실제 호출할 프로시저 이름을 적어준다
+ `@StoredProcedureParameter`를 사용해서 파라미터 정보를 정의
+ 둘 이상의 Named 스토어드 프로시저 사용시 `@NamedStoredProcedureQueries` 사용
+ XML에서 정의하는 방식도 가능

``` java
  @NamedStoredProcedureQuery(
        name = "multiply",
        procedureName = "proc_multiply",
        parameters = {
            @StoredProcedureParameter(name = "inParam", mode = ParameterMode.IN, type = Integer.class),
            @StoredProcedureParameter(name = "outParam", mode = ParameterMode.OUT, type = Integer.class)
        }
  }
  @Entity
  public class Member { ... }
```


## 10.6 객체지향 쿼리 심화
+ 벌크 연산 : 여러 데이터를 수정
+ JPQL과 영속성 컨텍스트
+ JPQL과 플러시 모드

### **10.6.1 벌크 연산**
+ 엔티티를 수정하려면 영속성 컨텍스트의 변경 감지 기능이나 병합을 사용하고, 삭제하려면 em.remove() 사용
+ 수백개 이상의 엔티티를 하나씩 처리하기에는 시간이 오래 걸린다
+ 벌크 연산을 사용하면 여러건을 한 번에 수정하거나 삭제가 가능하다
+ executeUpdate() 메소드로 벌크 연산의 영향을 받은 엔티티 건수를 반환
+ JPA 표준은 아니지만 하이버네이트는 INSERT 벌크 연산도 지원

``` java
  //UPDATE
  String qlString = "update Product p set p.price = p.price * 1.1 where p.stockAmount < :stockAmount";
  
  int resultCount = em.createQuery(qlString).setParameter("stockAmount", 10).executeUpdate();
  
  //DELETE
  String qlString = "delete from Product p where p.price < :price";
  
  int resultCount = em.createQuery(qlString).setParameter("price", 100).executeUpdate();
  
  //INSERT
  String qlString = "insert into ProductTemp(id, name, price, stockAmount) "
                    + "select p.id, p.name, p.price, p.stockAmount from Product p "
                    + "where p.price < :price";
    
  int resultCount = em.createQuery(qlString).setParameter("price", 100).executeUpdate();
```

#### 벌크 연산의 주의점 - 예제
+ 벌크 연산 사용시 영속성 컨텍스트를 무시하고 데이터베이스에 직접 쿼리한다는 점에 주의해야 한다
<img width="500" src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fk.kakaocdn.net%2Fdn%2Fb4deTW%2FbtqEz0hRLgM%2FhU6t2HN93XT8OOUIJ1NzB0%2Fimg.png">
<img width="500" src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fk.kakaocdn.net%2Fdn%2FYAeSi%2FbtqEA2eZqtM%2F5omPNErS6TuKYfciCzktIk%2Fimg.png">

+ 문제를 해결하는 방법
  + em.refresh() 사용하여 다시 조회하면 원하는 결과로 조회 가능하다
  + 벌크 연산을 먼저 실행하면 변경된 데이터로 조회가 된다. JPA와 JDBC를 함께 사용할 때도 유용하다
  + 벌크 연산 수행 후 영속성 컨텍스트를 초기화
+ 벌크 연산은 영속성 컨텍스트와 2차 캐시를 무시하고 데이터베이스에 직접 실행한다. 따라서 영속성 컨텍스트와 데이터베이스 간에 데이터 차이가 발생할 수 있으므로 주의해서 사용해야 한다

### **10.6.2 영속성 컨텍스트와 JPQL**
#### 쿼리 후 영속 상태인 것과 아닌 것
+ JPQL의 조회 대상은 엔티티, 임베디드 타입, 값 타입 같이 다양한 종류가 있다
+ JPQL로 엔티티를 조회하면 영속성 컨텍스트에서 관리되지만 엔티티가 아니면 영속성 컨텍스트에서 관리되지 않는다
+ 영속성 컨텍스트가 관리하지 않는 임베디드 타입은 조회해서 값을 변경해도 변경 감지에 의한 수정이 발생하지 않는다
+ 조회한 엔티티만 영속성 컨텍스트가 관리한다
  ``` sql
    select m from Member m  // 엔티티 조회(관리O)
    select o.address from Order o   // 임베디드 타입 조회(관리X)
    select m.id, m.username from Member m     // 단순 필드 조회(관리X)
  ```
  
#### JPQL로 조회한 엔티티와 영속성 컨텍스트
+ 영속성 컨텍스트에 이미 있는 엔티티를 다시 조회하면 JPQL로 데이터베이스에서 조회한 결과를 버리고 영속성 컨텍스트에 있던 엔티티를 반환한다(식별자 값을 사용해서 비교)
+ 왜 새로 조회한 엔티티를 버리고 기존 엔티티를 반환하는 것일까?
  + 새로운 엔티티를 영속성 컨텍스트에 하나 더 추가하기
    + 영속성 컨텍스트는 기본 키 값을 기준으로 엔티티를 관리하므로 동일 엔티티를 추가할 수 없다
  + 기존 엔티티를 새로 검색한 엔티티로 대체하기
    + 영속성 컨텍스트에 수정중인 데이터가 사라질 수 있으므로 위험하다
  + 기존 엔티티를 그대로 두고 새로 검색한 엔티티를 버린다
    + 영속성 컨텍스트는 엔티티의 동일성을 보장하므로
    
#### find() vs JPQL
+ em.find() 메소드는 엔티티를 영속성 컨텍스트에서 먼저 찾고 없으면 데이터베이스에서 찾는다. 엔티티가 영속성 컨텍스트에 있으면 메모리에서 바로 찾으므로 성능상 이점이 있다(1차 캐시)
+ JPQL은 항상 데이터베이스에 SQL을 실행해서 결과를 조회한다. 그 후 영속성 컨텍스트에 이미 조회한 같은 엔티티가 있으면 영속성 컨텍스트에 있는 기존 엔티티를 반환한다

### **10.6.3 JPQL과 플러시 모드**
+ 플러시는 영속성 컨텍스트의 변경 내역을 데이터베이스에 동기화하는 것이다
+ JPA는 플러시가 일어날 떄 영속성 컨텍스트에 등록, 수정, 삭제한 엔티티를 찾아서 INSERT, UPDATE, DELETE SQL을 만들어 데이터베이스에 반영한다
+ 플러시를 호출하려면 em.flush()를 직접 호출하거나 플러시 모드에 따라 커밋 직전이나 쿼리 실행 직전에 자동으로 플러시가 호출된다(em.setFlushMode(FlushModeType.AUTO))
+ 플러시 모드는 FlushModeType.AUTO가 기본값이다. JPA는 트랜잭션 커밋 직전이나 쿼리 실행 직전에 자동으로 플러시를 호출

#### 쿼리와 플러시 모드
+ JPQL은 영속성 컨텍스트에 있는 데이터를 고려하지 않고 데이터베이스에서 데이터를 조회한다
+ JPQL 실행 전 영속성 컨텍스트의 내용을 데이터베이스에 반영해야 한다. FlushModeType.COMMIT으로 설정시 쿼리시 플러시를 하지 않으므로 의도하지 않은 결과가 발생할 수 있다

#### 플러시 모드와 최적화
+ FlushModeType.COMMIT은 데이터 무결성에 심각한 피해를 줄 수 있지만 플러시가 자주 일어나는 상황에서 플러시 횟수를 줄여 성능을 최적화 할 수 있다는 장점이 있다
+ JPA를 통하지 않고 JDBC로 쿼리를 직접 실행하면 JPA는 JDBC가 실행한 쿼리를 인식할 방법이 없다. 이때는 JDBC로 쿼리를 실행하기 직전 em.flush()를 호출해서 영속성 컨텍스트의 내용을 데이터베이스에 동기화하는 것이 안전하다

## 10.7 정리
1. JPQL은 SQL을 추상화해서 특정 데이터베이스 기술에 의존하지 않는다
2. Criteria나 QueryDSL은 JPQL을 만들어주는 빌더 역할을 할 뿐이므로 핵심은 JPQL을 잘 알아야 한다
3. Criteria나 QueryDSL을 사용하면 동적으로 변하는 쿼리를 편리하게 작성할 수 있다
4. Criteria는 JPA가 공식 지원하는 기능이지만 직관적이지 않고 사용하기에 불편하다. 반면에 QueryDSL은 JPA가 공식 지원하는 기능은 아니지만 직관적이고 편리하다
5. JPA도 네이티브 SQL을 제공하므로 직접 SQL을 사용할 수 있다. 하지만 특정 데이터베이스에 종속적인 SQL을 사용하면 다른 데이터베이스로 변경하기 쉽지 않다. 따라서 최대한 JPQL을 사용하고 그래도 방법이 없을 때 네이티브 SQL을 사용하자
6. JPQL은 대량에 데이터를 수정하거나 삭제하는 벌크 연산을 지원한다