# Command API 명명

컨트롤러에 대해 다음 규칙으로 명명하기로 하였습니다.

<table border="10">
  <tr>
    <th></th>
    <th>
      <code>-Controller</code> 접미사
    </th>
    <th>
      <code>-Api</code> 접미사
    </th>
  </tr>
  <tr>
    <td colspan="3" />
  </tr>
  <tr>
    <th>설명</th>
    <td>
      <strong>페이지 요청</strong>을 받는 컨트롤러에 대한 명명 규칙
    </td>
    <td>
      <strong>API 요청</strong>을 받는 컨트롤러에 대한 명명 규칙
    </td>
  </tr>
  <tr>
    <th>예시</th>
    <td>
      BoardController
    </td>
    <td>
      BoardCommandApi
    </td>
  </tr>
</table>

_프론트엔드 프로젝트가 구분되어 관리되기 때문에 페이지 요청은 이번 프로젝트 예시에 포함되지 않습니다._

# Command API: Create

- 정상 응답 상태 코드: 
- 예외 응답: `GlobalExceptionHandler`에서 처리합니다. (TODO: 이곳에 링크를 추가)

```java
@PostMapping
@ResponseStatus(HttpStatus.CREATED) // 201 CREATED
public BoardCreateResponse create(
        @RequestBody @Valid BoardCreateRequest dto
) {
    /* skipped */
}
```

# Command API: Update & Delete

## Update 요청 및 응답

- 권장 HTTP Method: **PUT** (대부분의 수정을 **PUT**으로 하고, 간혹 특수한 일부 필드를 지정할 때 **PATCH** 사용)
- 정상 응답
  - 반환 데이터가 있을 때: **200 OK**
  - 반환 데이터가 없을 때: **204 NO_CONTENT** (void)
- 예외 응답: `GlobalExceptionHandler`에서 처리합니다. (TODO: 이곳에 링크를 추가)

> 유효성 애노테이션의 정상적인 동작을 위해 컨트롤러에 `@Validated` 애노테이션이 필요합니다.

```java
// simplified example

@PutMapping("{id}")
public BoardUpdateResponse update(
        @PathVariable("id")
        /* 필요하다면 유효성 애노테이션 추가 (나중을 위해 권장하지 않습니다.) */
        String id,

        @RequestBody
        @Valid
        BoardUpdateRequest dto
) {
    /* skipped */
}
```

## Delete 요청 및 응답

- HTTP Method: **DELETE** (\* 소프트딜리트더라도 사용자는 **DELETE** 메서드로 요청합니다. 소프트/하드 딜리트를 사용자가 아니라 서버가 선택합니다.)
- 정상 응답
  - 반환 데이터가 있을 때: **200 OK**
  - 반환 데이터가 없을 때: **204 NO_CONTENT** (void)
- 예외 응답: `GlobalExceptionHandler`에서 처리합니다. (TODO: 이곳에 링크를 추가)

```java
// simplified example

@DeleteMapping("{id}")
@ResponseStatus(HttpStatus.NO_CONTENT)
public void delete(
        @PathVariable("id")
        Long id
) {
    /* skipped */
}
```