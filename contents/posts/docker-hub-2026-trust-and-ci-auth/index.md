---
title: "Docker Hub 2026 결산에서 백엔드 팀이 챙길 것, 이미지 신뢰 정보와 CI 인증"
description: "Docker가 올해 Docker Hub에 넣은 기능을 정리했다. 이 가운데 백엔드 팀 운영에 바로 닿는 보안 메타데이터 표시, GitHub Actions OIDC 연결, 조직 단위 저장소 통제를 골라 정리했다."
date: 2026-12-20T09:40:00
update: 2026-12-20T09:40:00
tags:
  - DevOps
  - GitHub
---

12월 18일 Docker가 올해 Docker Hub에 넣은 기능을 한 글로 묶어 공개했다. 절반은 코딩 에이전트와 sandbox kit 이야기라 백엔드 팀이 당장 손댈 부분은 아니다. 그런데 나머지 절반에는 이미지 공급망과 CI 자격 증명에 바로 닿는 변경이 모여 있다. 베이스 이미지에 서명, SBOM, 빌드 출처(provenance)가 붙어 있는지를 Hub 화면에서 바로 확인할 수 있게 됐고, GitHub Actions에서 저장된 토큰 없이 Docker Hub에 로그인하는 OIDC 연결이 나왔다.

> Docker Hub 쪽 변경 중 백엔드 팀이 설정을 바꿔야 할 것은 무엇이고, 어디까지가 Hub가 보장해 주는 범위인가?

> 출처: Docker 블로그 "What we shipped on Docker Hub in 2026"(2026-12-18)과 GitHub Actions용 Docker OIDC 연결 발표 글

## 1. 올해 바뀐 것 한눈에

| 영역        | 변경                                               | 대상                         |
| ----------- | -------------------------------------------------- | ---------------------------- |
| 이미지 신뢰 | 서명, SBOM, provenance 표시                        | 이미지를 고르는 개발자       |
| CI 인증     | GitHub Actions OIDC 연결                           | 이미지를 푸시하는 파이프라인 |
| 조직 통제   | 공개 저장소 생성 금지, 개인 네임스페이스 푸시 제한 | 조직 관리자                  |
| 그 외       | 조직 액세스 토큰 권한 확대, 검증 게시자 셀프 신청  | CI, 소프트웨어 공급사        |

Hub는 월 200억 회 넘는 pull을 처리하는 기본 업스트림이다. 그래서 Hub에서 무엇을 보여주고 무엇을 보장하지 않는지 구분해 두는 편이 좋다.

## 2. 보안 메타데이터 표시와 그 한계

이제 이미지에 서명, SBOM, 빌드 provenance가 붙어 있는지를 검색 결과, 저장소 목록, 태그 목록에서 표시로 볼 수 있다. 예전에는 대부분 저장소에서 CLI로만 확인했다. 저장소 페이지는 게시자가 무엇을 제공하는지 요약하고, 특정 태그를 열어 Security metadata 탭으로 들어가면 그 버전에 붙은 서명, SBOM, provenance attestation을 하나씩 볼 수 있다.

여기서 놓치면 안 되는 문장이 있다. Hub는 게시된 메타데이터를 **보여줄 뿐 검증하지 않는다.** 서명 검증은 cosign 같은 도구로 따로 해야 한다고 명시했다. 화면에 서명 표시가 떴다고 배포 파이프라인이 안전해지는 것은 아니다. 이미지를 고를 때 판단 근거로 쓰고, 실제 검증은 빌드나 배포 단계에 넣는 구조가 맞다.

## 3. GitHub Actions OIDC 연결

7월에 나온 기능이지만 결산 글에 다시 묶였다. 지금까지 Actions 워크플로는 Docker Hub 개인 액세스 토큰(PAT)이나 조직 액세스 토큰(OAT)을 GitHub secret에 넣어 썼다. 오래 사는 자격 증명이라 누군가 교체를 챙겨야 하고, 새면 회수될 때까지 비공개 이미지 pull과 악성 이미지 push가 가능하다.

OIDC 연결은 이 토큰을 실행마다 발급되는 짧은 수명의 토큰으로 바꾼다. 흐름은 이렇다.

1. GitHub가 저장소, 브랜치, 환경 정보를 담은 서명된 ID 토큰을 발급한다.
2. `docker/login-action`이 이 토큰을 Docker에 제시한다.
3. Docker가 서명을 확인하고 관리 콘솔에 설정한 ruleset과 대조한다.
4. 맞으면 ruleset 범위로 제한된 단기 토큰을 돌려준다. 몇 분 뒤 만료되고 재사용할 수 없다.

```yaml
permissions:
  contents: read
  id-token: write
steps:
  - name: Docker login
    uses: docker/login-action@v4 # v4.5.0+
    with:
      username: my-docker-org
    env:
      DOCKERHUB_OIDC_CONNECTIONID: ${{ vars.DOCKERHUB_OIDC_CONNECTIONID }}
```

연결은 Docker Home의 조직 설정에서 만든다. 연결당 ruleset은 최대 5개이고, subject claim으로 저장소와 브랜치를 고정한다. `repo:my-org/my-repo:ref:refs/heads/main`처럼 좁게 잡는 것을 권하고, `repo:my-org/*`는 권하지 않는다고 적었다. 개인적으로는 2026년 7월 15일 이후 만든 GitHub 저장소가 기본 subject claim에 불변 식별자(`repo:octocat@123456/my-repo@456789:...`)를 쓴다는 주석이 가장 걸렸다. 이전 형식으로 ruleset을 적으면 새 저장소에서 매칭이 실패한다. 실패하면 연결 페이지의 Failures 탭에 들어온 `sub` 값이 보이니 그걸 보고 맞춘다.

대상은 Docker Team, Business, Hardened Images 구독 조직과 오픈소스 후원 프로그램 조직이다. 기존 PAT와 OAT는 계속 동작하므로 워크플로마다 옮긴 뒤 secret을 지우면 된다.

## 4. 조직 단위 통제

결산 글의 기타 항목에 관리자 기능 두 가지가 있다. 조직 구성원이 공개 저장소를 만들지 못하게 막을 수 있고, Docker Hub의 개인 네임스페이스로 푸시하는 것도 제한할 수 있다. 사내 이미지를 실수로 개인 계정이나 공개 저장소에 올리는 사고를 설정으로 막는 장치다. 조직 액세스 토큰 권한도 넓어져서, 개인 계정 토큰 대신 조직 소유 자격 증명을 쓰는 CI 작업 범위가 늘었다.

### 점검 목록

- 베이스 이미지 선택 기준에 서명, SBOM, provenance 유무를 넣었는가
- 배포 파이프라인에서 cosign 같은 도구로 서명을 실제로 검증하는가
- GitHub Actions의 Docker Hub PAT, OAT를 OIDC 연결로 옮길 수 있는가
- ruleset subject claim이 새 저장소의 불변 식별자 형식과 맞는가
- 조직 설정에서 공개 저장소 생성과 개인 네임스페이스 푸시를 막았는가

## 참고 자료

- [What we shipped on Docker Hub in 2026](https://www.docker.com/blog/what-we-shipped-on-docker-hub-in-2026/)
- [Docker OIDC connections for GitHub Actions available for Docker Orgs](https://www.docker.com/blog/docker-oidc-connections-for-github-actions-available-for-docker-orgs/)
