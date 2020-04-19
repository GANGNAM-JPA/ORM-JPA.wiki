# [수정중] 엔티티 매핑 (121페이지)

JPA를 사용하는데 **가장 중요한 일은 엔티티와 테이블을 정확히 매핑**하는 것. 따라서 매핑 **어노테이션을 숙지**하고 사용해야 한다.

+ JPA에서 크게 4가지 분류의 매핑 어노테이션 제공
  + 객체와 테이블 매핑 @Entity, @Table
  + 기본 키 매핑 @Id
  + 필드와 컬럼 매핑 @Column
  + 연관관계 매핑 @ManyToOne, @JoinColumn

## 4.1 @Entity (123페이지)

DB의 테이블과 매핑할 클래스를 JPA가 관리할 수 있게 지정해주는 어노테이션

+ 사용가능 속성

  ![](https://bit.ly/34JbKOe)

+ 주의사항
  + 기본 생성자는 필수(파라미터가 없는 public 또는 protected 생성자).
이유 : JPA가 엔티티 객체를 생성할 때 기본 생성자를 사용한다.
  + final 클래스，enum, interface, inner 클래스에는 사용할 수 없다.
  + 저장할 필드에 final을 사용하면 안 된다.

## 4.2 @Table
엔티티와 매핑할 **테이블을 지정**한다.

+ 속성

  ![](https://bit.ly/2RHpxzx)

<br/>

## 4.3 다양한 매핑사용 (124페이지)

JPA 시작하기 장에서 개발하던 회원관리 프로그램에 **다음 요구사항이 추가**될 때 어떻게 회원 엔티티에 기능을 추가할까?
1. 회원은 일반 회원과 관리자로 구분해야 한다.
2. 회원 가입일과 수정일이 있어야 한다.
3. 회원을 설명할 수 있는 필드가 있어야 한다. 이 필드는 길이 제한이 없다.

+ BEFORE

```java 

@Entity
@Table(name="MEMBER")
public class Member {

    @Id
    @Column(name = "ID")
    private String id;

    @Column(name = "NAME")
    private String username;

    private Integer age;

    //Getter, Setter
    . . .
}

```

+ AFTER

```java 

@Entity
@Table(name="MEMBER")
public class Member {

	@Id
	@Column(name = "ID")
	private String id;

	@Column(name = "NAME")
	private String username;

	private Integer age;

	@Enumerated(EnumType.STRING)
	private RoleType roleType; //일반 회원과 관리자로 구분

	@Temporal(TemporalType.TIMESTAMP)
	private Date createdDate;  // 회원 가입일

	@Temporal(TemporalType.TIMESTAMP)
	private Date lastModifiedDate;  // 수정일

	@Lob // 길이 제한이 없다.
	private String description; 

	//Getter, Setter
 	. . .
}
```
```java 
package jpabook.start;

public enum RoleType {
	ADMIN, USER
}
```

<br/>

## 4.4 데이터베이스 스키마 자동생성 (125페이지)
지금까지는 테이블을 먼저 생성하고 엔티티를 만들었지만 데이터베이스 스키마 자동생성 사용해서 엔티티를 만들고 테이블은 자동생성 되도록 해보자.

> 사용 이유 - 클래스의 매핑 정보를 보면 어떤 테이블에 어떤 컬럼을 사용하는지 알 수 있다.

+ persistence.xml 수정->애플리케이션 실행 시점에 DB 테이블 자동 생성을 위하여 아래추가
```xml
<property name="hibernate.hbm2ddl.auto" value="create">
```

+ 콘솔에서 실행된 SQL문을 보기위해 설정
```xml
<property name="hibernate.show_sql" value="tre">
```

+ 실행된 SQL 확인 
<img src="https://bit.ly/2KeFaud">


> 언제 스키마 자동 생성 사용? - 객체와 테이블을 매핑하는데 익숙하지 않을 때 사용



+ hibernate.hbm2ddl.auto 속성
<img src="https://bit.ly/2z9kAJB">

+ 주의사항
<img src="https://bit.ly/2KeeDxm">

+ `참고`
 자바 언어는 관례상 roleType과 같이 카멜(Camel) 표기법을 주로 사용하고. 데이터베이스는 관례상 rolejype과 같이 언더스코어(_)를 주로 사용한다. 앞서 살펴본 Member 엔티티를 이렇게 매핑하려면 @Column.name 속성을 명시적으로 사용해서 이름을 지어주어야 한다. 다음과 같이 매핑.
```java
@Column (name="role_type") 
String roleType 
```
이것도 귀찮을시 persistence.xml에 naming_strategy 추가하면 자동으로 엔티티명 보고 DB에 컬럼생성시 자동으로 언더스코어 표기법으로 매핑
```xml
<property name="hibernate.ejb.naming_strategy" value="org.hibernate.cfg. ImprovedNamingStrategy** />
```

<br/>

## 4.5 DDL 생성기능 (129페이지)

### 회원이름이 필수 입력되야 하고, 10자를 초과불과 제약조건을 추가해보자.

+ before
```java
    @Column(name = "NAME")
    private String username;
```

+ after
```java
    @Column(name = "NAME", nullable = false, length = 10) //추가 
    private String username;
```

### 유니크 제약조건 만들기
```java
@Table(name="MEMBER", 
    uniqueConstraints = {@UniqueConstraint( 
        name = "NAME_AGE_UNIQUE", 
        columnNames = {"NAME", "AGE"})}
       )
public class Member {
    // 생략
}
```
+ 자동으로 유니크 제약조건이 생성된 쿼리 확인
<img src="8">

> 사용 이유 - 애플리케이션 개발자가 엔티티만 보고도 손쉽게 다양한 제약 조건을 파악 가능

<br/>

## 4.6 기본 키 매핑 (131페이지)

```java
@Entity
public class Member {

    @Id 
    @Column(name = "ID")
    private String id;
    . . .
}
```

지금까지 기본키를 @Id를 사용해서 애플리케이션에서 직접 할당했다. 기본 키를 애플리케이션에서 직접 할당하는 대신에 **데이터베이스(MySQL - 오토 인크리멘트, Oracle - 시퀀스 오브젝트)가 생성해주는 값을 사용하려면* 어떻게 매핑해야 할까?**

### 기본키 생성 전략
+ 직접할당 - 기본키를 애플리케이션에서 직접 할당한다.
+ 자동생성
  + IDENTITY - 기본 키 생성을 데이터베이스에 위임한다.
  + SEQUENCE - 데이터베이스 시퀀스를 사용해서 기본 키를 할당한다.
  + TABLE  - 키 생성 테이블을 사용한다.

+ 생성전략이 이렇게 다양한 이유는 데이터베이스 벤더마다 지원하는 방식이 다르기 때문이다. 예를들어, 오라클데이터베이스는 시퀀스를 제공하지만 MySQL은 시퀀스를 제공하지 않는다.

+ 기본 키를 직접 할당하려면 @Id만 사용하면 되고，자동 생성 전략을 사용하려면 @Id에 @GeneratedValue를 추가하고 원하는 키 생성 전략을 선택하면 된다.

```java
@Entity
public class Member {

    @Id @GeneratedValue
    @Column(name = "ID")
    private String id;
    . . .
}
```

### 4.6.1 기본키 직접할당 전략 
기본 키 직접 할당 전략은 em.persist()로 엔티티를 저장하기 전에 애플리케이션에서 기본 키를 직접 할당하는 방법이다.

### 4.6.2 IDENTTITY 전략
기본 키 생성을 데이터베이스에 위임하는 전략이다. 주로 MySQL, PostgreSQL, SQL Server, DB2에서 사용한다. 예를 들어 MySQL의 AUTO_INCREMENT 기능은 데이터베이스가 기본 키를 자동으로 생성해준다.

```sql
CREATE TABLE BOARD (
   ID INT NOT NULL AUTO_INCREMENT PRIMARY KEY,
   DATA VARCHAR(255)
)
```

```java
@Entity
public class Board {
   @Id
   @GeneratedValue(strategy = GenerationType.IDENTITY)
   private Long id;
   . . .
}
```
```java
//IDENTITY 사용
private static void logic(EntityManager em) {
   Board board = new Board();
   em.persist(board);
   System.out.println("board.id = " + board.getld());
}
```

### 4.6.3 SEQUENCE 전략
데이터베이스 시퀀스는 유일한 값을 순서대로 생성하는 특별한 데이터베이스 오브젝트다. SEQUENCE 전략은 이 시퀀스를 사용해서 기본 키를 생성한다. 이 전략은 시퀀스를 지원하는 오라클，PostgreSQL, DB2, H2 데이터베이스에서 사용할 수 있다.

```sql
CREATE TABLE BOARD (
   ID BIGINT NOT NULL PRIMARY KEY,
   DATA VARCHAR(255)
)

//시퀀스 생성
CREATE SEQUENCE BOARD_SEQ START WITH 1 INCREMENT BY 1;
```
```java
@Entity
@SequenceGenerator(
  name = "BOARD_SEQ_GENERATOR"
  sequenceName = "BOARD_SEQ", //매핑할 데이터베이스 시퀀스 이름
  initialvalue = 1, allocationsize = 1)
public class Board {
   @Id @GeneratedValue(strategy = GenerationType.SEQUENCE, generator = "BOARD_SEQ_GENERATOR")
   private Long id;
   . . .
}
```
#### @SequenceGenerator
| 속성 | 기능 | 기본값 |
| ----------- | ----------- | ----------- |
| name |  식별자 생성기 이름  | 필수 |
| sqeuenceName | 데이터베이스에 등록되어 있는 시퀀스 이름 | hibernate_sequence |
| initialvalue | DDL 생성 시에만 사용됨, 시권스 DDL을 생성할 때 처음 시작하는 수를 지정한다.  | 1 |
| allocationSize |  시퀀스 한 번 호출에 증가하는 수（성능 최적화에 사용됨）  | 50 |
| catalog, schema  | 데이터베이스 catalog, schema 이름 |  |


### 4.6.4 TABLE 전략


### 4.6.5 AUTO 전략


### 4.6 정리
- 직접 할당: em.persist () 를 호출하기 전에 애플리케이션에서 직접 식별자 값을 할당해야 한다. 만약 식별자 값이 없으면 예외가 발생한다
- SEQUENCE： 데이터베이스 시퀀스에서 식별자 값을 획득한 후 영속성 컨텍스트에 저장한다.
- TABLE： 데이터베이스 시퀀스 생성용 테이블에서 식별자 값을 획득한 후 영속성 컨텍스트에 저장한다.
- IDENTITY： 데이터베이스에 엔티티를 저장해서 식별자 값을 획득한 후 영속성 컨텍스트에 저장한다(IDENTITY 전략은 테이블에 데이터를 저장해야 식별자 값을 획득할 수 있다).

<br/>

## 4.7 필드와 컬럼 매핑 (145페이지)

### 4.7.1 @Column

### 4.7.2 @Enumerated

### 4.7.3 @Temporal

### 4.7.4 @Lob

### 4.7.5 @Transient

### 4.7.6 @Access 

<br/>

## 4.8 정리
 이 장을 통해 **객체와 테이블 매핑**，**기본 키 매핑**，**필드와 컬럼 매핑**에 대해 알아보았다. 그리고 데이터베이스 **스키마 자동 생성하기 기능**도 알아보았는데，이 기능을 사용하면 엔티티 객체를 먼저 만들고 테이블은 자동으로 생성할 수 있다. JPA는 다양한 기본 키 매핑 전략을 지원한다. 기본 키를 애플리케이션에서 직접 할당하는 방법부터 데이터베이스가 제공하는 기본 키를 사용하는 SEQUENCE,
IDENTITY, TABLE 전략에 대해서도 알아보았다. **이 장에서 다룬 회원 엔티티는 다른 엔티티와 관계가 없다. 회원이 특정 팀에 소속해야 한다면 어떻게 해야 할까?** 다음 장을 통해 연관관계가 있는 엔티티들을 어떻게 매핑하는지 알아보자.

<br/>

## [실전 예제] 요구사항 분석과 기본 매핑




| First Header  | Second Header |
| ----------- | ----------- |
| Content Cell      |   Content Cell  |
| Content Cell  | Content Cell  |










