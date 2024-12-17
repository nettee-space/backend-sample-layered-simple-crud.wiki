# Name Rest Controller with the Suffix "-Api"

- 페이지 요청을 받는 컨트롤러는 '-Controller'로 명명
- API 요청만 받는 컨트롤러는 '-Api'로 명명 (RestController 사용)

# DTO

## DTO를 모아 두는 클래스

```java
// `final` 클래스로 선언합니다.
public final class BoardCommandDto {
    // private 생성자만 선언합니다.
    private BoardCommandDto() {}

    // 이곳에 내부 클래스로 각 요청/응답에 대한 DTO를 선언합니다.
}
```

유틸리티 클래스처럼 다음 선언 방식을 채택합니다.

- `final` 클래스로 선언합니다
- `private` 생성자만 선언합니다.

이 두 조치로 이 클래스는 용도 외 사용을 설계상 막아 둘 수 있습니다.  
이 두 조치를 빠뜨려도 큰 실수를 유발하지 않습니다. 발견한 사람이 추후 추가합니다.

## 여러 Request/Response DTO의 배치

```java
public final class BoardCommandDto {
    private BoardCommandDto() {}

    // All request DTOs listed below
    //  (here)

    // All response DTOs listed below
    //  (here)
}
```

- 여러 기능의 Request와 Response가 번갈아 나오면 원하는 DTO를 눈으로 탐색하는 과정이 느려집니다.
- IDE가 탐색을 보조하지만, 육안으로 탐색하기 편한 배치는 높은 집중 요구로 인한 심적 피로도를 덜어 줍니다.

## Record를 사용한 DTO

```java
// ⚠️ Uncompleted example
public record BoardCreateRequest(String title, String content) {}
```

Record는 생성자와 클래스를 동시에 선언하며, 생성자 파라미터에 담은 것들이 동시에 필드입니다.  
모든 필드는 불변(immutable)입니다.

- DTO는 전달 과정에서 의미와 내용이 변질되지 않는 것을 지향하기로 합니다.  
  즉, DTO는 불변 객체를 베스트 프랙티스의 요건 중 하나로 봅니다.
- DTO 접미사는 Request 또는 Response로 합니다. (suffix는 논의 중이므로 채택이 바뀔 수 있습니다.)
- DTO는 접미사로 DTO를 붙이지 않습니다. 대신 다른 단어가 이 의미를 대신 전달합니다.

### Request DTO와 Validation

```java
@Builder
public record BoardCreateRequest(
        @NotNull(message = "제목을 입력하십시오.")
        @Size(min = 3, message = "제목은 세 글자 이상 입력하십시오.")
        @Size(max = 50, message = "제목은 최대 50글자입니다.")
        String title,
        
        @NotNull(message = "본문을 입력하십시오.")
        @Size(min = 3, message = "본문을 세 글자 이상 입력하십시오.")
        String content
) {}
```

- 파라미터에 많은 애노테이션이 있으므로, 섹션 구분을 위해 파라미터 사이에 single blank line을 둡니다.