---
title: "Azure Functions Java 8·11·17 지원 종료: 2027년 9월 1일까지 Java 21로 올린다"
description: "Azure Functions가 Java 8, 11, 17 지원을 2027년 9월 1일에 끝낸다. 종료 뒤에도 앱은 돌지만 보안 업데이트가 끊긴다. 지금 남는 선택지, 버전을 바꾸는 위치, 재시작 영향을 Azure 업데이트와 Learn 문서 기준으로 정리했다."
date: 2026-11-30T09:40:00
update: 2026-11-30T09:40:00
tags:
  - Azure
  - Java
---

11월 25일 Azure 업데이트에 Azure Functions의 Java 8, 11, 17 지원 종료 공지가 올라왔다. 날짜는 **2027년 9월 1일**이다. 공지 문구대로라면 그날 이후에도 앱은 계속 돈다. 다만 보안 업데이트가 더 이상 나오지 않고 고객 지원도 받을 수 없다. Learn의 Java 개발자 가이드를 보니 Functions 4.x에서 지원되는 Java는 8, 11, 17, 21 네 개다. 셋이 빠지면 남는 건 21 하나다. Java 17을 "아직 한참 남은 LTS"로 생각하고 있었다면 일정이 생각보다 빠르다.

> Java 8, 11, 17로 돌아가는 Functions 앱은 무엇을 언제까지 바꿔야 하고, 그 사이에 무엇을 조심해야 할까?

> 이 글은 Azure 업데이트 공지(RSS 본문), Learn의 Azure Functions Java 개발자 가이드, 언어 런타임 지원 정책, 언어 버전 업데이트 문서를 읽고 정리했다.

## 1. 지금 지원 범위

Java 개발자 가이드의 지원 버전 표다.

| Functions 버전 | Windows               | Linux                 |
| -------------- | --------------------- | --------------------- |
| 4.x            | `21`, `17`, `11`, `8` | `21`, `17`, `11`, `8` |
| 3.x            | `11`, `8`             | `11`, `8`             |
| 2.x            | `8`                   | 해당 없음             |

같은 문서에 따르면 Java 8은 Adoptium 빌드, 11, 17, 21은 Microsoft OpenJDK 빌드가 제공된다. 읽은 문서 어디에도 Java 25 지원 이야기는 없었다. 지금 시점에서 옮겨 갈 곳은 21이다.

Linux Elastic Premium이나 Dedicated 플랜에서 Debian Bullseye 관리형 이미지로 Java 8, 11, 17을 돌리는 앱이라면 Ubuntu Noble 이미지로 옮기라는 경고도 같은 페이지에 따로 붙어 있다. 버전을 올릴 때 이미지도 같이 확인하면 한 번에 끝난다.

## 2. 종료 뒤에 실제로 일어나는 일

언어 지원 정책 문서는 지원 종료 시점을 커뮤니티 지원 종료일과 기반 OS 지원 종료일 중 이른 쪽으로 잡는다. 종료 뒤의 동작은 이렇게 적혀 있다.

- 앱은 계속 만들고 배포할 수 있고, 플랫폼에서 계속 돈다.
- 새 기능, 보안 패치, 성능 개선 대상에서 빠진다.
- 경우에 따라 인스턴스가 제한될 수 있고, 스케일 아웃이 1개로 묶일 수도 있다.

마지막 줄은 개인적으로 가장 걸렸다. 평소엔 문제가 없다가 트래픽이 튀는 날 스케일이 안 되는 식으로 드러날 수 있다. 종료 전에는 Functions 팀이 영향을 받는 앱에 알림 메일을 보낸다고 하니, 구독 담당자 메일함이 실제로 읽히는지도 봐 둘 만하다.

## 3. 버전을 바꾸는 곳

### 코드 쪽: pom.xml

Maven 플러그인의 `runtime` 설정에서 `javaVersion`을 바꾸고, 컴파일러 대상 버전도 같이 올린다.

```xml
<!-- azure-functions-maven-plugin 설정 안 -->
<runtime>
  <os>linux</os>
  <javaVersion>21</javaVersion>
</runtime>
```

문서는 Java 21일 때 `JavaVersion` 값으로 `21`을 쓰라고 한다. 아키타입으로 새 프로젝트를 만들면 버전을 따로 주지 않는 한 Java 17용 `pom.xml`이 나온다는 점도 문서에 있다. 새로 만드는 프로젝트라면 처음부터 `-DjavaVersion=21`을 주는 편이 낫다.

### 앱 설정 쪽: 포털

언어 버전 업데이트 문서는 포털 경로를 안내한다.

1. 함수 앱에서 **Settings > Configuration**으로 간다. 스테이징 슬롯이 있으면 슬롯을 먼저 고른다.
2. **General settings** 탭에서 **Java Version**을 바꾼다.
3. 저장하고, 재시작 안내가 나오면 계속한다.

재시작하는 동안 앱은 보통 30~60초 정도 응답하지 않는다. 슬롯이 있으면 슬롯에서 먼저 바꾸고 스왑하는 게 순서다. 문제가 생기면 다시 스왑하거나 이전 버전으로 재배포하면 된다. Flex Consumption 플랜은 아직 슬롯을 지원하지 않아서 이 방법을 쓸 수 없다. 짧은 중단을 감수할 시간대를 따로 잡아야 한다.

업데이트 전에 `host.json`의 확장 번들 버전 범위도 같이 확인하라고 문서에 적혀 있다.

## 4. 코드에서 볼 것

플랫폼 설정만 바꾼다고 끝나지는 않는다. 8이나 11에서 21로 한 번에 넘어가면 그 사이 JDK에서 제거되거나 막힌 API를 쓰는 의존성이 걸릴 수 있다. 17에서 21은 상대적으로 가볍지만, 리플렉션을 많이 쓰는 오래된 라이브러리는 여전히 확인 대상이다. 로컬에서 Java 21로 빌드하고 Core Tools로 함수를 띄워 보는 것부터 시작하면 된다.

JVM 옵션을 넘기고 있다면 위치도 확인한다. 문서 기준으로 Consumption 플랜은 `languageWorkers__java__arguments`, Premium과 Dedicated는 `JAVA_OPTS`다. 버전을 올리면서 더 이상 의미 없는 플래그가 남아 있지 않은지 같이 정리해 둔다.

### 점검 목록

- [ ] 구독 안의 Java 8, 11, 17 함수 앱 목록을 뽑았는가
- [ ] `pom.xml`의 `javaVersion`과 컴파일러 대상 버전을 21로 올렸는가
- [ ] Linux 플랜이라면 Ubuntu Noble 이미지인지 확인했는가
- [ ] 슬롯이 없는 앱은 30~60초 재시작 시간을 감안했는가
- [ ] 2027년 9월 1일 전에 마칠 일정을 잡았는가

## 참고 자료

- [Azure 업데이트: Support for Java 8, 11 and 17 in Azure Functions ends on September 1, 2027](https://azure.microsoft.com/updates?id=568586)
- [Azure Functions Java developer guide](https://learn.microsoft.com/azure/azure-functions/functions-reference-java)
- [Azure Functions language runtime support policy](https://learn.microsoft.com/azure/azure-functions/language-support-policy)
- [Update language stack versions in Azure Functions](https://learn.microsoft.com/azure/azure-functions/update-language-versions)
