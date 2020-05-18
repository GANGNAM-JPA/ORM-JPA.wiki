# 10.1 객체지향 쿼리

### 전 챕터 사용방식

- 식별자로 조회 EntityManager.find()
- 객체 그래프 탐색 (예: a.getB().get(O)) 

 
나이가 30살 이상인 회원을 모두 검색하고 싶다면 좀 더 현실적이고 복잡한 검색 방법이 필요


## 미리보기

### 객체지향 쿼리 종류 
아래 없어도 될거 같음...
1. JPQL
  + 엔티티 객체를 조회하는 객체지향 쿼리
  + JPQL은 SQL을 추상화해서 특정 데이터베이스에 의존 X
  + 엔티티 직접 조회，묵시적 조인，다형성 지원으로 SQL보다 코드가 간결
2. Criteria
  + JPA을 생성하는 빌더 클래스
  + 프로그래밍 코드로 JPQL을 작성
  + 런타임 시점 아닌 컴파일 시점에 오류를 발견할
  + IDE를 사용하면 코드 자동완성을 지원
  + 동적 쿼리를 작성하기 편리
3. QueryDSL
  + JPA을 생성하는 빌더 클래스
  + 저자 Criteria보다 QueryDSL을 선호
  + 어노테이션 프로세서를 사용해서 쿼리 전용 클래스를 만들어 한다.
4. Native SQL
  + JPQL이 지원하지 않는 기능도 있다. 이때는 네이티브 SQL을 사용
5. JDBC 직접 사용，SQL 매퍼 프레임워크(마이바티스) 사용
  + 언제쓰는가? 궁금...
  + 강제로 플러시 필요(이유-JPA 우회에서 쿼리)하다. 안그럼

```java
------------- 유저이름이 KIM인 멤버만 뽑아내보자. ------------
----------------------------------------------------------
1. JPQL 
String jpql = "select m from Member as m where m.username = 'kim'";
List<Member> resultList = em.createQuery(jpql, Member.class).getResultList();
----------------------------------------------------------
2. Creteria 쿼리 
CriteriaBuilder cb = em.getCriteriaBuilder();
CriteriaQuery<Member> query = cb.createQuery(Member.class);

Root<Member> m = query.from(Member.class);

CriteriaQuery<Member> cq =
	query.select(m).where( cb.equal(m.get("username"), "kim") );
List<Member> resultList = em.createQuery(cq).getResultList();
----------------------------------------------------------
3. QueryDSL 
JPAQuery query = new JPAQuery(em);
QMember member = QMember.member;
List<Member> members =
	query.from(member).where(member.username.eq("kim")).list(member);
----------------------------------------------------------
4. Native SQL
String sql = "SELECT ID, AGE, TEAM_ID, NAME FROM MEMBER WHERE NAME = 'kim'";
List<Member> resultList =
	em.createNativeQuery(sql, Member.class).getResultList();
```


# 10.2 JPQL
![UML과 ERD](https://gblobscdn.gitbook.com/assets%2F-M7KQQ2ZLP5HVNbeQNZi%2F-M7_OctblBX79rojJrUS%2F-M7_Qinp1926awahT2l9%2Fimage.png?alt=media&token=46ac7dc5-688e-477d-8eec-a610029a36d1)
- 
  - Address는 임베디드 타입인데 이것은 값 타입이므로 UML에서 스테레오 타입을 사용해 <<Value>> 로 정의
  - 주문에 제품 한종류만 담을 수 있고, 한종류 제품 여러개 가능. JPQL 이해목적으로 단순화.


### 시작하기 전에 JPQL의 특징 정리
- 객체지향 쿼리이기 때문에, 테이블을 대상으로 쿼리하는 것이 아니라 엔티티 객체를 대상으로 쿼리한다.
- SQL을 추상화해서 특정 데이터베이스 SQL에 의존하지 않는다.

## 10.2.1 기본 문법과쿼리 API - JPQL 
- INSERT문만 은 없다. persist() 사용.
- JPQL에서 UPDATE, DELETE = 벌크 연산, 10.6절에서 설명
- 대소문자 구분, 다만,  SELECT, FROM, AS 같은 JPQL 키워드는 대소문자를 구분 X
- 클래스 명이 아니라 엔티티명
- JPQL은 별칭을 필수(Alias=Identification variable)

```sql
SELECT m.username FROM Member m; -- O
SELECT username FROM Member m; -- X
```
### TypeQuery, Query
- 작성한 JPQL을 실행하려면 쿼리 객체 필요
- 반환할 타입을 명확하게 지정할 수 있으면, TypeQuery 객체
- 지정할 수 없으면, Query 객체를 사용

#### TypeQuery 예제
```java
TypedQuery<Meniber> query =
      em.createQuery ("SELECT m FROM Member m" , Member.class) ;
List<Member> resultList = query.getResultList();
for (Member member : resultList) {
   System.out.printin("member = ” + member);
}
```
#### Query 예제
  - 2개 반환(username, age)으로 조회대상 타입이 명확하지 않음.
```java
Query query =
      em.createQuery (" SELECT m.username, m.age from Mennber m") ; 
List resultList = query.getResultList();
for (Object o : resultList) {
   Object [] result = (Object []) o; //결과가둘 이상이면 Object [] 반환
   System.out.printin("username = " + result[0]);
   System.out.printin("age = " + result[1]);
}
```
- 타입을 변환할 필요가 없는 TypeQuery를 사용하는 것이 더 편리
- **query.getResultList()**: 결과를 예제로 반환. 결과가 없으면 빈 컬렉션을 반환
- **query.getSingleResult()**: 결과가 정확히 하나일 때 사용
  - 결과가 없으면 `NoResultException` 예외가 발생한다.
  - 결과과 1 개보다 많으면 `NonUniqueResultException` 예외가 발생한다.


## 10.2.2 파라미터 바인딩 - JPQL 

```java
// 이름 기준파라미터
String usernameParam = "Userl";
TypedQuery<Member> query =
em.createQuery("SELECT m FROM Member m where m.username = :username",
Member.class);
query.setParameter("username", usernameParam);
List<Member> resultList = query.getResultList();

// 위치 기준파라미터
List<Member> members =
em.createQuery("SELECT m FROM Member m where m.username = :username",
Member.class)
.setParameter("username", usernameParam)
.getResultList();
```
- 이름 기준 파라미터 바인딩 방식을 사용하는 것이 더 명확
- SQL 인젝션 공격 대응책
  - 위험코드 "select m from Member m where m.username = '" + usernameParam + "'"


## 10.2.3  프로젝션 - JPQL 


## 10.2.4 페이징 API - JPQL 


## 10.2.5 집합과정렬 - JPQL 
## 10.2.6 JPQL 조인 - JPQL 
## 10.2.7 페치 조인 - JPQL 
## 10.2.8 경로표현식 - JPQL 
## 10.2.9 서브 쿼리 - JPQL 
## 10.2.10 조건식 - JPQL 
## 10.2.11 다형성쿼리 - JPQL 
## 10.2.12 사용자 정의 함수 호출(JPA 2.1) - JPQL 
## 10.2.13 기타정리 - JPQL 
## 10.2.14 엔티티 직접 사용 - JPQL 
## 10.2.15 Named Query: 정적쿼리 - JPQL 

<br>

# 10.3 Criteria 쿼리 
## 10.3.1 기초 - Criteria 
## 10.3.2 쿼리 생성 - Criteria 
## 10.3.3 조회 - Criteria 
## 10.3.4 집합 - Criteria 
## 10.3.5 정렬 - Criteria 
## 10.3.6 조인 - Criteria 
## 10.3.7 서브쿼리 - Criteria 
## 10.3.8 IN 식 - Criteria 
## 10.3.9 CASE 식 - Criteria 
## 10.3.10 파라미터 정의 - Criteria 
## 10.3.11 네이티브 함수 호출 - Criteria 
## 10.3.12 동적 쿼리 - Criteria 
## 10.3.13 함수정리 - Criteria 
## 10.3.14 메타모델 API - Criteria 

<br>

# 10.4 QueryDSL 
## 10.4.1 설정 - QueryDSL 
## 10.4.2 시작 - QueryDSL 
## 10.4.3 검색조건 쿼리 - QueryDSL 
## 10.4.4 결과 조회 - QueryDSL 
## 10.4.5 페이징과 정렬 - QueryDSL 
## 10.4.6 그룹 - QueryDSL 
## 10.4.7 조인 - QueryDSL 
## 10.4.8 서브 쿼리 - QueryDSL 
## 10.4.9 프로젝션과 결과 반환  - QueryDSL 
## 10.4.10 수정, 삭제 배치 쿼리  - QueryDSL 
## 10.4.11 동적 쿼리 - QueryDSL 
## 10.4.12 메소드 위임 - QueryDSL 
## 10.4.13 정리 - QueryDSL 

# 10.5 Native SQL 
## 10.5.1 사용 - Native SQL 
## 10.5.2 Named Native SQL 
## 10.5.3 XML에 정의
## 10.5.4 정리 
## 10.5.5 Stored Procedure(JPA 2.1)

<br>

# 10.6 객체지향 쿼리 심화
## 10.6.1 벌크연산
## 10.6.2 영속성컨택스트와 JPQL
## 10.6.3 find() vs JPQL 
## 10.6.4 JPQL과 플러시 모드 

<br>

# 10.7 정리
## :star: 정리 
- JPQL은 SQL을 추상화해서 특정 DB에 종속되지 않는다.
- Creteria나 QueryDQL은 JPQL을 만들어주는 비럳 역할을 할 뿐이므로 JPQL을 잘 알아야 한다.
- Creteria나 QueryDQL 를 사용하면 동적으로 변하는 쿼리 작성 가능
- Creteria  -> JPA지원 O, 직관적 X
- QueryDSL -> JPA지원 X 직관적 O
- JPA도 Native SQL을 지원하나 DBMS 변경시 SQL 작성 규칙이 다르면, 쿼리 모두 수정해야 되는 상황. 최대한 JPQL 사용.
- JPQL -> 대량 데이터 수정 삭제하는 벌크연산 지원