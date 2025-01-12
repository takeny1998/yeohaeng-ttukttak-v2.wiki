### TODO

**어제 하지 못했던 TODO 목록**

- [x] Audtior 문제 고치기

**오늘 수행할 TODO 목록**

- [x] 애플리케이션 기능 구현
  - [x] 바텀 시트 라이브러리 적용하기
  - [x] 댓글 삭제 기능 연동

**우선순위가 낮은 TODO 목록**

- [ ] API Documentation 작성하기
  - [ ] 인증 및 사전 준비
  - [ ] 여행 계획 API
- [x] 번역 키 관리를 영어 원문으로 변경
- [ ] 도시 선택 UI 고도화
- [x] 애플리케이션 `httpService` 개선
  - [x] Method 및 Uri Enum으로 변경
  - [x] 인증 정보를 서비스 안에서 호출하도록 변경
- [ ] `AsyncNotifierProvider`로 마이그레이션



| 댓글 수정 & 삭제                                             | 액션 시트                                                    |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| ![Simulator Screen Recording - iPhone 15 Pro Max - 2024-12-17 at 12 20 34](https://github.com/user-attachments/assets/85d732f9-b2b8-4324-90ab-2dee4d051d23) | <img src="https://github.com/user-attachments/assets/a84c3bc9-5682-4883-8837-3d265b316848" width="320px" /> |



### Audtior 문제 고치기

발견한 문제는 아래와 같다.

- 엔티티 생성 시 `createdAt` 뿐만 아니라, `lastModifiedAt`도 할당된다.
- 여행 계획 수정 시 `lastModifiedBy` 할당에 트랜잭션이 닫혔다는 에러가 발생함.
  (Session/EntityManager is closed)



두 번쨰 문제를 파악해보자.

- 맨 뒤의 계획(`TravelPlan`) 엔티티를 지정했을 때는 문제가 발생하지 않는다.
- 한번 트랜잭션 예외가 발생하면, 동일한 엔티티에 후속 수정 요청을 보내도 계속 예외가 발생한다.



자세한 내막은 파악하지 못했지만, 아마 영속성 전이(`Cascade`)된 다른 엔티티를 저장할 때 발생하는 것 같다.

- 여행 계획의 순서를 변경하면서, 뒤에 있는 계획의 순서 칼럼에 1씩 더한다. 
- 즉, 여행(`Travel`) 엔티티에서 영속성 전이로 여러 계획 엔티티를 저장하는데 문제가 있는 것으로 추정된다.



그렇다면 Seq ID 말고 UUID를 감사 필드에 지정하면 되는 것 아니야?

- 그러면 두 ID를 복합적으로 사용하는 이유가 없다. 외부 노출된 UUID가 다른 사용자에게 노출된 경우, 이를 변경해야 한다.
- 그런데 데이터베이스에서 PK를 변경하는 비용이 너무 크다. 감사 필드는 여러 엔티티에 연결되 있는데, 이를 전부 변경할 수 있는가?



> https://windy7271.tistory.com/entry/SpringJPA-Entity-%EC%97%90%EC%84%9C-UUID-vs-AutoIncrement



가장 큰 문제는 JWT 토큰의 UUID 만으로 Seq ID를 조회해야 한다는 점이다. 가장 중요한 점은 "조회 시 애플리케이션 트랜잭션"과는 아예 독립적인 트랜잭션이여야 한다.



찾아보니, `REQUIRES_NEW` 전파 레벨이 **"이전 트랜잭션을 잠시 보류하고, 신규 트랜잭션을 생성한다"**라고 되어 있다. 이를 사용하면 `AuditorAware`에서 발생했던 트랜잭션 문제가 해결되지 않을까?



> https://velog.io/@stpn94/JPA%EC%97%90%EC%84%9C-Transaction%EC%9D%98-%EC%A0%84%ED%8C%8C
> https://stackoverflow.com/questions/14223649/how-to-implement-auditoraware-with-spring-data-jpa-and-spring-security



```java
@RequiredArgsConstructor
public class MemberAuditorAware implements AuditorAware<Member> {

    private final MemberRepository memberRepository;

    @Override
    @Transactional(readOnly = true, propagation = Propagation.REQUIRES_NEW)
    public Optional<Member> getCurrentAuditor() {
        final AuthenticationContext context =
                AuthenticationContextHolder.getContext();

        return memberRepository.findByUuid(context.uuid());
    }

}
```

위처럼 트랜잭션의 전파 레벨을 `REQUIRES_NEW`로 변경했다. 약 50번 정도 업데이트해도 문제가 발생하지 않았다.

- 중간에 트랜잭션이 하나 더 생기지만, Hibernate 구현체에 의존성을 지울 수 있는 장점도 있다.



### 바텀 시트 라이브러리 적용하기

그냥 직접 `iOS` 스타일로 액션 시트를 제작하기로 했다.

- `ActionSheetItem`을 각각 행동의 이름, 동작 콜백을 받도록 구현한다.
- 이를 리스트로 받는 `ActionSheet` 를 구현한다.



### 애플리케이션 `httpService` 개선

애플리케이션의 `httpService`는 아래 동작을 수행하는 컴포지드 클래스이다.

- 서버 응답을 해독해 성공, 실패, 에러 등 데이터 및 예외를 변환한다.
- 인증 정보를 `authService`에서 찾고, 서버 인증 방식에 맞게 주입한다.
- 현재 로케일에 맞는 서버 응답을 가져온다.



하지만 현재 코드는 `Dio` 패키지를 가지고 HTTP 통신을 수행한다. 이 경우, 아래의 문제 소지가 생긴다.

- 특정 구현 기술에 종속된다. `Dio`에서 다른 패키지로 변경했을 때 사이드 이펙트가 생긴다.
- 내부에서 인증 정보를 다룰 때 순환 참조가 생길 수 있다.



그래서 `HttpClient`라는 인터페이스를 만들어 추상화할 것이다. 

- `Http` 요청-응답에 필요한 헤더 제공
- 각 Http Method 마다 요청-응답
- HTTP 요청 시 발생한 예외를 처리



`HttpService`를 서버 통신에 대한 모든 역할을 수행하도록 변경헀다.

- 위 역할에 더불어, 본래 `AuthService`의 토큰 인증/인가의 책임을 해당 서비스에서 수행한다.



### 도시 선택 UI 고도화

![대한민국 행정구역(SHP) GeoJSON 으로 변환하는 법](https://park9eon.com/content/images/size/w2000/2021/08/Screen-Shot-2021-08-30-at-3.49.58-AM-1.png)

현재 리스트형 도시 선택 UI가 더럽게 불편하다는 제보가 들어왔다. 그래서 위처럼 도시를 선택하면 바로 영역이 보이도록 개선해볼 것이다.



찾아보니 공간 정보가 담긴 `shp` 파일을 렌더링해야 한다는 것을 알았다.

- 구조는 잘 모르지만, 내부에 장소 선택을 위한 경계 정보가 있나 보다. 웹사이트에서 업로드해보니 선택 가능하다 :)

  

`flutter_maps` 라이브러리에 바로 사용할 수 있을까? 생각해봤는데, `shp` 종류는 없고 `geoJson`으로 변경해야 한다.

- 모든 파일을 업로드해야 선택 시 데이터 정보가 남아있다!
- 원본을 바로 변경하면 한개 시/도 기준 약 `2MB` 가 소요된다.
  - 그렇게 자세한 정보는 필요 없으니 `Simplify`로 포인트를 줄여보자.
  - `3%` 정도로 줄였더니 `72kb`로 용량도 줄었다. 또, 사용자가 보기에 간소화되니 좋다.







`-proj wgs84`로 좌표계 지정을 해줘야 한다.



> https://park9eon.com/how-to-convert-to-korea-shp-geojson/
> https://norwegian-forest-cat.tistory.com/250
> https://helpcenter.flourish.studio/hc/en-us/articles/8827921931919-How-to-merge-regions-with-Mapshaper







## 학습메모



## 학습메모

### Transactional의 전파 



### Transactional의 ReadOnly?

트랜잭션을 읽기 전용으로 지정했을 때, **JPA의 변경 감지(Dirty checking)을 수행하지 않아** 성능 상 이점을 얻을 수 있다.

JPA는 변경 감지라는 강력한 수정 기능을 지원한다. 트랜잭션이 읽기 전용 모드면, JPA는 이를 수행하지 않는다. 

- 조회한 엔티티의 값 변경을 커밋 시 자동으로 추적하고 DB에 반영한다.
- 다만, 변경을 추적하기 위해 영속성 컨텍스트의 최초 Snapshot을 저장해야 한다.



> https://hungseong.tistory.com/74



### Jpa에서 생성 시 `lastModifiedAt` 지정하지 않기

```java
public @interface EnableJpaAuditing {

	/**
	 * Configures whether the entity shall be marked as modified on creation. Defaults to {@literal true}.
	 *
	 * @return
	 */
	boolean modifyOnCreate() default true;
  
  ...
    
}

```

`@EnableJpaAuditing` 어노테이션의 `modifyOnCreate` 속성을 `false`로 지정한다.



> https://stackoverflow.com/questions/50194996/lastmodifieddate-causes-additional-update-in-database