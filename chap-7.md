# Chaptor 7 고급 매핑
이 장에서 다룰 고급 매핑
* 상속 관계 매핑: 객체의 상속 관계에 대한 데이터베이스 표현
* `@MappedSupperClass`: 등록일, 수정일 같이 여러 공통으로 사용하는 매핑 정보만 상속받고 싶을때
* 복합 키와 식별 관계 매핑: 데이터베이서의 식별자(id) 값이 하나 이상일때 매핑하는 방법
* 조인 테이블: 연관관계를 관리하는 연결 테이블(매핑 테이블)을 두는 방법
* 엔티티 하나에 여러 테이블을 매핑하기

## 7.1 상속 관계 매핑
관계형 데이터베이스에는 상속이라는 개념이 없다. 
대신에 아래 그림과 같은 슈퍼타입-서브타입 관계(super type - sub type Relationship)이라는 모델링 기법이 있다.

![image](https://user-images.githubusercontent.com/19490925/81796207-11f9f800-9548-11ea-95dc-5cb2e90b6921.png)

![image](https://user-images.githubusercontent.com/19490925/81796276-2e963000-9548-11ea-837b-4efcd899dbb6.png)

슈퍼-서브 타입의 논리 모델을 실제 물리 모델인 테이블로 구현할 때는 3가지 방법을 선택할 수 있다.

* 각각의 테이블로 변환
* 하나의 테이블로 변환
* 서브타입 테이블로 변환

## 7.1.1 조인 전략
조인 전략은 아래 그림과 같이 엔티티 각각을 모두 테이블로 만들고 자식 테이블이 부모 테이블의 기본 키를 받아서 기본 키 + 외래 키로 사용하는 전략이다. 타입을 구분하기 위한 컬럼이 필요하다.

![image](https://user-images.githubusercontent.com/19490925/81796722-cbf16400-9548-11ea-9f19-c78163f511b2.png)

```
@Entity  
@Inheritance(strategy = InheritanceType.JOINED)  
@DiscriminatorColumn(name = "DTYPE")  
public abstract class Item {

}

@Entity
@DiscriminatorValue("A")
public class Album extends Item {

}
```

기본 값으로 자식 테이블은 부모 테이블의 ID 컬럼명을 그대로 사용하는데, 만약 자식 테이블의 기본 키 컬럼명을 변경하고 싶다면
`@PrimaryKeyJoinColumn`을 사용하자

* 장점

테이블이 정규화 된다

외래 키 참조 무결성 제약조건을 활용할 수 있다

저장공간을 효율적으로 사용한다

* 단점

조회할때 성능이 저하될 수 있다

조회 쿼리가 복잡하다

데이터를 등록할때 insert sql이 두 번 실행된다


## 7.1.2 단일 테이블 전략
아래 그림과 같이 테이블 하나를 사용하는 전략

![image](https://user-images.githubusercontent.com/19490925/81797478-cea08900-9549-11ea-969d-3add24db0464.png)

`@Inheritance(strategy = InheritanceType.SINGLE_TABLE)`

* 장점

조인이 필요 없으므로 일반적으로 조회 성능이 빠르다

조회 쿼리가 단순하다

* 단점

자식 엔티티가 매핑한 컬럼은 모두 NULL 허용해야 한다.

단일 테이블에 모든 것을 저장하므로 테이블이 커질 수 있다


## 7.1.3 구현 클래스마다 테이블 전략
각각의 엔티티마다 테이블을 만든다

![image](https://user-images.githubusercontent.com/19490925/81797777-2f2fc600-954a-11ea-8623-dac99ba0eceb.png)

`@Inheritance(strategy = InheritanceType.TABLE_PER_CLASS)`

**각각의 자식 엔티티마다 테이블을 만들기 때문에 일반적으로 추천되지 않는다**

* 장점

서브 타입을 구분해서 처리할 때 효과적이다

NOT NULL 제약조건을 사용할 수 있다

* 단점

여러 자식테이블과 함께 조회할 때 성능이 느리다(UNION 사용이 불가피)

자식 테이블을 통합해서 쿼리하기 어렵다





