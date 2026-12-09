---
title: "spring-compose-html: 템플릿 엔진 대신 Kotlin 함수로 Spring 페이지를 렌더링한다"
description: "Spring 팀이 Compose HTML을 Spring MVC와 WebFlux에 붙인 실험 프로젝트 spring-compose-html을 공개했다. 서버 렌더링 방식, Java 프로젝트에서 쓰는 법, 아일랜드 하이드레이션, 아직 실험 단계라서 생기는 제약을 Spring 공식 블로그 기준으로 정리했다."
date: 2026-12-09T09:40:00
update: 2026-12-09T09:40:00
tags:
  - Spring
  - Kotlin
---

12월 8일 Spring 블로그에 Sébastien Deleuze가 **spring-compose-html**을 소개했다. Compose HTML(JetBrains의 Early Access Preview)로 `@Composable` 함수를 Spring MVC나 WebFlux에서 HTML 페이지로 렌더링하는 실험적 통합이다. Thymeleaf 같은 템플릿 파일도, 뷰 이름도, `Map` 모델도 없다. 페이지가 빌드 시점에 컴파일되는 Kotlin 함수라서 오타 난 속성은 컴파일 에러로 잡히고, 런타임에 해석하는 표현식이 없으니 서버 측 템플릿 인젝션도 구조적으로 막힌다. 다만 라이브러리가 아직 Maven에 배포되지 않은 **실험 단계**라 당장 운영에 넣을 물건은 아니다.

> 템플릿 엔진으로 서버 렌더링을 하던 Spring 애플리케이션에 Compose HTML은 무엇을 바꾸고, 지금 어디까지 써 볼 수 있을까?

> 이 글은 Spring 블로그의 "Fullstack rendering with Spring and Compose HTML"(2026년 12월 8일) 글을 읽고 정리했다. 실험 프로젝트와 EAP 기반이라 API와 수치는 바뀔 수 있다.

## 1. 컨트롤러가 뷰 이름 대신 문서를 반환한다

가장 단순한 쓰임은 컨트롤러가 페이지를 직접 그리는 것이다. `composeDocument`가 `ComposeHtmlView`를 반환하고, doctype까지 포함한 완전한 HTML 문서를 만든다. 스타일도 `StyleSheet`로 타입이 붙는다.

```kotlin
@Controller
class TodoController(private val repository: TodoRepository) {

    @GetMapping("/")
    fun page(): ComposeHtmlView {
        val todos = repository.findAll()
        return composeDocument {
            Html(attrs = { lang("en") }) {
                Head {
                    Title { Text("Todos") }
                    Style(TodoStyles)
                }
                Body {
                    H1 { Text("Todos (${todos.size})") }
                    Ul(attrs = { classes(TodoStyles.list) }) {
                        todos.forEach { todo -> Li { Text(todo.title) } }
                    }
                }
            }
        }
    }
}
```

`Div`, `Button`, `Form` 같은 컴포넌트가 HTML 요소에 그대로 대응한다. Jetpack Compose와 같은 컴파일러 플러그인과 런타임을 쓰되, 모바일용 컴포넌트 대신 HTML과 CSS를 쓰는 구조다. 텍스트와 속성 값은 기본으로 HTML 이스케이프된다. 사용자 입력은 평범한 HTML 폼을 컨트롤러로 POST해서 처리하면 되고, 이 경우 브라우저로 가는 JavaScript나 Wasm은 하나도 없다.

## 2. Java 프로젝트에서도 뷰 계층만 바꿀 수 있다

개인적으로 가장 실무적이라고 느낀 부분이다. Composable 함수는 Kotlin으로만 쓸 수 있지만, 컨트롤러와 서비스, 저장소, 테스트는 Java로 둘 수 있다. 같은 Gradle 모듈에 Java는 `src/main/java`, Kotlin은 `src/main/kotlin`에 두고 Kotlin JVM 플러그인과 Compose 컴파일러 플러그인을 적용한다.

Kotlin 쪽은 `@file:JvmName`으로 Java에서 부르기 좋은 이름을 붙여 Spring MVC `View`를 반환한다.

```kotlin
@file:JvmName("TodoPage")

fun todoView(todos: List<Todo>): View = composeDocument {
    // 위와 같은 페이지 구성
}
```

```java
@GetMapping("/")
public View page() {
    return TodoPage.todoView(this.repository.findAll());
}
```

Thymeleaf를 쓰던 자리에 뷰 기술만 바꿔 끼우는 그림이다. 모델 키 문자열을 맞추던 일이 메서드 파라미터로 바뀐다.

## 3. 필요한 곳만 브라우저에서 살린다

상호작용이 필요한 부분만 브라우저에서 하이드레이션하는 방식도 지원한다. 서버가 페이지 전체를 그리고, 브라우저가 바로 보여 준 다음, 인터랙티브한 "아일랜드"만 Kotlin/Wasm(또는 Kotlin/JS)으로 살린다. 원글은 Astro Islands나 Next.js의 서버 렌더링과 원리가 닮았다고 설명한다.

| 모듈       | 역할                                   | 주요 의존성                                  |
| ---------- | -------------------------------------- | -------------------------------------------- |
| `shared`   | 서버와 브라우저가 같이 쓰는 컴포넌트   | Kotlin Multiplatform (jvm, wasmJs)           |
| `server`   | Spring Boot 애플리케이션               | `spring-compose-html-webmvc` 또는 `-webflux` |
| `frontend` | `hydrateRoot`를 부르는 브라우저 진입점 | `wasmJsBrowserDistribution`으로 번들         |

서버에서는 컴포넌트를 `HydrationRoot`로 감싸 HTML과 초기 상태를 같이 내보내고, 브라우저는 `hydrateRoot`로 같은 컴포넌트를 붙여 이벤트 핸들러만 연결한다. 원글의 `sse-events` 예제는 Spring MVC `SseEmitter`로 보낸 서버 이벤트를 아일랜드가 받아 피드를 갱신하는 구성까지 보여 준다.

## 4. 숫자와 지금의 제약

원글이 Compose HTML `0.0.2+dev8` 기준으로 잰 값이다.

- 성능: JMH로 할 일 10개짜리 페이지 렌더링 처리량을 쟀을 때, Thymeleaf 3.1.5와 JMustache 1.16보다 초당 페이지 수가 대략 5~10배 많았다. 차이는 lowering 플러그인 적용 여부에 따라 갈린다.
- 정적 자원: 하이드레이션 예제에서 첫 페이지에 내려가는 JS/Wasm은 gzip 기준 약 176KB이고, 이 중 약 86%가 Compose와 Kotlin 표준 라이브러리 같은 기반 코드다. 아일랜드가 없는 페이지는 JS나 Wasm을 전혀 보내지 않는다.

제약도 분명하다. 라이브러리가 아직 배포되지 않아 저장소를 클론해 로컬 Maven에 설치해야 한다.

```bash
./gradlew publishToMavenLocal
```

그 뒤 `org.springframework.experimental:spring-compose-html-webmvc:0.1.0-SNAPSHOT`을 의존성에 넣고, Google Maven 저장소와 JetBrains 개발 저장소(`https://packages.jetbrains.team/maven/p/cmp/dev`)를 추가해야 한다. Compose 컴파일러 플러그인은 `2.4.21`, 선택 사항인 lowering 플러그인은 `0.0.2+dev8`이다. 좌표에 `experimental`, 버전에 `SNAPSHOT`이 붙어 있다는 것 자체가 현재 위치를 말해 준다. 사이드 프로젝트나 사내 도구에서 템플릿 엔진 대안으로 감을 잡아 보는 정도가 맞는 거리다.

### 점검 목록

- [ ] 지금 쓰는 템플릿 엔진에서 표현식 인젝션 이슈를 겪은 적이 있는가
- [ ] 뷰만 Kotlin으로 두는 Java·Kotlin 혼합 모듈을 팀이 받아들일 수 있는가
- [ ] 인터랙션이 필요한 화면이 일부 아일랜드로 나뉘는 구조인가
- [ ] 실험 단계 의존성을 운영 빌드에서 분리해 두었는가

## 참고 자료

- [Fullstack rendering with Spring and Compose HTML](https://spring.io/blog/2026/12/08/fullstack-rendering-with-spring-and-compose-html)
