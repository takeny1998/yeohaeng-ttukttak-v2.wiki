<br/>

서비스 운영에서 데이터의 생성 및 수정 정보를 정확하게 기록하고 추적하는 것은 매우 중요합니다. 이를 위해 Spring Data JPA에서는 **Auditing** 기능을 표준으로 제공하고 있으며, 어노테이션과 인터페이스 구현을 통해 간편하게 적용할 수 있어 여러 프로젝트에서 널리 사용되고 있습니다.


<br/>

**여행뚝딱 서비스**에서는 권한 검사, 생성일 및 수정일 표시에 필요한 추적 정보를 관리하기 위해 Auditing 기능을 도입하게 되었습니다. 시간 정보는 자동 설정을 통해 간단히 적용할 수 있었으나, **사용자(Auditor) 정보**를 추적하는 데에는 다음과 같은 어려움이 있었습니다.

- 도메인 중심 개발을 지향하다 보니 객체 내에서 일대다 객체 그래프를 탐색해야 하는 경우가 많았습니다. 이로 인해, **JPA가 Auditor 정보와 사용자의 다대일 관계를 지정**해야 했습니다.
- JWT 토큰 기반 인증 시스템을 직접 구현하여 사용하고 있습니다. 대부분의 예제가 스프링 시큐리티를 기반으로 하기 때문에, **Auditing에 인증 정보를 어떻게 제공할지** 해결책을 찾아야 했습니다.
- 사용자 식별자를 보호하기 위해 외부에 UUID만 노출하고 있습니다. 하지만 DB에서는 Sequential ID를 사용하고 있어 **UUID만으로 값을 찾아 매핑**해야 했습니다.



이번 글에서는 위의 세 가지 문제를 하나씩 짚어가며, 이를 해결한 경험을 공유하려 합니다.



<br/>



### Auditor와 엔티티 연관관계 설정하기

```java
@MappedSuperclass
@EntityListeners(AuditingEntityListener.class)
public abstract class BaseTimeMemberEntity extends BaseTimeEntity {

    @CreatedBy
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "created_member_id")
    private Member createdBy;

    @LastModifiedBy
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "last_modified_member_id")
    private Member lastModifiedBy;

}
```

`Audtior` 정보를 관리하기 위한 `BaseTimeMemberEntity`를 구현했습니다.

- `@MappedSuperCalss` 및 `abastract` 키워드로 엔티티를 단독으로 사용하는 것을 방지했습니다.
- `@ManyToOne` 및 `@JoinColum`을 사용해 대상 엔티티와 사용자에 다대일 연관 관계를 지정했습니다.



<br/>



### AuditorAware 인터페이스 구현

`AuditorAware` 인터페이스는 엔티티 저장 전 Auditor 정보를 제공하는 역할을 합니다. 즉, **`Member` 엔티티를 제공하는 구현 클래스를 작성**해야 합니다. 일반적으로, 아래와 같이 Spring Security와 연동해 구현하는 경우가 많습니다.



```java
@Component
class SpringSecurityAuditorAware implements AuditorAware<User> {

    @Override
    public Optional<User> getCurrentAuditor() {
        return Optional.ofNullable(SecurityContextHolder.getContext())
                .map(SecurityContext::getAuthentication)
                .filter(Authentication::isAuthenticated)
                .map(Authentication::getPrincipal)
                .map(User.class::cast);
    }
}
```

하지만 직접 인증 기능을 구현해 사용하고 있어, 해당 구현체를 이에 따라 변경해야 했습니다.



> https://docs.spring.io/spring-data/jpa/reference/auditing.html



<br/>



### 해독한 토큰 정보를 AuditorAware에 전달하기

```java
public class AuthorizationAspect {
		
  	...

		@Around("@annotation(com.yeohaeng_ttukttak...Authorization)")
    public Object call(ProceedingJoinPoint joinPoint) throws Throwable {
				
      	// Authorization 헤더에서 Bearer 토큰을 추출한다.
        final String header = httpServletRequest.getHeader("Authorization");

        if (Objects.isNull(header) || !header.startsWith(TOKEN_PREFIX)) {
            throw new AuthorizationErrorException();
        }

        final String encodedToken = header.substring(TOKEN_PREFIX.length());
      
      	// Bearer 토큰을 검증하고 내용을 해독한다.
        final AuthenticationContext context = accessTokenService.decode(encodedToken);

        final Object[] args = joinPoint.getArgs();

        for (int i = 0; i < args.length; i++) {
            if (args[i] instanceof AuthenticationContext) {
                args[i] = context;
                break;
            }
        }

        return joinPoint.proceed(args);
    }
}
```

저희 프로젝트에서는 인증 정보를 직접 해독하고, 프록시 메서드(대부분 컨트롤러 메서드)의 파라미터로 넘겨주는 방식을 사용하고 있습니다. 그러나 **AuditorAware**는 애플리케이션의 횡단 관심사를 다루기 때문에, 인증 정보를 매개변수로 직접 전달할 수 없었습니다.



이를 해결하기 위해 스프링 MVC의 동작 원리를 간단히 알아보겠습니다. 스프링 MVC의 멀티스레드 아키텍처는 **한 요청당 하나의 스레드가 할당되어 요청을 처리**합니다. 그러므로 **스레드에 인증 정보를 저장한다면, HTTP 요청 컨텍스트 전역에 정보를 공유**할 수 있습니다.



<br/>



```java
@Slf4j
public class AuthenticationContextHolder {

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

인증 정보를 스레드에 저장, 조회하는 `AuthenticationContextHolder` 클래스를 구현했습니다.

- `Java`에서 스레드 저장소를 추상화해 제공하는  `ThreadLocal` 클래스를 활용했습니다.
- 인증 정보를 스레드 내에서 전역적으로 관리할 수 있어 `AuditorAware`에서 자유롭게 접근할 수 있습니다.



<br/>



```java
public class AuthorizationAspect {
  	...
		@Around("@annotation(com.yeohaeng_ttukttak...Authorization)")
    public Object call(ProceedingJoinPoint joinPoint) throws Throwable {
				
      	// Authorization 헤더에서 Bearer 토큰을 추출한다.
      	...
      
      	// Bearer 토큰을 검증하고 내용을 해독한다.
        final AuthenticationContext context = accessTokenService.decode(encodedToken);
      
      	// (추가) 인증 컨텍스트를 스레드에 저장한다.
        AuthenticationContextHolder.setContext(context);

        final Object[] args = joinPoint.getArgs();

        ...

        return joinPoint.proceed(args);
    }
}
```

이제 HTTP 요청 컨텍스트 안에서 자유롭게 인증 정보를 공유할 수 있습니다. `AuthorizationAspect` 에서  `AuthenticationContextHolder`에 해독한 인증 정보를 저장했습니다. 추후 `AudtiorAware`에서 이 값을 불러와 활용할 예정입니다.



<br/>



### AudtiorAware에서 사용자 정보 제공하기

```java
@RequiredArgsConstructor
public class AccessTokenAuditorAware implements AuditorAware<Member> {
  
  	private final MemberRepository memberRepository;

    @Override
    public Optional<Member> getCurrentAuditor() {
        final AuthenticationContext context =
                AuthenticationContextHolder.getContext();

        if (Objects.isNull(context)) {
            return Optional.empty();
        }
      
      	final Member foundMember = memberRepository.findByUuid(context.uuid());

        return Optional.ofNullable(foundMember);
    }
}

```

`Audtior` 정보를 `Member`와 다대일 연관 관계를 지정했기 때문에, `AuditorAware` 구현체에서 `Member` 엔티티를 반환해야 합니다. 처음에는 위처럼  `MemberRepository`를 통해 사용자를 조회해 반환했는데, 아래와 같은 예외가 발생했습니다.



<br/>



<img width="1402" alt="image" src="https://github.com/user-attachments/assets/a68d87c4-3730-4054-94ab-4a5c120c3d0b" />

이는  JQPL과 영속성 컨텍스트의 동작 문제에서 비롯됩니다. 사용자 엔티티는 UUID를 보조 식별자로 사용하고 있어, 엔티티를 조회하기 위해 JPQL를 작성해야 합니다.



<img width="874" alt="image" src="https://github.com/user-attachments/assets/4df75184-d267-4838-a53c-85b4028b606b" />

JPQL은 결과 값을 예측하기 힘들어, 영속성 컨텍스트의 일관성을 깨트릴 수 있습니다. 그러므로 JQPL 실행 전 영속성 컨테스트를 초기화(flush) 합니다. 이 때, 컨텍스트 안에 있는 엔티티가 위처럼 데이터베이스에 삽입됩니다.



이 상태에서 JPA는 `AuditorAware`에서 얻은 사용자 정보를 엔티티에 할당하고, 다시 데이터베이스에 삽입하려고 시도합니다. 결과적으로, 동일한 엔티티를 데이터베이스에 두 번 삽입하게 되어 `EntityExistsException`이 발생하게 되는 것입니다. 



따라서, `JPQL`을 사용하지 않고 영속성 컨텍스트에서 사용자 객체를 직접 조회해야 합니다.



<br/>



### NaturalId로 복합 식별자를 사용하자

```java
@Entity
@ToString
@NoArgsConstructor(access = PROTECTED)
public class Member {

    @Id @GeneratedValue
    private Long id;

    @NaturalId
    @Column(nullable = false, unique = true, updatable = false)
    private String uuid;
  
  	...
}
```

Hibernate에서 `@NaturalId` 어노테이션을 제공하는데, 해당 어노테이션을 붙인 속성을 식별자 대신 사용할 수 있습니다. `uuid` 칼럼 도한 기본 키 제약 조건을 만족하기 때문에,  `@NaturalId` 어노테이션을 지정했습니다.



이제 `uuid` 값으로 JPA 프록시를 만들 수 있습니다. 다만, 해당 기능은  JPA 표준이 아니라 Hibernate가 지원하는 기능이기 때문에, JPA 표준 인터페이스인  `EntityManager`에서는 사용할 수 없습니다. 그렇기 때문에, Hibernate의 `SessionFactory`를 사용해야 합니다.





<br/>



```java
@Configuration
public class AopConfig {
		
  	...

    @Bean
    public AccessTokenAuditorAware accessTokenAuditorAware(
            EntityManagerFactory entityManagerFactory) {

        final SessionFactory sessionFactory =
                entityManagerFactory.unwrap(SessionFactory.class);

        return new AccessTokenAuditorAware(sessionFactory);
    }
}

```

이를 위해 Hibernate가 구현한 `EntityManagerFactory`에서 구현체인 `SessionFactory`를 추출할 수 있습니다.



```yaml
  jpa:
    properties:
      hibernate:
      	...
        current_session_context_class: org.springframework.orm.hibernate5.SpringSessionContext
```

스프링이 자동 구성한 빈을 불러오지 않았기 때문에, 바로 사용하면 `No CurrentSessionContext configured` 예외가 발생합니다. 이를 해결하기 위해 위 설정을 추가해, 명시적으로 스프링 트랜잭션 처리 기능과 연동해야 합니다.



<br/>



```java
@Slf4j
@RequiredArgsConstructor
public class AccessTokenAuditorAware implements AuditorAware<Member> {

    private final SessionFactory sessionFactory;

    @Override
    public Optional<Member> getCurrentAuditor() {
        final AuthenticationContext context =
                AuthenticationContextHolder.getContext();

        if (Objects.isNull(context)) {
            return Optional.empty();
        }

        final Session session = sessionFactory.getCurrentSession();

        final Member memberRef = session
                .bySimpleNaturalId(Member.class)
                .getReference(context.uuid());

        log.debug("[AccessTokenAuditorAware.getCurrentAuditor] Created Proxy: uuid={}, loaded={}",
                context.uuid(),
                sessionFactory.getPersistenceUnitUtil().isLoaded(memberRef));

        return Optional.ofNullable(memberRef);
    }
}

```

이제  `HibernateSession` 을 얻고, `bySimpleNatureId` 를 호출해  `NatureId`로 프록시를 만들어 반환했습니다. 상황에 따라 즉시 로딩을 사용해도 됩니다.



<br/>



<img width="1652" alt="image" src="https://github.com/user-attachments/assets/77cecd67-6658-4b4d-97b0-60b939278f89" />

<img width="1143" alt="image" src="https://github.com/user-attachments/assets/76722175-c90d-4e68-a6bb-b7fa2de70f3a" />

`TravelPlanComment` 객체에 `BaseTimeMemberEntity`를 연결하여 테스트를 해보겠습니다. 그 결과, Auditor 정보가 정상적으로 입력된 것을 볼 수 있습니다.



<br/>



이번 포스팅에서 Spring Data JPA의 Auditing 기능을 활용하며 겪은 문제와 해결 과정을 공유했습니다. 문제 해결 과정에서 Spring MVC, Spring Data JPA에 대한 동작 원리를 복습할 수 있는 좋은 기회였습니다. 같은 문제를 겪고 계시는 분들께 도움이 됬으면 좋겠습니다.

