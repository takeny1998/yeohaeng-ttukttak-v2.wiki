### Postman으로 API 명세서 작성하기



Postman에서 API 문서를 만들 수 있다. 다른 툴도 많지만, 백엔드 개발자로써 Postman과 친숙하기에 이를 사용할 것이다.



![스크린샷 2024-12-14 오후 2.26.13](/Users/heebeom/Desktop/스크린샷 2024-12-14 오후 2.26.13.png)

API 명세에 사용할 예제를 만들어야 한다. 평소 사용하는 것처럼 요청-응답을 보내고, (1)번 버튼을 눌러 저장할 수 있다.



<img width="1264" alt="image" src="https://github.com/user-attachments/assets/d812b7a9-2f3f-4925-a990-271df3117d9c" />

확인하고 싶은 아이템의 더 보기 버튼을 클릭하고, View doumentation을 누르면 API 명세를 확인할 수 있다.



<img width="1264" alt="image" src="https://github.com/user-attachments/assets/e9427970-eb82-432e-a2a6-199c10c19bfc" />

Document 드롭다운에 환경을 선택하면, 자동으로 변수 값으로 할당된다. 이를 막고 싶으면 `No environment`를 선택하면 된다.



<img width="1264" alt="image" src="https://github.com/user-attachments/assets/e9b53783-e92a-4078-9e8d-0a16d304db36" />

아니면 변수 이름에 `{{ }}`을 추가하면 환경을 지정해도 변수 이름으로 표시된다.



> https://pingu514.tistory.com/50



![comment](https://user-images.githubusercontent.com/5029719/89810124-78d18200-db34-11ea-904e-f0413c08e6e3.gif)

JSON Body에 어떻게 설명을 넣을 수 있을까? 위처럼 값을 드래그하고, `Comment` 버튼을 누르면 된다.

- API Documentation에는 표시되지 않는다.
- 추후 `form-data` 같은 기능을 만든다고 했으니 기다려봐야 될 듯.



> https://github.com/postmanlabs/postman-app-support/issues/5914#issuecomment-671477662





---



먼저, 이전에 지정한 명세를 기반으로 예외 처리 구조를 변경해 보자.

- [x] `FailException`에 `field` 값을 선택적으로 지정하도록 변경한다.
- [x] 명확히 예외를 구분하기 위해 식별 코드도 반환한다.
- [x] 인증, 인가, 권한 예외 또한 `ErrorException`에서 `FailException`으로 변경한다.





---



### 람다 함수 

자바에서는 강략한 함수형 프로그래밍을 지원하기 위해, "함수형 인터페이스"를 지원한다.

- 함수형 인터페이스는 동적 파라미터(Dynamic Parameter)를 구현하기 위한 그릇이다.
  - 동작 파라미터란, 아직 어떻게 실행할지 결정하지 않은 코드 블록을 의미한다.
  - 함수와 결정적으로 다른 점은, 동적 파라미터는 일급 객체로써 람다 함수의 파라미터로 전달될 수 있다.



자바에서 제공하는 함수형 인터페이스는 크게 3가지로 나뉜다.

- **Predicate**: 참, 거짓을 반환하는 함수형 인터페이스이다.
  - 크게 배열의 요소를 필터링하는 용도로 사용된다.
- **Consumer**: 데이터를 받아 특정 비즈니스 로직을 수행하는 함수형 인터페이스이다.
  - Consumer의 반환 값은 일반적으로 `void`이다.
  - 변경이 잦은 비즈니스 로직을 추상화하는데 널리 쓰인다.
- **Function:** 함수와 가장 비슷한 인터페이스로, 제네릭 `T` 타입을 받아  `R` 타입으로 반환한다.
  - Consumer와 비슷하지만, 데이터 변환 등 반환값이 필요할 때 사용한다.



> https://lordofkangs.tistory.com/289
> https://velog.io/@mindfulness_22/%EB%8F%99%EC%A0%81-%ED%8C%8C%EB%9D%BC%EB%AF%B8%ED%84%B0%ED%99%94%EB%8A%94-%EB%AC%B4%EC%97%87%EC%9D%B8%EA%B0%80



### 여러 객체를 조회하는 법?

```http
POST /api/v2/travels/{travel_id}/plans/{plan_id}/comments
```

댓글을 추가할 때, 위와 같이 `Travel`, `TravelPlan`의 식별자를 둘 다 받는다. 

- 비즈니스 로직에 두 엔티티가 모두 필요하므로 불러와야 한다.

- 두 엔티티의 연관 관계가 유효해야 한다.

  - `TravelPlan`과 연결되지 않는 `Travel`의 식별자는 `Not Found` 예외를 반환해야 한다.

  

어떻게 관련된 두 엔티티를 조회할까? 



#### 두 엔티티를 모두 레파지토리에서 조회

```java
Travel travel = travelRepository.findById(travelId)
    .orElseThrow(() -> new EntityNotFoundFailException(Travel.class));

TravelPlan plan = travelPlanRepository.findById(planId)
    .orElseThrow(() -> new EntityNotFoundFailException(TravelPlan.class));

if (!travel.equals(plan.getTravel())) {
    throw new IllegalArgumentException("Plan does not belong to the specified Travel");
}
```

- 애플리케이션 코드가 너무 방대해지고, 추가 쿼리가 발생한다.



#### 서비스에서 객체 그래프로 탐색

```java
TravelPlan plan = travelPlanRepository.findById(planId)
    .orElseThrow(() -> new EntityNotFoundException(TravelPlan.class));

Travel travel = plan.getTravel();

if (travel.id().equals(travelId)) {
  throw new EntityNotFoundFailException(TravelPlan.class));
}
```

- 두 엔티티의 연관 관계를 통해 자연스럽게 접근하므로, 다른 방법보다 **객체 지향적**(OOP)이다.
- `Travel` 엔티티를 지연 로딩으로 가져오므로, **추가 쿼리가 발생**한다.



```java
public interface TravelPlanRepository extends JpaRepository<TravelPlan, Long> {

    @Query("SELECT p FROM TravelPlan p " +
            "JOIN FETCH p.travel t " +
            "WHERE t.id = :travelId AND p.id = :planId")
    Optional<TravelPlan> findByIdAndTravelId(Long planId, Long travelId);

}
```

그러므로, 차라리 Fetch Join을 사용하는 쿼리를 작성하는 방법을 선택했다.

- 두 엔티티의 연관 관계가 잘못된 경우를 한번에 검사할 수 있다.
- Fetch Join으로 한번에 두 엔티티를 불러올 수 있다.