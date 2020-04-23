+ 엔티티들은 다른 엔티티와 연관관계가 있다 <br>
ex) 주문 엔티티와 상품 엔티티, 상품 엔티티와 카테고리 엔티티 등
+ **객체**는 참조(주소)를 사용해서 관계를 맺고 **테이블**은 외래 키를 사용해서 관계를 맺음
+ 5장에서는 객체의 참조와 테이블의 외래 키를 매핑하는 것이 목표
+ 연관관계 keyword
  + 방향(Direction) : 단방향, 양방향. 방향은 객체관계에만 존재하고 테이블 관계는 항상 양방향
  + 다중성(Multiplicity) : N:1, 1:N, 1:1, N:M
  + 연관관계의 주인(owner) : 객체를 양방향 연관관계로 만들면 연관관계의 주인을 정해야 한다

## 5.1 단방향 연관관계
<img width="400" src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fk.kakaocdn.net%2Fdn%2F1NmCW%2FbtqDEZo3zQZ%2FrVCuLG4jo2V4faVuqL5NGK%2Fimg.png">
<br>

+ 객체 연관관계 
  + Member 객체는 Member.team 필드로 Team 객체와 연관관계
  + member -> team 조회는 member.getTeam()으로 가능하지만 team -> member는 불가능한 **단방향 관계**
+ 테이블 연관관계
  + MEMBER 테이블은 TEAM_ID 외래 키로 TEAM 테이블과 연관관계
  + MEMBER, TEAM 테이블은 각각 TEAM_ID 컬럼을 통해 조인 가능한 **양방향 관계**
+ 객체 연관관계와 테이블 연관관계의 차이
  + 참조를 통한 연관관계는 언제나 단방향(객체 연관관계)
  + 각 객체에 참조하는 필드를 만들면 서로 참조 가능하지만 단방향 관계 2개로 볼 수 있음

+ Q. 객체 연관관계를 단방향 관계 2개라고 하는 이유?

### **5.1.1 순수한 객체 연관관계**
+ JPA를 사용하지 않은 객체의 연관관계는 참조를 사용하여 탐색 가능(객체 그래프 탐색)

``` java
 pubilc static void main(String[] args) {
 
    // 생성자(id, 이름)
    Member member1 = new Member("member1", "회원1");
    Member member2 = new Member("member2", "회원2");
    Team team1 = new Team("team1", "팀1");
    
    member1.setTeam(team1);
    member2.setTeam(team1);
    
    Team findTeam = member1.getTeam();
 }
```

<img width="400" src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fk.kakaocdn.net%2Fdn%2Fc5YpvB%2FbtqDEGpNDhr%2FISBzO42mys8QQeOsDMvMW0%2Fimg.png">
<br>

### **5.1.2 테이블 연관관계**
+ 데이터베이스는 외래 키를 사용해서 연관관계 탐색 가능(조인)

### **5.1.3 객체 관계 매핑**
+ JPA를 사용해서 객체와 테이블을 매핑

<img width="400" src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fk.kakaocdn.net%2Fdn%2FbdbGRU%2FbtqDCbj0p8q%2FxsxeNq65KT2MSqZPUJRMDk%2Fimg.png">
<br>


``` java 
 // Member.java
 
 @Entity
 public class Member {
     
     ...
 
     // 연관관계 매핑
     @ManyToOne
     @JoinColumn(name="TEAM_ID")
     private Team team;
 
     // 연관관계 설정
     public void setTeam(Team team) {
         this.team = team;
     }
 
     // Getter, Setter ...
 }

 // Team.java
 
 @Entity
 public class Team {
 
     @Id
     @Column(name = "TEAM_ID")
     private String id;
 
     private String name;
     
     // Getter, Setter ...
     
 }
```

+ 연관관계 매핑 : 객체에서 Member.team 필드와 테이블의 MEMBER.TEAM_ID 외래 키를 매핑
+ `@ManyToOne` : 다대일(N:1) 관계라는 매핑 정보. 연관관계 매핑시 다중성을 나타내는 어노테이션 필수
+ `@JoinColum(name = "TEAM_ID")` : 외래 키 매핑에 사용. name 속성에는 매핑할 외래 키 이름을 지정. 생략 가능

### **5.1.4 @JoinColumn**
+ `@JoinColumn`의 주요 속성

| 속성 | 기능 | 기본값 |
| --- | --- | --- |
| name | 매핑할 외래 키 이름 | 언더스코어 표기법(TEAM_ID) |
| referencedColumnName | 외래 키가 참조하는 대상 테이블의 컬럼명 | 참조하는 테이블의 기본키 컬럼명 |
| foreignKey(DDL) | 외래 키 제약조건을 직접 지정할 수 있다. <br> 이 속성은 테이블을 생성할 때만 사용한다. | |
| unique, nullable, <br> insertable, updateable <br> columnDefinition, table | @Column의 속성과 같다 | |

https://medium.com/@SlackBeck/%EC%A4%91%EC%B2%A9%EB%90%9C-fk-foreign-key-%EB%A5%BC-jpa%EB%A1%9C-%EC%97%B0%EA%B4%80-%EA%B4%80%EA%B3%84-%EB%A7%A4%ED%95%91-%ED%95%98%EA%B8%B0-216ba5f2b8ed

### **5.1.5 @ManyToOne**
+ `@ManyToOne` 속성

| 속성 | 기능 | 기본값 |
| --- | --- | --- |
| optional | false로 설정하면 연관된 엔티티가 항상 있어야 함 | true |
| fetch | 글로벌 패치 전략 | @ManyToOne=FetchType.EAGER <br> @OneToMany=FetchType.LAZY |
| cascade | 영속성 전이 기능 | |
| targetEntity | 연관된 엔티티의 타입 정보 설정 | |

``` java 
  @OneToMany
  private List<Member> member;      // 제네릭으로 타입 정보를 알 수 있다.
  
  @OneToMany(targetEntity=Member.class)
  private List member;              // 제네릭이 없으면 타입 정보를 알 수 없다.
``` 

## 5.2 연관관계 사용
### **5.2.1 저장** - 예제
<img width="400" src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fk.kakaocdn.net%2Fdn%2FbgcgX1%2FbtqDC0otgNP%2F7vHnCuE6fdg0PRPAbuT4ik%2Fimg.png">
<br>

### **5.2.2 조회** - 예제
+ 연관관계가 있는 엔티티를 조회하는 방법
  + 객체 그래프 탐색(객체 연관관계를 사용한 조회)
  + 객체지향 쿼리(JPQL)
  
### **5.2.3 수정** - 예제 
+ member.setTeam(team2); 와 같이 불러온 엔티티의 값만 변경해주면 변경사항이 데이터베이스에 자동으로 반영됨
  
### **5.2.4 연관관계 제거** - 예제
+ 엔티티 삭제시 연관관계를 먼저 제거 후 연관된 엔티티 삭제(외래 키 제약조건으로 인한 오류 발생)

## 5.3 양방향 연관관계
<img width="400" src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fk.kakaocdn.net%2Fdn%2FcYdVwa%2FbtqDDXMcIEl%2FP8eRMRIH8lZn8TeF79g7p1%2Fimg.png"> 
<br>

+ 객체 연관관계 : 기존 `회원 -> 팀`은 다대일 단방향 매핑. 양방향 매핑을 하기 위해서는 `팀 -> 회원`에 일대다 관계 추가
+ 테이블 연관관계 : 외래 키 하나로 양방향 조회 가능

### **5.3.1 양방향 연관관계 매핑**
+ 일대다 관계 -> List<Member> members 추가, `@OneToMany` 매핑 정보 사용
+ mappedBy : 양방향 매핑에서 사용. 반대쪽 매핑 필드 이름을 값으로(연관관계의 주인 관련)

``` java
  // Member.java

  @Entity
  public class Team {
  
    ...
    
    @OneToMany(mappedBy = "team")
    private List<Member> members = new ArrayList<Member>();
    
    // Getter, Setter ...
    
  }
```

### **5.3.2 일대다 컬렉션 조회** - 예제
+ 팀에서 회원 컬렉션으로 객체 그래프 탐색하여 조회한 회원 출력

## 5.4 연관관계의 주인(Owner)
+ 객체에는 양방향 연관관계가 없음. 서로 다른 단방향 연관관계 2개가 양방향인 것처럼 보이는 것일뿐이다
+ 테이블 연관관계는 외래 키 하나로 양쪽이 서로 조인 가능하므로 양방향 연관관계를 맺을 수 있다
+ 엔티티를 양방향 연관관계로 설정하면 객체의 참조는 둘인데 외래 키가 하나인 상황이 생겨 둘 사이에 차이가 발생할 수 있음.
+ JPA에서는 두 객체 연관관계 중 하나를 정해 테이블의 외래 키를 관리한다

### **5.4.1 양방향 매핑의 규칙: 연관관계의 주인**
+ 두 연관관계 중 하나를 연관관계의 주인으로 정하고 주인만이 데이터베이스 연관관계와 매핑되어 외래 키를 관리(등록, 수정, 삭제) 가능. 외래 키 관리자
+ 주인이 아닌 경우 읽기만 가능하며 mappedBy 속성을 사용해서 속성의 값으로 연관관계의 주인을 지정
+ Member.team을 주인으로 선택시 MEMBER 테이블의 TEAM_ID 관리, Team.members 선택시 TEAM 테이블에 매핑되어 있는 외래 키를 관리하므로 Member.team이 적합

<img width="500" src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fk.kakaocdn.net%2Fdn%2Fcvxc0t%2FbtqDDwH85OB%2FJCliSRHGFl0PWhqWQ2LoZ0%2Fimg.png">
<br>

### **5.4.2 연관관계의 주인은 외래 키가 있는 곳**
+ 데이터베이스 테이블의 다대일, 일대다 관계에서는 항상 다 쪽이 외래 키를 가진다.

## 5.5 양방향 연관관계 저장 - 예제
+ 연관관계의 주인인 Member.team 필드를 통해 회원과 팀의 연관관계를 설정하고 저장함
+ 양방향 연관관계에서는 연관관계의 주인이 외래 키를 관리하므로 주인이 아닌 방향은 값을 설정하지 않아도 데이터베이스에 외래 키 값이 정상 입력됨
+ MEMBER 테이블의 team 컬럼에 team1 값이 들어간 것 확인

## 5.6 양방향 연관관계의 주의점 - 예제
+ 연관관계의 주인만이 외래 키의 값을 변경할 수 있기 때문에 주인이 아닌 곳에 저장한 값은 반영되지 않는다

### **5.6.1 순수한 객체까지 고려한 양방향 연관관계** - 예제
+ 연관관계의 주인에만 값을 저장하고 주인이 아닌 곳에는 값을 저장하지 않아도 되는가?
+ 객체 관점에서 양쪽 방향에 모두 값을 입력하지 않으면 JPA를 사용하지 않는 순수한 객체 상태에서 심각한 문제가 발생할 수 있으므로 모두 입력해주는 것이 가장 안전

### **5.6.2 연관관계 편의 메소드** - 예제
+ 양방향 연관관계에서 member.setTeam(team), team.getMembers().add(member) 를 각각 호출하게 되면 둘 중 하나만 호출 하는 실수에 대처하기 어렵다.
+ Member 클래스의 setTeam() 메소드를 수정해서 한번에 두 가지를 호출하도록 하는 것을 연관관계 편의 메소드라 한다

### **5.6.3 연관관계 편의 메소드 작성 시 주의사항**
+ 값이 변경, null 체크 등의 로직에 대해 처리가 필요함

## 5.7 정리
+ 단방향 매핑과 비교하여 양방향 매핑은 복잡하지만 반대방향으로의 객체 그래프 탐색이 가능하다는 특징이 있다
+ 앙방향 매핑시 무한 루프에 유의하자. 
  + Member.toString()에서 getTeam() 호출, Team.toString()에서 getMember() 호출 시 무한 루프에 빠질 수 있다.
  + Lombok 라이브러리 사용, 엔티티를 JSON으로 변환시에도 발생