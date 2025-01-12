### TODO

#### 오늘 수행할  TODO 목록

관광지 추천 UI 개선하기

- [x] 관광지 추천 시 평점, 방문 이유 데이터 집계하기
- [x] 카테고리별로 그룹화해 추천하는 방식 제거하기
- [ ] 관광지 일정 추가 기능 구현하기



**API 문서 개선하기**

- [x] API 문서화 도구 다시 선택하기

  > Postman 사용했는데 스키마, 응답 구조화가 어렵다.

- [x] 공통 내용 작성하기: 인증 및 사전 준비

- [x] 여행 계획 API 작성하기

- [ ] API 문서 배포하기 

- [ ] PR 생성 시 API 문서 연동 & 변동 내역 게시하기



#### **앞으로 수행할 TODO 목록**

- [ ] `AsyncNotifierProvider`로 마이그레이션
- [ ] API 레퍼런스 아키텍처 설계
- [ ] 애플리케이션 연관 아키텍처 프록시 구조 도입하기
- [ ] Route 이벤트로 관리하기
- [ ] 여행 이름에 비속어 필터 적용하기
- [ ] 백엔드 DB 수준의 국제화 조회 구현하기
- [ ] 권한 검사를 AOP로 수행할 수 있을까 생각해보기
- [ ] 감사(Audit) 정보 DTO로 공통화하기
- [ ] 여행 이름, 통계 정보 이벤트 리스너로 변경 자동화하기
- [ ] 여행 계획 수정 API 버그 해결하기
  - `willVisitOn` 필드의 `null` 체크가 빠져있음
  - 한 필드만 `null`이 아니어도 요청 가능하게 처리해야 함
- [ ] 관광지 추천 페이지(UI) 개선하기
  - 전체 관광지 여행 목록 별도 UI로 분리하기
  - 여행기 추천 페이지 분리하기
- [ ] 서버 예외 처리 구조 변경하기
  - 각 예외를 세분화해 어노테이션으로 전달할 수 있도록 개선하기
  - 추상화를 적용해, 메세지 찾기 실패 시 상위 클래스의 메세지 가져오기
- [ ] Swagger 공통 예외 처리 변경하기 
  - JavaDoc의  `@throw` 를 가져올 수 있는지 확인하기



#### 개인적인  TODO 목록

- [ ] 시놀로지 NAS 파일 백업, 업그레이드하기



#### **문서화가 필요한 TODO 목록**

**백엔드 아키텍처 포스팅**

- [x] ~~UUID를 PK로 사용하면 안되는 이유~~
  - [ ] JPA 프로젝트에서 UUID, ID 병행 식별자 사용하기
- [x] ~~UUID 보다 효율적으로 사용하기 (Binary, Base64)~~
- [ ] JWT 토큰 안전하게 활용하기, 해독된 데이터 공유하기

- [x] ~~JPA Auditing 포스팅~~
  - [x] ~~사용자 정보 FK 연관 관계로 관리하기~~
  - [x] ~~UUID를 Sequential ID로 Mapping해 저장하기~~

- [ ] 관광지 추천 시스템 포스팅하기
  - [ ] 각도 및 거리 기반 유사도 알고리즘 비교하기
  - [ ] 베이지안 평균 기법 소개 및 적용하기
- [ ] API 예외 처리

**애플리케이션 관련 포스팅**

- [ ] 추상화를 활용한 유연한 전역 예외 처리 구조 관리하기
- [ ] Callback 패턴을 이용한 전역 비동기 로딩 기능 구현
- [ ] Fallback에 유리한 국제화 키 관리법





### Swagger Annotation 알아보기



#### @Tag

```java
@RestController
@RequestMapping("/api")
@Tag(name = "greeting", description = "Test용 api endpoint 설정입니다. ")
public class GreetingController {
  // ... 생략
}
```

컨트롤러 하위 엔드포인트들이 어떤 그룹에 속하는지 알려주는 어노테이션이다.



#### @Operation

```java
@Operation(
    operationId = "greeting",
    summary = "Greeting 테스트용 오퍼레이션입니다. ",
    description = "이름을 입력받아 해당 이름에 대한 인사를 수행합니다. ",
    tags = { "greeting" },
    responses = {
            @ApiResponse(responseCode = "200", description = "successful operation", content = {
                    @Content(mediaType = "application/xml", schema = @Schema(implementation = String.class)),
                    @Content(mediaType = "application/json", schema = @Schema(implementation = String.class))
            }),
            @ApiResponse(responseCode = "405", description = "Invalid input")
    }
)
@GetMapping("/greeting/{name}")
public ResponseEntity<String> greeting(
    ... 생략
}
```

엔드포인트에 대한 식별자, 설명, 반환 값을 지정하는 용도로 사용된다.



#### @Parameter

```java
public ResponseEntity<String> greeting(
        @Parameter(name = "name", description = "Name for Greeting", required = true, in = ParameterIn.PATH) @PathVariable String name) {
    return ResponseEntity.ok(String.format("Hello %s.", name));
}
```

파라미터 어노테이션은 엔드포인트의 파라미터에 대한 타입, 설명을 지정하는 용도로 사용된다. 



#### @Schema

```java
@Schema(description = "게시물 리스트 응답DTO")
@Getter
public class PostsListResponseDto {
    @Schema(description = "일자")
    private Long id;

    @Schema(description = "게시물 제목", defaultValue = "디폴트 제목", allowableValues = {"게시물1", "게시물2"})
    private String title;

    @Schema(description = "내용")
    private String content;

    @Schema(description = "수정일자")
    private LocalDateTime modifiedDate;

    public PostsListResponseDto(Posts posts) {
        this.id = posts.getId();
        this.title = posts.getTitle();
        this.content = posts.getContent();
        this.modifiedDate = posts.getModifiedDate();
    }
}
```

반환되는 DTO(=Schema)에 대한 정보를 작성한다. 

- `@Schema` 어노테이션은 DTO 클래스 및 하위 필드에 지정 가능하다.
- 설명뿐만 아니라 기본값, 필수 여부까지 지정할 수 있다.



> https://devnm.tistory.com/26
>
> https://devocean.sk.com/experts/techBoardDetail.do?ID=164919
>
> https://jeonyoungho.github.io/posts/Open-API-3.0-Swagger-v3-%EC%83%81%EC%84%B8%EC%84%A4%EC%A0%95/



#### @ApiResponse

```java
@ApiResponses(value = {
        @ApiResponse(responseCode = "200", description = "게시글 조회 성공", content = @Content(schema = @Schema(implementation = PostsResponseDto.class))),
        @ApiResponse(responseCode = "404", description = "존재하지 않는 리소스 접근", content = @Content(schema = @Schema(implementation = ErrorResponse.class))) })
@Operation(summary = "게시글 조회", description = "id를 이용하여 posts 레코드를 조회합니다.")
@GetMapping("/posts/{id}")
public PostsResponseDto findById(@PathVariable Long id) {
    return postsService.findById(id);
}
```

해당 어노테이션은 엔드포인트의 응답 결과를 미리 확인할 수 있게 해준다. 위처럼 별도 어노테이션에 선언해도 되고, `@Operation` 어노테이션 안에 설정해도 된다.



#### Javadoc 인식하기

```java
dependencies {
	implementation 'org.springframework.boot:spring-boot-starter-web'
	implementation 'org.springframework.boot:spring-boot-starter-validation'

	/* Documentation Dependency */
	implementation 'org.springdoc:springdoc-openapi-starter-webmvc-ui:2.6.0'
	annotationProcessor 'com.github.therapi:therapi-runtime-javadoc-scribe:0.13.0'
	implementation 'com.github.therapi:therapi-runtime-javadoc:0.13.0'

  ...
}
```

Springdoc은 JavaDoc을 읽어 API Documentation에 설명을 추가할 수 있다. 다만, 런타임에 JavaDoc을 읽을 수 있도록 위처럼 라이브러리를 추가해야 한다.



#### JavaDoc 작성하기

```java
/**
 * 사용자 여행 생성을 위한 요청(Request) 객체입니다.
 *
 * @param name 여행 이름으로 사용할 문자열.
 *             <ul>
 *                  <li>크기는 100Byte(euc-kr 기준)가 넘지 않아야 합니다.</li>
 *                  <li>이름에 한글, 영문, 공백( ), 콤마(,)를 사용할 수 있습니다.</li>
 *                  <li>입력하지 않은 경우, 자동 생성된 이름이 부여됩니다:</li>
 *                  <ul>
 *                      <li>선택한 도시(City)의 상위 지역(Province) 이름들로 구성됩니다.</li>
 *                      <ul>
 *                          <li><b>서울시 중구, 도봉구</b>: 서울 여행<br/></li>
 *                          <li><b>서울시 중구, 경기도 수원시</b>: 서울, 경기 여행</li>
 *                      </ul>
 *                      <li>각 지역(Province) 이름은 요청 언어에 따라 한국어 또는 영어로 변경됩니다.</li>
 *                  </ul>
 *            </ul>
 * @param startedOn 여행의 시작 날짜.
 *                  <ul>
 *                      <li>종료 날짜(endedOn)보다 같거나 빨라야 합니다.</li>
 *                  </ul>
 * @param endedOn 여행의 종료 날짜.
 *                <ul>
 *                      <li>시작 날짜(startedOn) 보다 같거나 느려야 합니다.</li>
 *                      <li>시작 날짜(startedOn) 기준으로 60일을 초과할 수 없습니다.</li>
 *                </ul>
 * @param companionTypes 동반자 타입 목록
 *                       <ul>
 *                          <li>최소 1개, 최대 3개까지 지정할 수 있습니다</li>
 *                       </ul>
 * @param motivationTypes 여행 동기 목록
 *                        <ul>
 *                          <li>최소 1개, 최대 5개까지 지정할 수 있습니다.</li>
 *                        </ul>
 * @param cityIds 방문할 도시의 식별자 목록
 *                <ul>
 *                    <li>도시(City) 엔티티의 식별자만 지정할 수 있습니다.</li>
 *                    <li>최소 1개, 최대 10개까지 지정할 수 있습니다.</li>
 *                </ul>
 */
public record CreateTravelRequest (

        String name,
        @NotNull LocalDate startedOn,
        @NotNull LocalDate endedOn,
        @NotNull List<CompanionType> companionTypes,
        @NotNull List<MotivationType> motivationTypes,
        @NotNull List<Long> cityIds
) { }

```

이제 제대로 작동하는지 확인해보자. 여행 생성 요청 DTO에 위처럼 JavaDoc을 작성하였다.



<img width="1047" alt="image" src="https://github.com/user-attachments/assets/34d419eb-fb66-421d-9f05-9cb8de364a3f" />

API Doc에 위 내용이 정상 입력된 것을 볼 수 있다. Swagger 어노테이션과 달리 JavaDoc은 네이티브하고, 특정 기술에 종속적이지 않다. Swagger 사용시 최대 단점을 이처럼 극복할 수 있다.



```java
@Tag(name = "travel", description = "사용자 여행과 관련된 API Collecion 입니다.")
public interface TravelDocument {
  
    @ApiResponses({
        @ApiResponse(description = "여행 생성 성공",
                content = @Content(schema = @Schema(implementation = ServerResponse.class)))
    })
    @Operation(description = "새로운 사용자 여행을 생성합니다.")
    ServerResponse<TravelAndCityListResponse> create(CreateTravelRequest request, AuthenticationContext context);

}

```

JavaDoc으로 커버되지 않는 API 응답, 태그 지정 등은 Swagger 어노테이션을 사용해야 한다. 운영 코드 침투에 부정적이라면 위와 같이 인터페이스로 분리할 수 있다.



#### 공통 응답 처리하기

<img width="981" alt="image" src="https://github.com/user-attachments/assets/2242781c-604d-4927-be7d-c1edf5e20795" />

공통 응답 객체를 사용하는 경우, 위처럼 사전에 지정된 필드 정보밖에 처리하지 못한다. 이는 런타임에 제네릭 정보를 가져올 수 없기 때문이다. 그러므로 `OperationCustomizer` 을 사용해 런타임의 제네릭 정보를 Operation JSON 정보에 주입해야 한다.



```java
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface ApiResponseExample {

    Class<? extends BaseException> value();

}
```

이를 위해 커스텀 어노테이션을 선언했다. 발생할 예외 클래스를 지정하면, 자동으로 `ServerErrorResponse` 로 변경하고 해당되는 값을 넣을 것이다.



```java
public class ExceptionResponseResolver {

    private ExceptionResponseResolver() {}

    public static ServerFailResponse resolveFailException(MessageSource messageSource, FailException exception, Locale locale) {

        final Map<String, String> error = new HashMap<>(
                Map.of("code", exception.code(),
                        "message", ExceptionResponseResolver.getMessage(messageSource, exception, locale)));

        if (Objects.nonNull(exception.field())) {
            error.put("field", exception.field());
        }

        return new ServerFailResponse(List.of(error));

    }

    public static ServerErrorResponse resolveErrorException(MessageSource messageSource, ErrorException exception, Locale locale) {

        final String message = ExceptionResponseResolver.getMessage(messageSource, exception, locale);

        return new ServerErrorResponse(exception.code(), message);
    }

    
    private static String getMessage(MessageSource messageSource, BaseException exception, Locale locale) {
        final Object[] arguments = resolveArguments(messageSource, exception, locale);
        return messageSource.getMessage(exception.code(), arguments, locale);
    }

    private static Object[] resolveArguments(MessageSource messageSource, BaseException exception, Locale locale) {
        ...
    }

}
```

서버 예외 메세지는 스프링 국제화 기능을 사용한다. 현재는  `ExceptionAdvice` 에서 메세지 번역을 수행한다. 설정에서는 해당 객체에 접근해서는 안되니 번역을 별도 `Util` 클래스로 이동하였다.



```java
public class AccessDeniedFailException extends FailException implements ArgumentException {

    static final String code = "ACCESS_DENIED_FAIL";

    final Class<?> target;

    public AccessDeniedFailException(Class<?> target) {
        super(code);
        this.target = target;
    }

    @Override
    public Object[] args() {
        return new Object[] { target.getSimpleName() };
    }
}

```

별도 `Argument` 를 설정하기 위해 어떻게 해야 할까.. 현재 예외 처리 구조는 위와 같이 인스턴스 파라미터를 기반으로 공통화된 것이 많다. 이를 어노테이션으로 불러올 수 없기 때문에, 예외 처리 구조를 바꿔야 한다.



또한 현재는  `Argument` 를 번역하면 안되는 상황(예, 리터럴 값 등)이 있으므로 이 또한 고쳐보자.



> https://dsjo.tistory.com/6
> https://gengminy.tistory.com/61



#### JavaDoc로 명세 작성하기

```java
@Tag(name = "여행 일정 (Travel Plan)")
@RestController
@RequestMapping("/api/v2/travels/{travelId}/plans")
@RequiredArgsConstructor
public class TravelPlanController {

    private final TravelPlanService travelPlanService;

    /**
     * 지정한 사용자 여행에 새로운 여행 일정을 추가합니다.
     *
     * <ul>
     *     <li>여행 생성자 및 참여자만 일정을 추가할 수 있습니다.</li>
     * </ul>
     *
     * @param travelId 일정을 추가할 여행의 식별자
     * @param request 추가할 여행 일정 정보
     * @return 변경된 여행의 일정 목록 정보
     */
    @PostMapping
    @Authorization
    public ServerResponse<TravelPlanListResponse> create(
            @PathVariable Long travelId,
            @RequestBody CreateTravelPlanRequest request,
            AuthenticationContext authorization) {

        travelPlanService.create(
                authorization.uuid(),
                travelId,
                request.placeId(),
                request.dayOfTravel());

        return responsePlanList(travelId);
    }
  
  	...
}
```

위와 같이 컨트롤러 코드에 JavaDoc을 작성하면 API 문서에 해당 내용이 반영된다. 원래 JavaDoc을 찾을 때 구현 클래스에 없으면 인터페이스까지 찾는데, 인터페이스의 주석은 찾지 못한다. 아마 라이브러리가 런타임에 동작하는 것과 연관이 있을까? 



아무튼, `@Tag` 어노테이션을 제외하면 완전히 운영 코드에  Swagger를 분리할 수 있다.



```java
/**
 * The type Spring doc javadoc provider.
 *
 * @author bnasslahsen
 */
public class SpringDocJavadocProvider implements JavadocProvider {

	/**
	 * The comment formatter.
	 */
	private final CommentFormatter formatter = new CommentFormatter();


	/**
	 * Gets class description.
	 *
	 * @param cl the class
	 * @return the class description
	 */
	@Override
	public String getClassJavadoc(Class<?> cl) {
		ClassJavadoc classJavadoc = RuntimeJavadoc.getJavadoc(cl);
		return formatter.format(classJavadoc.getComment());
	}
  
  ...
}
```

태그는 어떻게 표현할 수 있을까? 코드를 찾아보면, `JavaDoc` 을 읽기 위한 구현체인 `SpringDocJavadocProvider` 는 `therapi-runtime-javadoc-scribe` 라이브러리의 `ClassJavaDoc` 객체를 사용하고 있다.



```java
    ClassJavadoc createEnhancedClassJavadoc(Class<?> clazz) {
        assert getName().replace("$", ".").equals(clazz.getCanonicalName())
                : "Class `" + clazz.getName() + "` does not match class doc for `" + getName() + "`";

        Map<String, ClassJavadoc> classJavadocCache = new HashMap<>();

        classJavadocCache.put(clazz.getCanonicalName(), this);
        getAllTypeAncestors(clazz).forEach(cls -> classJavadocCache.put(cls.getCanonicalName(), RuntimeJavadoc.getSkinnyClassJavadoc(cls)));

        Map<MethodSignature, MethodJavadoc> methodJavadocs = new LinkedHashMap<>();
        Arrays.stream(clazz.getMethods())
                .forEach(method -> {
                    MethodJavadoc methodJavadoc = RuntimeJavadoc.getJavadoc(method, classJavadocCache);
                    if (!methodJavadoc.isEmpty()) {
                        methodJavadocs.put(MethodSignature.from(method), methodJavadoc);
                    }
                });

        if (methodJavadocs.isEmpty()) {
            return this; // didn't inherit anything.
        }

        return new ClassJavadoc(getName(), getComment(), fields, enumConstants, methodJavadocs, constructors,
                getOther(), getSeeAlso(), recordComponents);
    }
```

해당 객체를 생성하는 메서드 구문을 분석해보면, `Runtime` 에서 `Class` 이름을 받아오는 것을 확인했다. `Class<T>` 의 동작 구조를 변경하는건 어렵고 위험하므로, 다른 방법을 찾아야 한다.



`@RestController` 에 빈 이름을 지정할 수 있다. 다만, 빈 이름은 의존성 관리(DI)의 핵심이므로 이름을 한글로 지정하는 것은 꺼림직하다. 그러므로, `@Tag` 어노테이션을 유지하는게 최선인 것 같다.

- JavaDocs에 `@Serial` 값을 파싱할 수 있을까? 해당 태그에 관해 알아보고, 파싱을 시도해보자.



> https://github.com/dnault/therapi-runtime-javadoc/blob/main/therapi-runtime-javadoc/src/main/java/com/github/therapi/runtimejavadoc/ClassJavadoc.java#L121



###  Github Actions 로 배포하기



PR이 올라갈 때, 아래 내용을 자동화할 수 있을까? 알아보고 내일 수행해보자.

- 변경된 API 문서를 Github Wiki 혹은 별도 페이지에 호스팅한다.
- PR Comment에 변경 내역을 코멘트로 표시한다.



일단 Github Actions로 Wiki에 접근할 수는 있다. 

> https://github.com/marketplace/actions/github-wiki-action







## 학습메모

### JavaDoc 멀티 라인 입력하기

```java
/**
 * 사용자 여행 생성을 위한 요청(Request) 객체입니다.
 *
 * @param name 여행 이름으로 사용할 문자열.
 *             <ul>
 *                  <li>크기는 100Byte(euc-kr 기준)가 넘지 않아야 합니다.</li>
 *                  <li>이름에 한글, 영문, 공백( ), 콤마(,)를 사용할 수 있습니다.</li>
 *                  <li>입력하지 않은 경우, 자동 생성된 이름이 부여됩니다:</li>
 *                  <ul>
 *                      <li>선택한 도시(City)의 상위 지역(Province) 이름들로 구성됩니다.</li>
 *                      <ul>
 *                          <li><b>서울시 중구, 도봉구</b>: 서울 여행<br/></li>
 *                          <li><b>서울시 중구, 경기도 수원시</b>: 서울, 경기 여행</li>
 *                      </ul>
 *                      <li>각 지역(Province) 이름은 요청 언어에 따라 한국어 또는 영어로 변경됩니다.</li>
 *                  </ul>
 *            </ul>
```

JavaDoc에서 `HTML` 태그를 사용할 수 있다. 만약 불렛(Bullet) 리스트를 표시하고자 할 경우, `<ul>` 및 `<li>` 태그를 사용하면 된다.



> https://miaow-miaow.tistory.com/24



```java
/**
 * -- ex: looping through List of Map objects --
 * {@snippet :
 * for (int i = 0; i < list.size(); i++) {
 *      Map map = (Map)list.get(i);
 *      System.out.println(map.get("wordID"));
 *      System.out.println(map.get("word"));
 * }
 * }
 *
 * @param query - select statement
 * @return List of Map objects
 */
```

만약 코드를 입력하는 경우, `{@snippet: ...}` 구문을 사용할 수 있다.



> https://stackoverflow.com/questions/541920/multiple-line-code-example-in-javadoc-comment



### JavaDoc의 제약조건 기술 방법

제약조건은 크게 전제조건, 사후조건으로 나뉜다. 전제조건은 클라이언트가 지켜야할 의무를 나타내며, 사후조건은 메서드를 구현하는 개발자에게 부여되는 의무이다.



즉, 전제조건은 메서드를 실행하는데 필요한 조건이며, 사후조건은 메서드의 동작 내용을 설명한다. 만약 `divide(a, b)` 함수가 있다면, 전제조건은  `b` 가 0이 아닐 것이 될 것이고, 사후조건은 반환값이 `a / b` 여야 한다는 것이다.



JavaDoc에서는 전제조건을  `@Param` 에, 사후조건을  `@Return` 혹은 `@Throw` 에 기술해야 한다. 



```java
    /**
     * 지정한 여행 계획의 순서 및 방문 일자를 변경합니다.
     *
     * <ul>
     *     <li>여행 생성자 및 참여자만 일정을 추가할 수 있습니다.</li>
     * </ul>
     *
     * @param travelId 변경할 사용자 여행의 식별자
     * @param planId 이동할 여행 일정의 식별자
     * @param request 이동할 여행 일정 정보
     * @return 변경된 사용자 여행의 일정 목록
     *         <ul>
     *          <lu>지정한 일정 정보를 선택적으로 변경합니다.</lu>
     *          <li>지정한 순서와 같거나 큰 기존 계획의 순서를 뒤로 밉니다.</li>
     *         </ul>
     */
    @PatchMapping("/{planId}")
    @Authorization
    public ServerResponse<TravelPlanListResponse> move(
            @PathVariable Long travelId,
            @PathVariable Long planId,
            @Valid @RequestBody MoveTravelPlanRequest request,
            AuthenticationContext context) {

        travelPlanService.move(
                context.uuid(), travelId, planId, request.orderOfPlan(), request.willVisitOn());

        return responsePlanList(travelId);
    }
```

만약 여행 일정의 순서 변경은 사후조건이다. 그러므로 위처럼 `@Return` 에 기술해야 한다.



> https://statkclee.github.io/xwmooc-sc/novice/python/05-defensive.html



> https://jelong.tistory.com/entry/Java-javadoc%EC%9D%B4%EB%9E%80-%EC%A0%84%EC%A0%9C%EC%A1%B0%EA%B1%B4-%EC%82%AC%ED%9B%84%EC%A1%B0%EA%B1%B4-param-return-throw



### 