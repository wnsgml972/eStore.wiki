## ORM (Object Relational Mapping)
 1. 객체를 실제 테이블에 저장하기 위해서는 중간에 매핑해주는 무언가가 필요하다.
 2. 우리는 객체 지향에만 신경 쓰고 뒷 단 즉 DB관리에 대해서는 신경 쓰지 않아도 된다!  <br />
    -> 중간에 있는 Mapping Layer가 알아서 다 해준다.
 3. ORM 프레임워크는 객체와 DB 사이의 관계에 대한 프레임 워크

## ORM 프레임 워크를 왜 쓸까?
 - 객체와 DB간의 Mismatch가 일어 나는 것을 매핑 해주기 때문에
 - 객체와 DB 사이에는 많은 다른 점이 있다. (우리가 신경 쓰지 않아도 되는 허나 자바에서 코딩했을 때 어떤 일이 일어나는지는 알아야 함)

## Hibernate
 - Hibernate는 자바 클래스를 데이터베이스 테이블로 맵핑하고 Java 데이터 타입에서 SQL 데이터 타입으로 맵핑한다. 

### 흐름
 1. Configuration
     - hibernate.cfg.xml 구성

     - Mapping class 정의

 2. SessionFactory
     - Session은 Close(flush)를 시켜줘야 하지만 spring을 사용할 경우 우리가 해줄 필요가 없음

     - 즉 spring을 사용하지 않고 hibernate만 사용할 경우 close도 다 시켜야 됨

     - Thread safe (Single Ton)

 3. Session
     - 응용 프로그램과 데이터베이스 간의 "대화"를 나타냅니다. 

     - 데이터베이스와 물리적으로 연결하는 데 사용됩니다. 

     - 스레드에 안전하지 않기 때문에 장시간 열어 두지 않아야 합니다. 

     - 매핑 된 엔티티 클래스의 인스턴스에 대한 작업 만들기, 읽기, 저장 및 삭제 기능을 제공합니다.

     - RAM의 일정 부분에 있는 Buffer Cache 처럼 따로 Hibernate Chche가 있음 (1레벨 Cache)

 4. Database
     - Object State 3가지 <br />
         (1) Transient (객체만 존재, DB에는 존재 X)

         (2) Persistent (DB에 존재)

         (3) Detached (Session close)
 
### Entity (DB에 올라갈 대상이 되는 객체) 
 - 객체를 설계할 때 방향성을 고려하여 설계해야 함
 
### 사용 법  
 1. Maven Dependency required for Hibernate and Spring MVC integration
     - spring-orm

     - hibernate-core (라이브러리)

 2. Spring Bean Configuration (dao-context.xml)
     - dataSource Bean

     - sessionFactory Bean

     - transactionManager Bean

 3. Entity Bean (with annotation)
     - Using Annotations <br />
       ex) @Entity(객체에),  (변수에 ->) @Id, @GenerateValue, @Transient, @Column

 4. DAO layer
     - Using Annotations <br />
       ex) @Repository, @Transactional
