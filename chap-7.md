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

`
@Entity\n
@Inheritance(strategy = InheritanceType.JOINED)
@DiscriminatorColumn(name = "DTYPE")
public abstract class Item {

}

@Entity
@DiscriminatorValue("A")
public class Album extends Item {

}
`



