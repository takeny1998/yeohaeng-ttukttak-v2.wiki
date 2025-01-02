<br/>

> **문서 버전:** 1.1.0
>  
> **최종 업데이트:** 2024-12-02
> - **1.1.0** (2025-01-02): 트랜잭션 문제를 중심으로 내용 개편, 이름 변경
> - **1.0.0** (2024-12-12): 최초 작성 (Spring Security 없이 객체지향적인 JPA Auditing 기능 구현하기)

<br/>

Spring Data JPA는 엔티티의 생성 및 수정 이력을 추적할 수 있는 [Auditing](https://docs.spring.io/spring-data/jpa/reference/auditing.html) 기능을 제공합니다. 이를 통해 엔티티가 언제 생성 및 수정되었는지, 어떤 사용자가 수행했는지의 정보를 간편하게 추적하고 저장할 수 있습니다.



예를 들어, 댓글의 수정 시간을 표시하는 등 감사 정보가 필요한 경우가 많습니다. 이럴 때 Spring Data JPA를 사용하면 해당 기능을 손쉽게 구현할 수 있습니다.



하지만 생성자와 수정자 필드에 저장할 식별자는 개발자가 직접 구현해야 합니다. 문제는 요청에서 UUID 값만 제공되는데, 해당 값은 보안상의 이유로 자연키(Natural Key)로 재발급되어야 할 필요가 있다는 점입니다. 이와 관련된 자세한 내용은 아래 글을 참고해 주세요.



따라서 우리는 UUID 대신 **내부 Sequential ID**를 사용하여 저장해야 했습니다. 이번 글에서는 이를 구현하는 방법과, 그 과정에서 겪었던 트랜잭션 문제를 해결한 경험을 공유하고자 합니다.

<br/>


## 구현 내용 설계하기

```mermaid
sequenceDiagram

    participant AuthAspect as AuthorizationAspect
    participant AuthContext as AuthenticationContextHolder
    participant AuditorAware as MemberAuditorAware
    
    box 
        participant JPA as Persistent Layer
    end
    
    AuthAspect->>AuthAspect: 인증 토큰 해독
    AuthAspect->>AuthContext: 해독된 UUID 저장
    activate AuthContext

    JPA->>AuditorAware: 식별자 요청
    activate JPA
    
    AuditorAware->>AuthContext: Sequential ID 조회
    
    alt Sequential ID가 존재하지 않을 경우
        AuthContext->>AuditorAware: 사용자 UUID 조회
        AuditorAware->>JPA: 사용자 엔티티 조회
        AuditorAware->>AuthContext: Sequential ID 조회
    end    
    
    deactivate AuthContext
    
    AuditorAware->>JPA: 식별자 제공
    JPA->>JPA: 필드에 식별자 값 설정
    deactivate JPA
```

구현에 앞서 대략적인 시퀀스 다이어그램을 작성했습니다. 각 요소에 대한 설명은 다음과 같습니다.

1. **`AuthorizationAspect`**:
   - 요청의 인증 토큰을 해독하고 사용자 정보를 전달하는 Aspect 컴포넌트입니다.
2. **`AuthenticationContextHolder`**:
   - 사용자의 인증 정보를 저장하고 공유하는 정적 클래스입니다.
   - `ThreadLocal`을 이용해 인증 정보를 저장하며, 멀티 스레드 환경에서도 요청 컨텍스트에 자유롭게 접근할 수 있습니다.
3. **`MemberAuditorAware`**:
   - 스프링 JPA의 `AuditorAware<T>` 인터페이스를 구현한 클래스입니다.
   - 생성자 및 수정자 필드에 저장할 식별자 값을 제공합니다.
4. **`Persistance Layer`**:
   - 사용자가 직접 구현하지 않는 추상화된 영속성 레이어를 나타냅니다.

<br/>

## 기능 구현하기 

### 감사 정보를 위한 기본 엔티티 설정

감사 정보는 보통 시간 정보와 사용자 정보로 나눌 수 있습니다. 시간 정보는 대부분의 엔티티에서 필요하지만, 사용자 정보는 선택적으로 적용하는 경우가 많습니다. 따라서 상황에 맞게 두 정보를 각각의 엔티티로 모델링했습니다.



```java
@MappedSuperclass
@EntityListeners(AuditingEntityListener.class)
public abstract class BaseTimeEntity {

    @CreatedDate
    @Column(updatable = false)
    private LocalDateTime createdAt;

    @LastModifiedDate
    private LocalDateTime lastModifiedAt;

    ...
}
```

위의 `BaseTimeEntity`는 생성일시와 수정일시 정보를 포함하고 있습니다.

- `@MappedSuperclass`를 사용하면 공통 필드를 상속받을 수 있어, 각 엔티티에서 간편하게 시간 정보를 추가할 수 있습니다.
- `AuditingEntityListener`를 사용하여 생성 및 수정 시점을 자동으로 추적할 수 있습니다.



```java
@MappedSuperclass
@EntityListeners(AuditingEntityListener.class)
public abstract class BaseTimeMemberEntity extends BaseTimeEntity {

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "created_by")
    @CreatedBy
    private Member createdBy;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "last_modified_by")
    @LastModifiedBy
    private Member lastModifiedBy;

    ...
}
```

`BaseTimeMemberEntity`는 시간 정보와 더불어, 생성자와 수정자 정보를 포함하고 있습니다. 

- 사용자 정보(닉네임, UUID 등)를 그래프 탐색으로 조회하기 위해 외래 키 제약조건을 설정했습니다. 상황에 따라 제거할 수 있습니다.



```java
@EnableJpaAuditing(modifyOnCreate = false)
@SpringBootApplication
public class ServerApplication {

	public static void main(String[] args) {
		SpringApplication.run(ServerApplication.class, args);
	}

}
```

`@EnableJpaAuditing`을 추가하여 관련 설정을 활성화하고 의존성을 등록합니다.

- `modifyOnCreate`은 생성 이벤트를 수정으로 취급할지 결정하는 옵션입니다. 참이면 생성 시 수정일자 및 수정자 정보가 저장됩니다.
- `auditorAwareRef` 로 사용자 식별자를 제공하는 빈 이름을 지정할 수 있습니다. 저는 별도로 빈을 등록할 것이기 때문에 지정하지 않았습니다.

<br/>

### 인증 정보 저장하기

```java
@Slf4j
public final class AuthenticationContextHolder {

    private AuthenticationContextHolder() {}
  
    private static final ThreadLocal<AuthenticationContext> contextHolder = new ThreadLocal<>();

    public static void setContext(AuthenticationContext context) {
        log.debug("[AuthenticationContextHolder.setContext] set context = {}", context);
        contextHolder.set(context);
    }

    public static AuthenticationContext getContext() {
        log.debug("[AuthenticationContextHolder.getContext] get context = {}", contextHolder.get());
        return contextHolder.get();
    }

    public static void clear() {
        contextHolder.remove();
    }

}
```

인증 정보를 저장 및 조회하는 `AuthenticationContextHolder`를 구현했습니다.

- 요청 전역에서 손쉽게 접근하기 위해 정적 메소드를 사용했습니다. 정적 클래스이기 때문에 생성자를 `private`로 보호해 인스턴스 생성을 방지했습니다.
- `ThreadLocal` 은 스레드 저장소 접근을 추상화한 클래스입니다. 멀티 스레드 환경에서 `Thread-Safe` 를 보장하기 때문에 정적 메서드 및 속성으로 사용할 수 있습니다.

<br/>

### 사용자 정보 제공하기

이제 감사 필드에 저장할 시용자의 식별자 값을 제공해야 합니다. 이는 `AuditorAware<T>` 인터페이스를 구현하고, 스프링 빈으로 등록하면 됩니다.



```java
@RequiredArgsConstructor
public class MemberAuditorAware implements AuditorAware<Member> {

    private final MemberRepository memberRepository;

    @Override
    public Optional<Member> getCurrentAuditor() {
        final AuthenticationContext context =
                AuthenticationContextHolder.getContext();


        final Member member = context.member()
                .orElseGet(() -> {
                    final Member foundMember = memberRepository.findByUuid(context.uuid())
                            .orElseThrow(AuthorizationFailException::new);

                    AuthenticationContextHolder.setContext(AuthenticationContext.of(foundMember));

                    return foundMember;
                });


        return Optional.of(member);
    }

}
```

저장할 사용자 정보를 제공하는 `MemberAuditorAware`를 구현했습니다. 

- `AuthenticationContextHolder`에서 사용자 정보를 조회한 뒤 반환합니다. 
- 조회된 값이 없으면 레파지토리에서 사용자를 조회해서 `AuthenticationContextHolder`에 저장합니다.



```java
@Configuration
public class AopConfig {
		
  	...
      
    @Bean
    public AuditorAware<Member> memberAuditorAware(MemberRepository memberRepository) {
        return new MemberAuditorAware(memberRepository);
    }

}
```

별도의 Configuration 파일을 작성해 구현한 `MemberAuditorAware`를 스프링 빈으로 등록했습니다. `@Component` 어노테이션을 붙이거나, `@EnableJpaAuditing` 의 `audtiorRef`에 이름을 지정해도 됩니다.

<br/>

## 트랜잭션 문제 해결하기

### 문제 상황 인식하기

![image](https://github.com/user-attachments/assets/d607b773-0eab-4e30-aa53-6347fe2aaf01)

구현한 코드를 테스트한 결과, `TransactionSystemException` 예외가 발생한 것을 확인할 수 있습니다. 해당 예외는 스프링에서 데이터를 커밋(Commit)해 영속화하려 했지만, 이에 실패해 롤백(Rollback) 되었다는 의미입니다.

![image](https://github.com/user-attachments/assets/5f90d507-47aa-438d-b3c6-f1119485914a)

로그를 살펴보면 `detached entity passed to persist` 예외 메시지를 확인할 수 있습니다. 이는 엔티티가 `detached` 상태로 변경되어 영속화가 실패했음을 의미합니다.



<img src="https://psvm.kr/posts/tutorials/jpa/3-em-and-persistence-context/entity-lifecycle.svg" /> 	

JPA에서 트랜잭션이 종료될 때 엔티티는 `detached` 상태로 전이됩니다. `AuditorAware<T>` 호출 시점은 `flush()` 이전이므로, 엔티티를 새로 생성하는 경우 문제는 발생하지 않습니다.



```java
public interface MemberRepository extends JpaRepository<Member, Long> {

    @Query("SELECT m FROM Member m WHERE u.auth.openId = :openId")
    Optional<Member> findByOpenId(String openId);

    @Query("SELECT m FROM Member m WHERE m.uuid = :uuid")
    Optional<Member> findByUuid(String uuid);

}
```

하지만 JPQL로 사용자를 조회해야 하는 경우는 다릅니다. 이 때, 영속성 컨텍스트의 동일성(Identity) 보장을 위해 1차 캐시와 쓰기 지연 저장소를 `flush()` 합니다. 이러한 특성 때문에 **엔티티를 변경하는 경우** 문제가 생길 수 있습니다.





#### 새로운 엔티티를 생성하는 경우

```mermaid
sequenceDiagram

	box Entity Status
	participant entity as Entity
	end
	participant auditorAware as MemberAuditorAware
	participant auditListener as AuditingEntityListener
	participant persistLayer as Persistance Layer
	
	activate entity
	auditListener ->> auditorAware: 식별자 요청
	
	entity->>entity: New/transient
	
	auditorAware ->> persistLayer: 사용자 조회
	
	rect rgb(191, 223, 255)
	persistLayer ->> persistLayer: 영속성 컨텍스트 flush()
		note right of entity: 영속(Managed) 상태가 아니므로 <br/> 삽입(INSERT) 쿼리가 실행되지 않음
	end
	persistLayer ->> persistLayer: 조회 쿼리 실행
	persistLayer ->> auditorAware: 사용자 반환
	
	auditorAware ->> auditListener: 식별자 반환
	
	deactivate entity
	rect rgb(191, 223, 255)
		auditListener ->> persistLayer: 엔티티 저장(Persist)
		activate entity
		note right of entity: 엔티티의가 영속(Manage) <br/>상태로 전이됨
	end
	
	entity->>entity: Managed
	deactivate entity
	
```

새로운 엔티티를 생성하는 경우는 문제가 발생하지 않습니다.

- `MemberAuditorAware`는 저장 전 상태인  `@PrePersist` 이벤트 때 동작하므로, 해당 시점의 엔티티는 비영속(New) 상태입니다. 그래서 영속성 컨텍스트가 `flush()` 되더라도 상태가 전이되지 않습니다.
- 저장 시점에는 엔티티가 비영속(New) 상태이므로, 정상적으로 저장됩니다.



#### 기존 엔티티를 변경하는 경우

```mermaid
sequenceDiagram

	box
	participant entity as Entity
	end
	participant auditorAware as MemberAuditorAware
	participant auditListener as AuditingEntityListener
	participant persistLayer as Persistance Layer
	
	activate entity
	auditListener ->> auditorAware: 식별자 요청
	
	entity->>entity: Managed
	deactivate entity
	
	auditorAware ->> persistLayer: 사용자 조회
	
	activate entity
	rect rgb(191, 223, 255)
	persistLayer ->> persistLayer: 변경 쿼리 실행
		note right of entity: Entity가 detached 상태로 전이함
	end
	persistLayer ->> persistLayer: 조회 쿼리 실행
	persistLayer ->> auditorAware: 사용자 반환
	
	auditorAware ->> auditListener: 식별자 반환
	
	rect rgb(255, 160, 160)
		auditListener ->> persistLayer: 엔티티 저장 시도
		note right of entity: detached 상태인 엔티티를 <br/> persist() 시도해 예외 발생
	end
	
	entity->>entity: Detached
	deactivate entity
	
```



하지만 기존 엔티티를 변경하는 경우, 아래처럼 상태가 전이되어 문제가 발생할 수 있습니다.

- `AudtiorAware<Member>`에서 영속성 컨텍스트가 `flush()` 됩니다. 이 때, 엔티티는 `detached` 상태로 전이됩니다.

- `AuditingEntityListener`가 엔티티를 저장하려는 시점에 이미 엔티티가 `detached` 된 상태입니다. 그러므로 `detached entity passed to persist`  에외가 발생합니다.



```java
@RequiredArgsConstructor
public class MemberAuditorAware implements AuditorAware<Member> {

    private final MemberRepository memberRepository;

    @Override
    public Optional<Member> getCurrentAuditor() {
        final AuthenticationContext context =
                AuthenticationContextHolder.getContext();

        final Member member = context.member()
                .orElseGet(() -> {
                    final Member foundMember = memberRepository.findById(152L)
                            .orElseThrow(AuthorizationFailException::new);

                    AuthenticationContextHolder.setContext(AuthenticationContext.of(foundMember));

                    return foundMember;
                });


        return Optional.of(member);
    }

}

```

실제로 위와 같이 `memberRepository.findById(152L)` 로 코드를 바꾸면, 영속성 컨텍스트를 `flush()` 하지 않아 문제가 발생하지 않습니다.

<br/>

### 문제 상황 해결하기


이 문제를 해결하려면, 사용자를 조회 시 **영속성 컨테스트가 `flush()`되는 상황을 방지**해야 합니다. 이를 위해 영속성 컨텍스트의 동작 원리를 살펴볼 필요가 있습니다.





![object-life-cycle](https://aishwaryavaishno.wordpress.com/wp-content/uploads/2013/06/object-life-cycle1.png?w=300&h=286)





 Hibernate는 영속성 컨텍스트를 `Session` 으로 구현하고 있습니다. `Session` 은 트랜잭션의 생명 주기에 맞춰 동작하므로, 각 트랜잭션은 독립적인 영속성 컨텍스트를 가집니다.



즉, **사용자 조회를 별도의 트랜잭션에 수행**하여 문제를 해결할 수 있습니다. 조회 시의트랜잭션 독립적인 영속성 컨텍스트를 사용하므로, 외부에는 어떠한 영향도 끼치지 않기 때문입니다.



#### 독립적인 트랜잭션 부여하기

![tx prop required](https://docs.spring.io/spring-framework/reference/_images/tx_prop_required.png)

스프링에서 `@Transacional`의 `propagation` 속성으로 트랜잭션 전파 레벨을 지정할 수 있습니다. 기본값은  `REQUIRED` 으로, 위와 같이 상위 트랜잭션이 존재하면 그대로 사용합니다.



![tx prop requires new](https://docs.spring.io/spring-framework/reference/_images/tx_prop_requires_new.png)

전파 레벨이 `REQUIRES_NEW` 라면 상위 트랜잭션이 있어도 새로운 트랜잭션을 생성합니다. 이 때, 기존 트랜잭션은 새 트랜잭션이 완료될 때까지 잠시 정지됩니다.  즉,  `REQURIES_NEW`  전파 레벨의 트랜잭션은 격리된 영속성 컨텍스트를 가질 수 있습니다. 



```java
@RequiredArgsConstructor
public class MemberAuditorAware implements AuditorAware<Member> {

    private final MemberRepository memberRepository;

    @Override
    @Transactional(readOnly = true, propagation = Propagation.REQUIRES_NEW)
    public Optional<Member> getCurrentAuditor() {
        final AuthenticationContext context =
                AuthenticationContextHolder.getContext();

        final Member member = context.member()
                .orElseGet(() -> {
                    final Member foundMember = memberRepository.findByUuid(context.uuid())
                            .orElseThrow(AuthorizationFailException::new);

                    AuthenticationContextHolder.setContext(AuthenticationContext.of(foundMember));

                    return foundMember;
                });

        return Optional.of(member);
    }

}
```

`MemberAuditorAware`에 읽기 전용 트랜잭션을 지정하고, `REQUIES_NEW` 전파 레벨을 부여헀습니다. 

- `readOnly = true` 를 설정하면 변경 감지(Dirty Checking) 기능이 비활성화되어 성능이 향상됩니다.



#### 문제가 해결되었는지 확인하기

<img width="942" alt="image" src="https://github.com/user-attachments/assets/a440d63b-fe58-4f84-901b-d69e514523ee" />

문제가 해결되었는지 새로운 엔티티를 추가한 결과, 정상적으로 작동함을 확인할 수 있습니다.



<img width="942" alt="image" src="https://github.com/user-attachments/assets/a74d559e-e2d9-423c-aaf5-88bd45739140" />

기존 엔티티를 수정하는 경우도 정상 작동합니다.


<br />


## 마치며

  
이번 글에서는 Spring Data JPA의 Auditing 기능을 활용해 UUID를 Sequential ID로 바꾸어 저장하는 방법과, 트랜잭션 관련 문제를 해결한 경험을 공유했습니다.



이번 경험에서 기술의 작동 원리와 지식이 문제 해결에 얼마나 중요한지 실감할 수 있었습니다. 또, 문제 해결 과정에서 엔티티의 생명 주기와 영속성 컨텍스트에 대해 학습할 수 있는 좋은 기회였습니다.


<br />


> ### References
>
> - https://aishwaryavaishno.wordpress.com/2013/06/07/hibernate-persistent-context-and-objects-lifecycle/comment-page-1/
> - https://psvm.kr/posts/tutorials/jpa/3-em-and-persistence-context
> - https://youngchulshin.tistory.com/18
> - https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/tx-propagation.html


<br/>