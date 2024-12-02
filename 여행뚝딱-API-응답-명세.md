# 여행뚝딱 API 응답 명세
**문서 버전:** 1.0.0  
- 1.0.0 (2024-12-02): 최초 작성

**최종 업데이트:** 2024-12-02

<br/>

## 1. 개요

본 문서는  [Jsend 규격](https://github.com/omniti-labs/jsend)을 기반으로, 여행뚝딱 프로젝트의 **API 응답 형식을 명확히 정의하기 위해** 작성되었습니다.

### 목적

여행뚝딱 API를 이용하는 클라이언트에게 아래 사항을 제공하고자 작성했습니다.

1. **응답을 명확히 정의하기 위해서**
   1. API의 성공 및 실패 여부를 명확히 구분합니다.
   2. 예외가 응용 계층 및 비지니스 로직 중 어디에서 발생했는지 구분합니다.
2. **예외의 책임을 분리하기 위해서**
   - `API` 에서 발생한 예외인 경우, 클라이언트 및 서버의 책임을 명확히 구분합니다.



<br/>



## 2. 응답 원칙

### HTTP 상태 코드

HTTP 상태 코드는 응용 계층의 상태만을 나타냅니다. 작업의 성공 여부는 응답 본문의 `status` 필드를 통해 표현합니다.

- 만약 요청이 **컨트롤러에 전달된 경우, 성공 여부와 관계없이 `200 OK`를 반환**합니다. 
  - 클라이언트는 이를 통해, `200 OK` 가 아닌 응답을 모두 프로토콜 계층의 예외임을 명확히 식별할 수 있습니다.
  - **예:** 클라이언트가 `404 Not Found` 응답을 받을 경우, 이는 **잘못된 엔드포인트 지정** 또는 **서버 장애**를 나타냅니다.


<br/>

### 응답 코드

[**Jsend 규격**](https://github.com/omniti-labs/jsend?tab=readme-ov-file)을 기반으로, API 응답을 아래 세 가지 유형으로 구분해 반환합니다.

- 클라이언트와 서버를 명확히 구분하기 위해, 작업 실패를 각각 `fail` 및 `error`로 세분화 하였습니다.

| Type        | Description                                                  | Required Keys   | Optional Keys |
| ----------- | ------------------------------------------------------------ | --------------- | ------------- |
| **success** | 작업이 성공적으로 완료되었고, 관련된 데이터를 반환합니다.    | status, data    |               |
| **fail**    | 제출한 데이터가 유효하지 않거나, 사전 조건(인증 등)을 만족하지 않아 실패했습니다. | status, data    |               |
| **error**   | **서버의 오류 때문에 작업이 실패**했습니다. (DB 및 외부 API 에러 등) | status, message | code, data    |


<br/>

### 국제화

서버는 클라이언트의 HTTP 콘텐츠 협상에 따라 **데이터(예, 예외 메세지)를 적절한 언어로 응답**합니다.

- 기본적으로 `Accept-Language` 헤더를 기반으로 요청 언어를 분석하며, 응답 데이터의 언어는 `Content-Language` 헤더에 명시됩니다.
- 현재 지원하는 언어는 한국어(`ko`)와 영어(`en`)입니다.



<br/>


## 3. 응답 형식

### 성공 (Success)

#### 1. 데이터 조회

##### GET /posts

```json
{
    "status" : "success",
    "data" : {
        "posts" : [
            { "id" : 1, "title" : "A blog post", "body" : "Some useful content" },
            { "id" : 2, "title" : "Another blog post", "body" : "More content" },
        ]
     }
}
```

- 클라이언트가 데이터를 성공적으로 요청하면, 관련 데이터를 `data` 필드에 담아 반환합니다.
- **역직렬화 오류 방지 및 일관성 유지**를 위해, 아래와 같이  `data` 필드를 정의합니다.
  - `data` 필드의 **Key**는 엔티티 이름, **Value**는 해당 데이터 값을 나타냅니다.
  - 엔티티 이름이 **복수형이면 배열**, **단수형이면 JSON 객체**를 사용합니다.


<br/>

#### 2. 데이터 상태 변경

##### POST /posts

```json
{
    "status" : "success",
    "data" : {
        "post" : { "id" : 3, "title" : "The new post", "body" : "More content" }
     }
}
```

##### DELETE /posts/3

```json
{
    "status" : "success",
    "data" : {
        "post" : { "id" : 3, "title" : "The new post", "body" : "More content" }
     }
}
```

- 서버는 아래 사항을 만족하기 위해, 필수로 최신 상태의 `Entity` 정보를 반환해야 합니다.
  - 분산 환경(예, Read-Replica)에서도 데이터 일관성을 유지하기 위해서
  - 작업 완료 후 추가 동작(예, 데이터 삭제 취소)을 수행하기 위해서



<br/>



### 실패 (Fail)

##### GET /posts/4

```json
{
    "status": "fail",
    "data": {
        "errors": [
            { "message": "Could not found post." }
        ]
    }
}
```

##### POST /posts

```json
{
    "status": "fail",
    "data": {
        "errors": [
            { "target": "title", "message": "A title is required" },
            { "target": "content", "message": "A content must not be empty." }
        ]
    }
}
```

- **사용자의 책임에 의해 작업이 실패**한 경우, 그 원인을 `errors` 배열에 담아 반환합니다.
- 요청 내용에 정확히 1:1 로 대응되는 에러(예, 유효성 검증 실패)일 경우, 그 대상의 이름을  `target` 필드에 반환합니다.




<br/>



### 에러 (Error)

##### GET /posts

```json
{
    "status" : "error",
  	"code": "DATABASE_ERROR",
    "message" : "Unable to communicate with database"
}
```

- 사용자의 책임과 관계없이 **서버 내부에 에러가 발생한 경우**, 식별자(`code`) 및 상세 메세지(`message`)를 반환합니다.
- 클라이언트가 명세 없이 상황을 식별할 수 있도록, `code` 필드는 자연어(영문자)로 표현합니다.




<br/>



### References

- [jsend: Github](https://github.com/omniti-labs/jsend?tab=readme-ov-file)
- [[N/W] OSI 7계층이란? - OSI 계층별 특징, TCP/IP 4계층 ](https://lxxyeon.tistory.com/155)
- [Using message with "fail" #9](https://github.com/omniti-labs/jsend/issues/9)
- [POST 요청의 응답에 변경된 데이터를 포함하시나요?](https://careerly.co.kr/qnas/5548)
- [Accept-Language - HTTP | MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Accept-Language)
- [HTTP 헤더 (개요, 표현, 콘텐츠협상, 전송방식)](https://velog.io/@leemember/HTTP-%ED%97%A4%EB%8D%94)

