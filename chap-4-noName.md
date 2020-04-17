# [수정중] 엔티티 매핑

JPA를 사용하는데 가장 중요한 일은 **엔티티와 테이블을 정확히 매핑**하는 것. 따라서 매핑 **어노테이션을 숙지**하고 사용해야 한다.

+ JPA에서 크게 4가지 분류의 매핑 어노테이션 제공
  + 객체와 테이블 매핑 @Entity, @Table
  + 기본 키 매핑 @Id
  + 필드와 컬럼 매핑 @Column
  + 연관관계 매핑 @ManyToOne, @JoinColumn

**필드와 컬럼 매핑**에는 여러 어노테이션이 있어 **4.7장**에 정리를 해두었다.

XML로 설정을 하는 법도 있으나 **어노테이션을 사용**하는 쪽이 쉽고 **직관적**이라 책에서는 어노테이션 사용하였다.

## 4.1 @Entity

DB의 테이블과 매핑할 클래스를 JPA가 관리할 수 있게 지정해주는 어노테이션

+ 사용가능 속성
![](https://bit.ly/34JbKOe)
  + name -> 
보통 기본값인 클래스 이름을 사용하나 다른 패키지에 이름이 같은 엔티티가 있을 경우 충돌하지 않게 이름 지정.
설정하지 않으면 클래스 이름 그대로 사용

> Q. 한개 밖에 없나?

+ 주의사항
  + 기본 생성자는 필수(파라미터가 없는 public 또는 protected 생성자).
이유 : JPA가 엔티티 객체를 생성할 때 기본 생성자를 사용한다.
  + final 클래스，enum, interface, inner 클래스에는 사용할 수 없다.
  + 저장할 필드에 final을 사용하면 안 된다.

## 4.2 @Table
엔티티와 매핑할 **테이블을 지정**한다.

+ 속성
  ![](https://bit.ly/2RHpxzx)
  + name 매핑할 테이블 이름
  + catalog catalog  기능이 있는 데이터베이스에서 catalog를 매핑
  + schema schema  기능이 있는 데이터베이스에서 schema를 매핑
  + uniqueConstraints  DDL 생성 시에 유니크 제약조건을 만든다. 2개 이상의 복합
유니크 제약조건도 만들 수 있다. 참고로 이 기능은 스키마 자동 생성 기능을 사용해서 DDL을 만들 때만 사용된다.

## 4.3 다양한 매핑사용

만들어보기
시작하기 장에서 개발하던 회원관리 프로그램에 다음 요구사항이 추가될 때 어떻게 회원 엔티티에 기능을 추가할까?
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

<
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
	private String description; 0

	//Getter, Setter
 	. . .
```
```java 
package jpabook.start;

public enum RoleType {
	ADMIN, USER
}
```




## 4.4 데이터베이스 스키마 자동생성
지금까지는 테이블을 먼저 생성하고 엔티티를 만들었지만 **데이터베이스 스키마 자동생성** 사용해서 엔티티를 만들고 테이블은 자동생성 되도록 해보자.

사용 이유 - 클래스의 매핑 정보를 보면 어떤 테이블에 어떤 컬럼을 사용하는지 알 수 있다.

persistence.xml 수정->애플리케이션 실행 시점에 DB 테이블 자동 생성을 위하여 아래추가
```xml
<property name="hibernate.hbm2ddl.auto" value="create">
```

콘솔에서 실행된 SQL문을 보기위해 설정
```xml
<property name="hibernate.show_sql" value="tre">
```

Member객체
<img src="https://bit.ly/2KeFaud">

// 이미지 설명
기존 테이블 삭제하고 다시 생성

언제 스키마 자동 생성 사용?
객체와 테이블을 매핑하는데 익숙하지 않을 때 사용


hibernate.hbm2ddl.auto 속성
<img src="https://bit.ly/2z9kAJB">

주의사항
<img src="https://bit.ly/2KeeDxm">

참고
자바 언어는 관례상 roleType과 같이 카멜(Camel) 표기법을 주로 사용하고. 데이터베이스는 관례상 rolejype과 같이 언더스코어(_)를 주로 사용한다. 앞서 살펴본 Member 엔티티를 이렇게 매핑하려면 @Column.name 속성을 명시적으로 사용해서 이름을 지어주어야 한다. 다음과 같이 매핑.
```java
@Column (name="role_type") 
String roleType 
```
이것도 귀찮을시 persistence.xml에 naming_strategy 추가하면 자동으로 엔티티명 보고 DB에 컬럼생성시 자동으로 언더스코어 표기법으로 매핑
```xml
<property name="hibernate.ejb.naming_strategy" value="org.hibernate.cfg. ImprovedNamingStrategy** />
```


## 4.5 DDL 생성기능

회원이름이 필수 입력되야 하고, 10자를 초과불과 제약조건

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

유니크 제약조건 만들기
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
자동으로 유니크 제약조건이 생성된 쿼리 확인
<img src="8">

+ 사용이유
애플리케이션 개발자가 엔티티만 보고도 손쉽게 다양한 제약 조건을 파악 가능

## 4.6 기본 키 매핑

```java
@Entity
public class Member {

    @Id 
    @Column(name = "ID")
    private String id;
    . . .
}
```

지금까지 기본키를 @Id를 사용해서 애플리케이션에서 직접 할당했다. 기본 키를 애플리케이션에서 직접 할당하는 대신에 데이터베이스(MySQL - 오토 인크리멘트, Oracle - 시퀀스 오브젝트)가 생성해주는 값을 사용하려면 어떻게 매핑해야 할까?

+ 기본키 생성 전략
  + 직접할당 - 기본키를 애플리케이션에서 직접 할당 
  + 자동 생성
    + IDENTITY - 기본 키 생성을 데이터베이스에 위임한다.
    + SEQUENCE - 데이터베이스 시퀀스를 사용해서 기본 키를 할당한다
    + TABLE  - 키 생성 테이블을 사용한다.


```java
@Entity
public class Member {

    @Id @GeneratedValue
    @Column(name = "ID")
    private String id;
    . . .
}
```

## 4.7 필드와 컬럼 
## 4.8 정리
## [실전 예제] 요구사항 분석과 기본 매핑

