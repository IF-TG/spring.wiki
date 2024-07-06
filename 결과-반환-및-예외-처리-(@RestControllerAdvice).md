#### 결과 반환

```java

@Getter
@NoArgsConstructor(access = AccessLevel.PROTECTED)
public class Result<T> {
    T result;
    private String status;
    private String statusCode;
    private String message;

    public static <T> ResponseEntity<Result<T>> isSuccess(T value){
        return ResponseEntity
                .status(HttpStatus.OK)
                .body(Result.<T>builder()
                        .result(value)
                        .status(StatusCode.OK.getHttpStatus().name())
                        .statusCode(StatusCode.OK.getCode())
                        .message(StatusCode.OK.getMessage())
                        .build()
                );
    }
    public static ResponseEntity<Object> isError(StatusCode statusCode){
        return ResponseEntity
                .status(statusCode.getHttpStatus())
                .body(Result.builder()
                        .result(null)
                        .status(statusCode.getHttpStatus().name())
                        .statusCode(statusCode.getCode())
                        .message(statusCode.getMessage())
                        .build()
                );
    }
    @Builder
    private Result(T result, String status, String statusCode, String message) {
        this.result = result;
        this.status = status;
        this.statusCode = statusCode;
        this.message = message;
    }
}

```

기본적으로 모든 반환은 해당 Result를 통해 반환된다. 즉 제네릭 `result`에 결과를 담아 각각의 상태를 저장해 반환하여 오류 발생시 적절한 메시지와 사용자 지정 상태코드들을 반환한다. 이를 통해 일정한 반환형식과 예외처리가 가능하다.

#### 예외 처리

```java

@Getter
public class CustomErrorException extends RuntimeException{
    StatusCode statusCode;
    public CustomErrorException(StatusCode statusCode){
        this.statusCode =statusCode;
    }
}

```

먼저 RuntimeException을 상속받는 커스텀 예외처리를 생성하였다. 예외를 던지는 부분에서 enum타입의 `StatusCode`를 통해 적절한 에러를 선택하여 최종적으로 `Result.isError`를 통해 반환한다.

```java

@RestControllerAdvice
public class GlobalExceptionHandler {
    @ExceptionHandler(value= CustomErrorException.class)
    public ResponseEntity<Object> exceptionStatusCode(CustomErrorException e){
        return Result.isError(e.getStatusCode());
    }
}

```

`@RestControllerAdvice`로 전역의 예외에 대해서 처리한다. 상술한 CustomErrorException.class를 통해 StatusCode를 받고 이를 `Result.isError`에 담아 요청이 성공적으로(http상에서는 200) 서버에 도착했지만 해당 사항으로 인해 에러가 발생했음을 알린다.


```java

public class Check {
    public static void notNull(Object object, StatusCode statusCode){
        if (object==null){
            throw new CustomErrorException(statusCode);
        }
    }

    public static void is(boolean b, StatusCode statusCode){
        if (b){
            throw new CustomErrorException(statusCode);
        }
    }
}


```

이를 이용하면 손쉽게 validation이 가능하다. 