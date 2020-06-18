# RollbackException 예외
데이터베이스 컬럼에 null값을 받아들이지 않는다.
```java
@Entity
public class Author {
    @Id @GeneratedValue
    private Long id;
    
    @Column(nullable = false, length = 50)
    private String firstName; // null 허용 안됨.
    
    private String lastName;
    
    @Column(length = 2000)
    private String bio;
    
    private String email;
    
    // Constructors, getters, setters
}
----------------------
Author author = new Author().firstName(null);
tx.begin();
em.persist(author);  
assertThrows(RollbackException.class, () -> tx.commit()); // RollbackException 발생 
```

# EntityNotFoundException 예외
getReference() 지연로딩 시키는데, 엔티티가 비영속 되기 전에 DB의 엔티티에 접근하지 않는다면 데이터는 존재하지 않을것이다.
```java
try {
    Customer customer = em.getReference(Customer.class, id);
    // Process the object
    assertNotNull(customer);
} catch (
    EntityNotFoundException ex) {
    // Entity not found
}
```
궁금.. 프록시가 해당 ID 실제 DB에 없어도 있을것이라는 가정에 프록시를 만드나?


# OptimisticLockException 
낙관적락은 트랜잭션의 마지막점에서 엔티티에 대한 락을 필요로 한다.<br />
@Version 어노테이션이 사용되었을 경우 예제.
![](https://gblobscdn.gitbook.com/assets%2F-M7KQQ2ZLP5HVNbeQNZi%2F-M9wC-ctvl6idF7MaIWI%2F-M9wDB2496khgaNOYQo2%2Fimage.png?alt=media&token=c3b02de7-6c42-43ec-8192-bee4bec0086d)

```java
Book book = em.find(Book.class, 12);
// Lock to raise the price
em.lock(book, LockModeType.OPTIMISTIC);
book.raisePriceByTwoDollars();
```
```java
@Entity
public class Book {
	@Id
	@GeneratedValue
	private Long id;
	@Version
	private Integer version;
	private String title;
	private Float price;
	private String description;
	private String isbn;
	public void raisePriceByTwoDollars() {
		price = price + 2;
	}
	public void raisePriceByFiveDollars() {
		price = price + 5;
	}
	// Constructors, getters, setters
}

```
# LockTimeoutException 예외
비관적 락을 사용할때,  무한정 기다릴 수 없으므로 타임아웃 시간을 줄 수 있다.
```java
Map<String,Object> properties = new HashMap<String,Object>();

//타임아웃 10초까지 대기 설정
properties.put ("javax.persistence. lock. timeout", 10000);
Board board = em.find(Board.class, "boardId",
        LockModeType.PESSIMISTIC_WRITE, properties);

```

# IllegalStateException 예외
무결성 제약조건에 대한 에러 <br />
고객에 대한 INSERT는 실행되겠지만, 주소엔티티에 대한 상태(State)는 일관되지 않는다. 즉, 주소 엔티티는 아직 영속화가 되지 않았고 따라서, id값이 존재하지 않는다.
id값이 존재하지 않는다. -> 궁금...
```java
@Entity
@Entity
public class Address {
	@Id @GeneratedValue
	private Long id;
	private String street1;
	private String city;
	private String zipcode;
	private String country;
	// Constructors, getters, setters
}

public class Customer {
	@Id @GeneratedValue
	private Long id;
	private String firstName;
	private String lastName;
	private String email;

	@OneToOne(orphanRemoval = true) // CascadeType.PERSIST 없음
	@JoinColumn(name = "address_fk")
	private Address address;

	// Constructors, getters, setters
}
-------------------------------
Customer customer = new Customer("Anthony", "Balla", "aballa@mail.com");
Address address = new Address("Ritherdon Rd", "London", "8QE", "UK");
customer.setAddress(address);

assertThrows(IllegalStateException.class, () -> {
    tx.begin();
    em.persist(customer); 
    em.flush();  // 성공
    em.persist(address); // 실패
    tx.commit();
});
```

# IllegalArgumentException 예외
매개변수가 잘못 되었을 때 발생한다. 
특정 컬럼을 nullable로 지정이 가능하겠지만, 아래와 같이 할 경우.
```java
@Entity
public class Customer {
    @Id @GeneratedValue
    private Long id;
    private String firstName;
    private String lastName;
    private String email;
    private String phoneNumber;
    private LocalDate dateOfBirth;
    @Transient
    private Integer age;
    private LocalDateTime creationDate;
    
    @PrePersist
    @PreUpdate
    private void validate() {
        if (firstName == null || firstName.isEmpty())
            throw new IllegalArgumentException("Invalid first name");
        if (lastName == null || lastName.isEmpty())
            throw new IllegalArgumentException("Invalid last name");
    }
    
    // Constructors, getters, setters
}
```


참고문헌 
[Understancding JPA 2.2](https://www.amazon.com/Understanding-JPA-2-2-Persistence-fascicle-ebook/dp/B07RWPXPS6/ref=sr_1_2?dchild=1&keywords=JPA&qid=1592293308&sr=8-2)
