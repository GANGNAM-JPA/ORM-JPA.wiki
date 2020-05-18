# 10.1 객체지향 쿼리

<br>

# 10.2 JPQL
## 10.2.1 기본 문법과쿼리 API - JPQL 
## 10.2.2 파라미터 바인딩 - JPQL 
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
## 정리 
- JPQL은 SQL을 추상화해서 특정 DB에 종속되지 않는다.
- Creteria나 QueryDQL은 JPQL을 만들어주는 비럳 역할을 할 뿐이므로 JPQL을 잘 알아야 한다.
- Creteria나 QueryDQL 를 사용하면 동적으로 변하는 쿼리 작성 가능
- Creteria  -> JPA지원 O, 직관적 X
- QueryDSL -> JPA지원 X 직관적 O
- JPA도 Native SQL을 지원하나 DBMS 변경시 SQL 작성 규칙이 다르면, 쿼리 모두 수정해야 되는 상황. 최대한 JPQL 사용.
- JPQL -> 대량 데이터 수정 삭제하는 벌크연산 지원