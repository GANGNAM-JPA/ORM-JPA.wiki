# 엔티티 매핑

JPA를 사용하는데 가장 중요한 일은 **엔티티와 테이블을 정확히 매핑**하는 것. 따라서 매핑 **어노테이션을 숙지**하고 사용해야 한다.

+ JPA에서 크게 4가지 분류의 매핑 어노테이션 제공
  + 객체와 테이블 매핑 @Entity, @Table
  + 기본 키 매핑 @Id
  + 필드와 컬럼 매핑 @Column
  + 연관관계 매핑 @ManyToOne, @JoinColumn

**필드와 컬럼 매핑**에는 여러 어노테이션이 있어 **4.7장**에 정리를 해두었다.

XML로 설정을 하는 법도 있으나 **어노테이션을 사용**하는 쪽이 쉽고 **직관적**이라 책에서는 어노테이션 사용하였다.

// 설명 - 앞으로 나올 어노테이션은 모두 JPA가 관리?
## 4.1 @Entity

DB의 테이블과 매핑할 클래스를 JPA가 관리할 수 있게 지정해주는 어노테이션

+ 사용가능 속성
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
  + name 매핑할 테이블 이름
  + catalog catalog  기능이 있는 데이터베이스에서 catalog를 매핑
  + schema schema  기능이 있는 데이터베이스에서 schema를 매핑
  + uniqueConstraints  DDL 생성 시에 유니크 제약조건을 만든다. 2개 이상의 복합
유니크 제약조건도 만들 수 있다. 참고로 이 기능은 스키마 자동 생성 기능을 사용해서 DDL을 만들 때만 사용된다.

## 4.3 다양한 매핑사용

```java 
package jpabook.start;

import javax.persistence.*;
import java.util.Date;

@Entity
@Table(name="MEMBER")
public class Member {

	@Id
	@Column(name = "ID")
	private String id;

	@Column(name = "NAME")
	private String username;

	private Integer age;
	//== 추가 ==
	@Enumerated(EnumType.STRING)
	private RoleType roleType;

	@Temporal(TemporalType.TIMESTAMP)
	private Date createdDate; 

	@Temporal(TemporalType.TIMESTAMP)
	private Date lastModifiedDate; 

	@Lob
	private String description; 0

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


1. ㄴㅇㄹ
2. ㄴㅇㄹㄴㅇㄹ
3. ㄴㅇㄹㅇㅇ

## 4.4 데이터베이스 스키마 자동생성
## 4.5 DDL 생성기능
## 4.6 기본생성 기능
## 4.7 필드와 컬럼 
## 4.8 정리
## [실전 예제] 요구사항 분석과 기본 매핑

