# 스프링에서 의도된 동작 실패를 에러로 던지는 방법

## 해결 방법
- BusinessException 을 별도의 빈으로 하나 만듦. 즉 RuntimeException 이랑 다른 exception을 만드는 꼴
- GlobalExceptionHandler 에서 BusinessException 으로 에러 던지는 메서드를 하나 만듦 -> 그 외 에러 던져지는 것은 예상치 못 한 에러

## 에러 던져지는 과정

1. 서비스는 ErrorCode만 고르고 던짐

```java
if (userRepository.existsByEmail(email)) {
    throw new BusinessException(ErrorCode.DUPLICATE_EMAIL);
}
```

2. 전역 핸들러가 BusinessException 호출해줌.

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    // 의도된 거절: ErrorCode가 정한 상태 코드로 응답
    @ExceptionHandler(BusinessException.class)
    public ResponseEntity<ApiResponse<Void>> handleBusiness(BusinessException e) {
        ErrorCode ec = e.getErrorCode();
        return ResponseEntity.status(ec.getStatus())
                .body(ApiResponse.fail(ec.getCode(), ec.getMessage()));
    }

    // 예상 못 한 버그: 항상 500 + 일반 메시지, 상세는 서버 로그로만
    @ExceptionHandler(Exception.class)
    public ResponseEntity<ApiResponse<Void>> handleUnknown(Exception e) {
        ErrorCode ec = ErrorCode.INTERNAL_ERROR;
        return ResponseEntity.status(ec.getStatus())
                .body(ApiResponse.fail(ec.getCode(), ec.getMessage()));
    }
}
```

## 사용 이점

- **실패의 분류가 타입으로 표현된다.** `@ExceptionHandler`는 예외 타입으로 분기하므로, "의도된 거절"을 별도 타입으로 만들어야 핸들러 그물을 두 칸(4xx vs 500)으로 나눌 수 있다.
- **예외가 메시지 문자열이 아니라 구조화된 정보(HTTP 상태 + 에러 코드 + 메시지)를 운반한다.** 문자열 파싱 없이 ErrorCode enum 하나로 응답이 결정된다.
- **관심사 분리.** 던지는 쪽(Service)은 어떤 규칙을 위반했는지만 알고, 응답 모양(JSON 포맷, 상태 코드)은 핸들러 한 곳에서만 만든다. 에러 응답 포맷을 바꿀 일이 생겨도 수정 지점이 한 곳이다.
- **보안.** 알 수 없는 예외는 내부 정보를 감춘 일반 메시지로만 나가고, 상세 원인은 서버 로그에만 남긴다.
- RuntimeException(unchecked)을 상속하는 이유: checked exception이면 호출 스택의 모든 메서드가 throws를 선언해야 해서 서비스 코드가 오염된다. unchecked로 두면 어디서든 던지고 핸들러까지 자연히 전파된다.

## @RestControllerAdvice와 @ExceptionHandler 동작
- `@ControllerAdvice` 가 있다면 @ExceptionHandler 와 함께 어떻게 동작되는지
- `@ExceptionHandler`를 컨트롤러 안에 두면 그 컨트롤러에서 발생한 예외만 처리한다. `@ControllerAdvice`(또는 응답을 JSON으로 주는 `@RestControllerAdvice`)에 두면 **모든 컨트롤러에 공통 적용**된다.
- 핸들러 선택은 발생한 예외 타입과 **가장 구체적으로 일치하는** 메서드가 우선이다. 그래서 `BusinessException` 핸들러와 `Exception` 핸들러가 공존해도 BusinessException은 항상 전용 핸들러로 간다.
- Bean Validation 실패(`@Valid`)는 스프링이 `MethodArgumentNotValidException`을 던지므로, 이것도 같은 advice에서 받아 400 + 필드별 메시지로 변환하면 응답 포맷이 하나로 통일된다.

## References

- [Spring Framework Reference — Controller Advice](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-advice.html)
- [Spring Framework Reference — @ExceptionHandler](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-exceptionhandler.html)
