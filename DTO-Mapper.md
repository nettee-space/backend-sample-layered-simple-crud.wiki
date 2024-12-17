# 라이브러리 추가

`build.gradle.kts` 파일에 다음을 추가합니다. (버전은 예시)

```kotlin
dependencies {
    // mapstruct
    implementation("org.mapstruct:mapstruct:1.6.3")
    annotationProcessor("org.mapstruct:mapstruct-processor:1.6.3")
    annotationProcessor("org.projectlombok:lombok-mapstruct-binding:0.2.0")
}
```

> **선택 사항**
> 
> 맵 스트럭트 사용 시 component model을 "spring"으로 명시하는 작업을 생략하기 위해, 컴파일 명령에 다음 옵션을 추가할 수 있습니다.
> 
> `-Amapstruct.defaultComponentModel=spring`
> 
> 예시(build.gradle.kts):
> 
> ```kotlin
> tasks.withType<JavaCompile> {
>     options.compilerArgs.addAll(listOf(
>             "--enable-preview",
>             "-Amapstruct.defaultComponentModel=spring", // << added
>     ))
> }
> ```
