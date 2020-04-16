## 3.1 엔티티 매니저 팩토리와 엔티티 매니저
+ 엔티티 매니저 : 엔티티를 저장, 수정, 삭제, 조회 등 엔티티와 관련된 모든 일을 처리. 일종의 엔티티를 저장하는 가상의 데이터베이스.
+ 엔티티 매니저 팩토리 : 엔티티 매니저를 만드는 공장. 생성 비용이 크기 때문에 한 개만 만들어서 애플리케이션 전체에서 공유하도록 설계.
+ **엔티티 매니저 팩토리**는 여러 스레드가 동시에 접근해도 안전하므로 서로 다른 스레드 간 공유해도 되지만,  **엔티티 매니저**는 생성 비용이 적고, 여러 스레드가 동시에 접근 시 동시성 문제가 발생하므로 스레드 간에 공유하면 안된다.

<img width="400" src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fk.kakaocdn.net%2Fdn%2Fd0dH1G%2FbtqDsbDw5UY%2FReAacsJURblLDkG3AfLNFK%2Fimg.png"> <br>

## 3.2 영속성 컨텍스트란?
+ 영속성 컨텍스트(persistence context) : 엔티티를 영구 저장하는 환경. 엔티티 매니저를 생성시 하나 만들어지며 엔티티를 저장하거나 조회하면 영속성 컨텍스트에 엔티티를 보관하고 관리한다.
+ persist() : 엔티티 매니저를 사용해서 회원 엔티티를 영속성 컨텍스트에 저장한다.

## 3.3 엔티티의 생명주기
+ 비영속(new/transient) 
  + 영속성 컨텍스트와 전혀 관계가 없는 상태
  + 엔티티 객체만 생성하였을 때. 영속성 컨텍스트나 데이터베이스와 관련이 없다.
+ 영속(managed) 
  + 영속성 컨텍스트에 저장된 상태
  + 엔티티 매니저를 통해 영속성 컨텍스트에 저장하고 관리 가능한 상태가 된 엔티티를 영속 상태라 한다.
  + find(), JPQL을 사용해서 조회한 엔티티도 영속성 컨텍스트가 관리하는 영속 상태
+ 준영속(detached) 
  + 영속성 컨텍스트에 저장되었다가 분리된 상태
  + 특정 엔티티를 준영속 상태로 만들려면 detach()를 호출하거나 close()로 영속성 컨텍스트를 닫거나 clear()로 영속성 컨텍스트를 초기화 한다.
+ 삭제(removed) 
  + 삭제된 상태
  + remove()를 호출하면 엔티티를 영속성 컨텍스트와 데이터베이스에서 삭제

<img width="400" src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fk.kakaocdn.net%2Fdn%2Fn4Rln%2FbtqDvhvZSEh%2FKwY4KFIEkysLVcRSra8caK%2Fimg.png">
 <br>

## 3.4 영속성 컨텍스트의 특징
+ 영속성 컨텍스트와 식별자 값
  + 영속성 컨텍스트는 엔티티를 식별자 값(`@Id`)으로 구분하므로 영속 상태는 식별자 값이 반드시 있어야 한다.
+ 영속성 컨텍스트와 데이터베이스 저장
  + JPA는 보통 트랜잭션을 커밋하는 순간에 새로 저장된 엔티티를 데이터베이스에 반영한다. 이를 **flush**라 한다
+ 영속성 컨텍스트가 엔티티를 관리하는 것의 장점 : 1차 캐시, 동일성 보장, 트랜잭션 지원하는 쓰기 지연, 변경 감지, 지연 로딩 등

### **3.4.1 엔티티 조회**
+ 1차 캐시 
  + 영속성 컨텍스트가 내부에 가지고 있는 캐시. 영속 상태의 엔티티를 저장
  + persist()로 엔티티를 영속상태로 만든 후 바로 데이터베이스에 저장하지 않고 1차 캐시에 엔티티를 저장.
  + 1차 캐시의 키는 식별자 값(`@Id`)이다. 식별자 값은 데이터베이스 기본 키와 매핑된다.
+ 1차 캐시에서 조회
  + find() 호출 시 먼저 1차 캐시에서 엔티티를 찾고 없는 경우 데이터베이스에서 조회한다.
  
<img width="400" src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fk.kakaocdn.net%2Fdn%2FJUPCo%2FbtqDoTqEZgD%2Fh5OXLhXmL7l9kQR705lPD0%2Fimg.png"> <br>

+ 데이터베이스에서 조회
  + 엔티티가 1차 캐시에 없으면 엔티티 매니저는 데이터베이스를 조회해서 엔티티를 생성하고 1차 캐시에 저장하고 영속 상태의 엔티티를 반환한다.
  + 메모리에 있는 1차 캐시에서 엔티티들을 조회하면 성능상 이점을 노릴 수 있다.

<img width="400" src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fk.kakaocdn.net%2Fdn%2FbHiXTD%2FbtqDp1PcU8c%2F6k4FCfZlKHGkc8AvCPd761%2Fimg.png"> 
<br>
  
``` java
    // 엔티티를 생성한 상태(비영속)
    Member member = new Member();
    member.setId("member1");
    member.setUsername("회원1");
    
    // 엔티티를 영속 > 1차 캐시에 저장됨
    em.persist(member);
    
    // 엔티티 조회 > 1차 캐시에서 엔티티를 찾고 없으면 데이터베이스에서 조회 후 1차 캐시에 저장
    Member member2 = em.find(Member.class, "member1");
```

+ 영속 엔티티의 동일성 보장
  + find() 호출시 식별자 값이 동일한 경우 반복해서 호출해도 영속성 컨텍스트는 1차 캐시에 있는 같은 엔티티 인스턴스를 반영한다.
  + 성능성 이점과 엔티티의 동일성(identify, 인스턴스가 같음)을 보장
``` java
    Member a = em.find(Member.class, "member1");
    Member b = em.find(Member.class, "member1");
    
    System.out.println(a == b);     // true
```

+ 참고
  + JPA는 1차 캐시를 통해 반복 가능한 읽기(Repeatable read) 등급의 트랜잭션 격리 수준을 애플리케이션 차원에서 제공
  
### **3.4.2 엔티티 등록**
+ 트랜잭션을 지원하는 쓰기 지연(transaction write-behind) 
  + 엔티티 매니저는 트랜잭션을 커밋하기 직전까지 엔티티를 내부 쿼리 저장소에 insert sql을 차곡차곡 모아둔 후 트랜잭션 커밋 시 쿼리를 데이터베이스에 보낸다.
  + persist() 실행 시 영속성 컨텍스트가 1차 캐시에 엔티티를 저장하면서 insert sql를 생성한다. 만들어진 쿼리는 쓰기 지연 SQL 저장소에 보관한다. 트랜잭션 커밋 전까지 해당 과정이 반복된다.
  + 트랜잭션 커밋시 엔티티 매니저가 영속성 컨텍스트를 플러시한다. 쓰기 지연 SQL 저장소에 모여있는 등록, 수정, 삭제한 엔티티가 데이터베이스에 반영된다.

<img width="400" src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fk.kakaocdn.net%2Fdn%2FYxQjP%2FbtqDoUptCDB%2FRx6k7YCOZTskc9NJitACd0%2Fimg.png"> 
<br> <br>
<img width="400" src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fk.kakaocdn.net%2Fdn%2FEHgol%2FbtqDqjIOVTv%2FHRDO60Mk0WbRH2OmIpqKW0%2Fimg.png"> 
<br>
   
+ 트랜잭션을 지원하는 쓰기 지연이 가능한 이유
  + JPA는 트랜잭션 범위 안에서 실행되므로 등록 쿼리를 그때 그때 데이터베이스에 전달해도 트랜잭션을 커밋하지 않으면 소용이 없음
  
### **3.4.3 엔티티 수정**
+ SQL 수정 쿼리의 문제점
  + SQL 사용시 수정 쿼리를 직접 작성해야 한다. SQL 수정시 비즈니스 로직을 분석하기 위해 SQL을 계속 확인해야 하므로 비즈니스 로직이 SQL에 의존하게된다.

+ 변경 감지(dirty checking)
  + JPA로 엔티티 수정시 엔티티를 조회하고 데이터만 변경하면 데이터베이스에 자동으로 반영이 된다.
  + 엔티티를 영속성 컨텍스트에 보관할 때 최초 상태를 복사한 스냅샷을 저장한다. 그 후 플러시 시점에 스냅샷과 엔티티를 비교해서 변경된 엔티티가 있는 경우 update 쿼리를 생성하여 쓰기 지연 SQL 저장소에 보낸다.
  + 변경 감지는 영속성 컨텍스트가 관리하는 영속 상태의 엔티티에만 적용된다.
  + 변경 감지로 인해 실행되는 update sql은 엔티티의 모든 필드를 업데이트 한다.
    + 데이터베이스에 보내는 데이터 전송량이 증가하는 단점이 있다.
    + 수정 쿼리가 항상 같으므로 애플리케이션 로딩 시점에 수정 쿼리를 미리 생성해두고 재사용할 수 있다.
    + 데이터베이스에 동일한 쿼리를 보내면 데이터베이스는 이전에 한 번 파싱된 쿼리를 재사용할 수 있다.
  + 필드가 많거나 저장되는 내용이 너무 크면 하이버네이트 확장기능(`@DynamicUpdate`)으로 가능

<img width="400" src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fk.kakaocdn.net%2Fdn%2FJYKDL%2FbtqDsOnNTTw%2FxE6VwzDJnzlJBzILV4AEhK%2Fimg.png"> 
<br>

### **3.4.4 엔티티 삭제**
+ 엔티티 삭제시 먼저 엔티티를 조회하고 remove()에 삭제 대상 엔티티를 넘겨주면 된다.
+ 삭제 쿼리를 쓰기 지연 SQL 저장소에 등록 후 트랜잭션 커밋시 플러시를 호출하며 데이터베이스에 삭제 쿼리를 전달
+ remove() 호출 시 해당 엔티티는 영속성 컨텍스트에서 제거된다. 재사용하지 않고 가비지 컬렉션의 대상이 되도록 두는 것이 좋다.

## 3.5 플러시(flush)
+ 영속성 컨텍스트의 변경 내용을 데이터베이스에 반영
+ 플러시 실행 과정
  + 변경 감지 동작하여 영속성 컨텍스트에 있는 모든 엔티티를 스냅샷과 비교하여 수정된 엔티티를 찾는다. 수정된 엔티티가 있는 경우 수정 쿼리를 만들어 쓰기 지연 SQL 저장소에 등록한다.
  + 쓰기 지연 SQL 저장소의 쿼리를 데이터베이스에 전송한다(등록, 수정, 삭제)
+ 영속성 컨텍스트 플러시 방법
  + 직접 호출 
    + em.flush() 직접 호출하여 영속성 컨텍스트를 강제로 플러시
    + 테스트나 다른 프레임워크와 JPA를 함께 사용할 때 제외하고 거의 사용안함
  + 트랜잭션 커밋(자동 호출)
    + 변경 내용을 SQL로 전달하지 않고 트랜잭션만 커밋하면 반영이 되지 않음
    + JPA는 트랜잭션 커밋 전 플러시를 자동 호출하여 영속성 컨텍스트의 변경 내용을 쓰기 지연 SQL 저장소에서 데이터베이스에 전송한다
  + JPQL 쿼리 실행(자동 호출)
    + JPQL이나 Criteria 같은 객체지향 쿼리 호출시 플러시를 자동 호출하여 이전에 변경 된 엔티티를 조회할 수 있도록 한다
    + find() 호출시에는 플러시 실행되지 않음
    
### **3.5.1 플러시 모드 옵션**
+ 엔티티 매니저에 플러시 모드를 직접 지정 가능(javax.persistence.FlushModeType)
  + FlushModeType.AUTO : 커밋이나 쿼리를 실행할 때 플러시(기본값)
  + FlushModeType.COMMIT : 커밋할 때만 플러시
+ 플러시는 영속성 컨텍스트에 보관된 엔티티를 지우는 것이 아님! 변경 내용을 데이터베이스에 동기화 하는 것

## 3.6 준영속(detached)
+ 영속성 컨텍스트가 관리하는 영속 상태의 엔티티가 영속성 컨텍스트에서 분리된것
+ 준영속 상태의 엔티티는 영속성 컨텍스트가 제공하는 기능을 사용할 수 없다.

### **3.6.1 엔티티를 준영속 상태로 전환: detach()**
+ detach() 메소드를 호출하는 순간 1차 캐시부터 쓰기 지연 SQL 저장소까지 해당 엔티티를 관리하기 위한 모든 정보가 제거된다.
+ 영속성 컨텍스트에서 엔티티의 모든 정보를 삭제하므로 영속성 컨텍스트가 지원하는 어떤 기능도 동작하지 않음
+ **영속 상태**가 영속성 컨텍스트로부터 관리(managed)되는 상태라면, **준영속 상태**는 분리(detached)된 상태

``` java
    public void testDetached() {
        ...
        // 회원 엔티티 생성, 비영속 상태
        Member member = new Member();
        member.setId("memberA");
        member.setUsername("회원A");
        
        // 회원 엔티티 영속 상태
        em.persist(member);
        
        // 회원 엔티티를 영속성 컨텍스트에서 분리, 준영속 상태
        em.detach(member);
        
        tx.commit(); // 트랜잭션 커밋
    }
```

<img width="400" src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fk.kakaocdn.net%2Fdn%2FHP7fv%2FbtqDrj20nd0%2FjFcJiFJuFkdhwtPcungXQ0%2Fimg.png"> 
<br>

### **3.6.2 영속성 컨텍스트 초기화: clear()**
+ clear() 호출 시 영속성 컨텍스트를 초기화해서 해당 영속성 컨텍스트의 모든 엔티티를 준영속 상태로 만든다.

``` java
    // 엔티티 조회, 영속 상태
    Member member = em.find(Member.class, "memberA");
    
    em.clear();     // 영속성 컨텍스트 초기화
    
    // 준영속 상태. 변경 감지가 동작하지 않음
    member.setUsername("changeName");
```

<img width="400" src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fk.kakaocdn.net%2Fdn%2Fws4H4%2FbtqDsO2p624%2FBSfKsOF6KYM8CSp57HBkp1%2Fimg.png"> 
<br>

### **3.6.3 영속성 컨텍스트 종료: close()**
+ close() 호출 시 영속성 컨텍스트가 종료되고 해당 영속성 컨텍스트가 관리하던 영속 상태의 엔티티가 모두 준영속 상태가 된다.

``` java
    public void closeEntityManager() {
    
        EntityManagerFactory emf = Persistence.createEntityManagerFactory("jpaStudy");
        EntityManager em = emf.createEntityManager();
        EntityTransaction tx = em.getTransaction();
        
        tx.begin();     // 트랜잭션 시작
        
        Member memberA = em.find(Member.class, "memberA");
        Member memberB = em.find(Member.class, "memberB");
        
        tx.commit();    // 트랜잭션 커밋
        
        em.close();     // 영속성 컨텍스트 닫기(종료)
    }
```

<img width="400" src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fk.kakaocdn.net%2Fdn%2F28Yfs%2FbtqDuqNyHTO%2FjAr7fngYoWEMkHqN0j15n1%2Fimg.png"> 
<br>

### **3.6.4 준영속 상태의 특징**
+ 비영속 상태에 가깝다
  + 영속성 컨텍스트가 관리하지 않으므로 1차 캐시, 쓰기 지연 등 어떠한 기능도 동작하지 않는다.
+ 식별자 값을 가지고 있다
  + 비영속 상태는 식별자 값이 없을 수도 있지만 준영속 상태는 이미 영속 상태였으므로 반드시 식별자 값을 가지고 있다.
+ 지연 로딩을 할 수 없다
  + 지연 로딩(Lazy loading) : 실제 객체 대신 프록시 객체를 로딩해두고 해당 객체를 실제 사용할 때 영속성 컨텍스트를 통해 데이터를 불러오는 방법
  + 준영속 상태에서는 영속성 컨텍스트가 더 관리하지 않으므로 지연 로딩시 문제가 발생
  
### **3.6.5 병합: merge()**
+ 준영속 상태의 엔티티를 다시 영속 상태로 변경하는 방법
+ merge() : 준영속 상태의 엔티티를 받아서 그 정보로 새로운 영속 상태의 엔티티를 반환
+ 준영속 병합 : 준영속 상태의 엔티티의 데이터로 새로운 영속성 컨텍스트가 관리하는 새로운 영속 상태의 엔티티를 반환
+ 비영속 병합 : 파라미터로 넘어온 엔티티의 식별자 값으로 영속성 컨텍스트를 조회하고 엔티티가 없으면 데이터베이스에서 조회. 데이터베이스에서도 없으면 새로운 엔티티를 생성해서 병합. 
+ 병합은 save or update 기능을 수행 <br> 
<img width="400" src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fk.kakaocdn.net%2Fdn%2F1tqkL%2FbtqDrj9JQHF%2FHBhrHuTuRKxW7ZcmTTIWeK%2Fimg.png"> 
<br>

``` java
public class ExamMergeMain {

    static EntityManagerFactory emf = Persistence.createEntityManagerFactory("jpaStudy");
            
    public static void main(String args[]) {
    
        EntityManager em = emf.createEntityManager();
        EntityTransaction tx = em.getTransaction();
        
        tx.begin();     // 트랜잭션 시작
        
        createMember("memberA", "회원1");
        
        member.setUsername("회원2");      // 준영속 상태에서 변경
        
        mergeMember(member);
    }
    
    static Member createMember(String id, String username) {
        // 영속성 컨텍스트1 시작
        
        EntityManager em = emf.createEntityManager();
        EntityTransaction tx = em.getTransaction();
                
        tx.begin();
        
        Member member = new Member();
        member.setId(id);
        member.setUsername(username);
        
        em.persist(member);
        tx.commit();
        
        System.out.println("member = " + member.getUsername());     // 회원1
        
        em.close(); // 영속성 컨텍스트1 종료. member 엔티티는 준영속 상태가 된다
        
        return member;
    }
    
    static Member createMember(String id, String username) {
            // 영속성 컨텍스트2 시작
            
            EntityManager em = emf.createEntityManager();
            EntityTransaction tx = em.getTransaction();
                    
            tx.begin();
            Member mergeMember = em.merge(member);
            tx.commit();
            
            System.out.println("member = " + member.getUsername());     // 회원2
            
            em.close();
    }
}       
```