<br/>

UUID는 중복될 가능성이 극히 낮고 추측이 어렵다는 장점 때문에 널리 사용되고 있습니다. 하지만 문자열로 표현하면 최대 36자로 길어져, Sequential ID에 비해 효율성이 떨어지는 경우가 있습니다.

<br/>


예를 들어, 다음과 같은 REST API 엔드포인트를 생각해봅시다.

```http
GET /posts/9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d/members/c810b76c-34d3-4743-bd42-112efdf943ee/comments
```

- UUID가 포함된 엔드포인트는 클라이언트와 개발자가 식별하기 어렵습니다.
- REST 스타일로 계층적인 자원을 설계한 경우, UUID의 길이는 가독성을 저하시키는 주요 요인이 됩니다.

<br/>

이번 글에서는 UUID가 왜 이렇게 긴지, 이를 더 짧게 표현할 방법이 있는지 알아보겠습니다.

<br/>


### UUID는 왜 이렇게 긴 것일까?

UUID 자체의 데이터 크기는 `16Byte`로 그리 크지 않습니다. 오히려 시퀀셜 ID를 `BigInt(20)` 자료형으로 저장하는 것보다 효율적일 수 있습니다. 그러나 문자열로 표현할 때 문제가 발생합니다.

<br/>

![image](https://github.com/user-attachments/assets/f6367f3b-20c9-46b5-a71d-cfd47abfc1aa)

UUID는 기본적으로 **16진수 문자열로 변환된 바이너리 데이터**입니다. 바이너리 데이터는 사람이 읽을 수 없기 때문에, 각 바이트를 2자리의 16진수로 변환해 문자열로 나타낸 것 입니다.

<br/>

이 방식으로 `16Byte`를 표현하면 총 `32자`가 필요하고, 그룹 구분기호(`-`)가 4개 추가되어 총 `36자` 길이를 가지게 됩니다. 결국 **16진수 인코딩 방식** 때문에 UUID가 길어지게 된 것입니다.

<br/>

### Base64로 짧은 UUID를 만들어 보자

바이너리 데이터를 더 짧게 표현할 방법이 있을까요?

<br/>

**Base64**는 바이너리 데이터를 `3Byte` 당 4개의 문자로 표현하는 방식입니다. 즉, `16Byte`를 Base64로 인코딩하면 아래와 같이 계산할 수 있습니다.

- `16Byte = 16 × 8 bits = 128 bits`
- Base64는 6비트 단위로 인코딩하므로, `128 bits ÷ 6 = 21.33` 그룹이 필요합니다.
- 각 그룹은 1개의 문자로 표현되므로 최소 22글자가 필요합니다.
- 패딩 문자(`=`)를 제거하면 정확히 22글자로 표현됩니다.

<br/>

따라서 URL-safe Base64 인코딩을 활용하면 기존보다 짧은 22글자의 UUID를 생성할 수 있습니다.

<br/>

### Java로 URL-Safe UUID 생성하기

```java
/**
 * 22자 길이의 URL-Safe UUID를 생성한다.
 * @return 생성된 UUID 문자열
 */
public static String createShortUUID() {
    final UUID uuid = UUID.randomUUID();

    final ByteBuffer buffer = ByteBuffer.wrap(new byte[16]); // [1]

    buffer.putLong(uuid.getMostSignificantBits()); // [2]
    buffer.putLong(uuid.getLeastSignificantBits());

    final String encodedUUID = Base64 // [3]
            .getUrlEncoder()
            .encodeToString(buffer.array());

    return StringUtils.trimTrailingCharacter(encodedUUID, '='); // [4]
}
```

<br/>

위 코드는 Java로 Base64 URL-safe UUID를 생성하는 예제입니다.

1. 새로운 UUID와 이를 담을 `ByteBuffer`를 생성합니다.
2. UUID의 상위 64비트와 하위 64비트를 `ByteBuffer`에 할당합니다.
3. `Base64 URL-safe` 인코딩 방식을 사용해 문자열로 변환합니다.
4. 문자열 끝의 패딩 문자(`=`)를 제거합니다.


<br/>

<img width="891" alt="image" src="https://github.com/user-attachments/assets/a23e67da-fc68-4142-819c-8ecf66037b26" />

위 방식을 사용해 기존의 36자 UUID를 22글자로 간결하게 표현할 수 있습니다. 

<br/>