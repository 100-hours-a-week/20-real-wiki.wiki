# 📑 목차
1. 📘 [1. 개요](#1-개요)
2. 📊 [2. CI 파이프라인 다이어그램](#2-ci-파이프라인-다이어그램)
3. 📄 [3. CI 설계 문서](#3-ci-설계-문서)
4. 🛠️ [4. 설정 및 스크립트 명세](#4-설정-및-스크립트-명세)
5. 📎 [5. 추가 자료 (선택)](#5-추가-자료-선택)


## 📘 1. 개요
이 문서는 "춘이네 비서실" 프로젝트에서 사용되는 CI(지속적 통합) 파이프라인의 설계 및 구현 내용을 정리한 문서이다.  
해당 파이프라인은 GitHub Actions 기반으로 구축되었으며, 프론트엔드(React), 백엔드(Spring Boot), AI 서버(FastAPI)의 세 레포지토리에 분산된 코드에 대해 **자동으로 Lint, 테스트, 빌드, 아티팩트 저장** 작업을 수행한다.

CI 도입을 통해 수작업 빌드 및 테스트에서 발생하던 **품질 문제, 속도 지연, 협업 단절** 등의 문제를 해결하고,  
**안정적이고 일관된 통합 환경을 구성**하는 것을 목표로 한다.

이 문서에서는 CI 파이프라인의 도입 배경, 도구 선택 이유, 단계별 구성, 주요 설정, 실행 흐름 등을 자세히 설명한다.

## 📊 2. CI 파이프라인 다이어그램

![aws](https://github.com/user-attachments/assets/4cc2277e-a4b9-44e7-a166-a377ee8975a6)
![gitflow](https://github.com/user-attachments/assets/05608465-8c86-428e-b6c4-80b3308598db)

---

## 📄 3. CI 설계 문서

### 3.1. CI 도입 배경

초기에는 코드를 병합한 뒤 직접 로컬에서 빌드 및 테스트를 진행하고, 직접 SFTP로 파일을 전송 후 EC2에 접속하여 쉘 스크립트의 실행을 통해 운영에 반영하는 **Big Bang 수동 배포** 방식을 사용했습니다. 하지만 다음과 같은 문제들로 CI 도입의 필요성을 느꼈습니다. 

(1) **신뢰성 및 테스트** 

- "춘이네 비서실" 서비스는 공지와 공지를 기반으로 한 챗봇의 신뢰성이 지켜져야하는 서비스다. 수동 배포 과정에서는 **스크립트 누락, 테스트 미수행, 실서버에 잘못된 파일 업로드** 등 다양한 형태의 실수가 발생할 수 있으며, 이는 서비스의 신뢰성을 떨어트리고 롤백이 필요한 상황을 야기한다. 따라서 다음과 같은 테스트가 필요하다. 

- 무음 오류 대응을 위한 자동화 통합 테스트: 
"춘이네 비서실"의 챗봇 응답, 공지 전송, 뉴스 발송 기능은 실패하더라도 사용자나 운영자가 즉시 인지하기 어렵다.

    일반적인 서비스는 페이지가 깨지거나 오류 메시지가 떠 문제를 즉시 파악할 수 있지만, 공지 전송 실패 / 챗봇 응답 누락 / 뉴스 미발송은 네트워크 등의 타 운영 장애나 서비스상 문제로 인식될 가능성이 있다. CI의 통합 테스트는 코드 병합 시점마다 이 무음 장애 가능성을 사전에 차단할 수 있다.

- 시간 기반 로직이 포함된 기능 특성 대응:
매일 오전 9시 뉴스 발송” 등 시간 조건이 포함된 기능은 테스트 난이도가 높다. 수동 테스트 시에는 특정 시간 조건을 맞추기 어렵고, QA 단계에서도 빠뜨리기 쉽다.

    CI 내에서 조건 분기 및 시간 기반 로직을 모의(mock) 테스트함으로써, 반복적이고 민감한 시간 로직의 정확성을 확보할 수 있다.

(2) **속도 및 비용** *정량적 결과 업데이트 예정*

- 수동 빌드는 작업자가 직접 실행하고 결과를 기다려야 하며, 평균적으로 **1회 빌드 및 테스트 완료까지 약  - 분 소요된다.** 
- 반면, GitHub Actions 기반의 자동 CI 환경에서는 **평균 분 내외로 전체 테스트 및 빌드 완료**, 빠르게 피드백이 제공되어 **개발-리뷰-반영 사이클이 약 % 이상 단축**된다. 
- 

(3) **운영 효율성**

- 풀스택, AI 담당자가 개발 완료 후 클라우드 담당자에게 따로 보고 및 대기를 하지 않더라도 **CI 서버가 항상 대기하고 동일한 절차를 수행**함으로써, **작업 공백이 없는 프로세스 유지가 가능하다.** 또한 클라우드 담당자가 CI 과정 대신 운영 장애 복구에 더 집중할 수 있다. 

(4) **안전성**: 

- 기존에는 SFTP/SSH를 통해 EC2에 직접 접속해야 했기 때문에, **SSH 키 유출, 접근 권한 분쟁, 실서버 환경 오염** 등의 보안 이슈가 잠재했다. 
- CI 도입 이후에는 **코드 기반의 검증 + 자동 실행** 구조로 바뀌며, **운영 서버에 대한 직접 접속이 제거되고, 실행 환경이 격리**된다. 이는 **서비스 안정성 확보에 기여한다.**

(5) **협업 향상**

- "춘이네 비서실" 팀에는 BE와 FE 담당자가 각 한 명씩 존재해 상호 빠른 코드 리뷰가 이루어지기 어렵다. 따라서 자동화 된 CI 환경은 코드의 신뢰성 및 협업의 효율성을 향상시킨다. 
- 또한 **모든 실행 내역이 CI 도구의 로그로 기록**되고, 테스트 결과와 품질 상태가 **PR 화면에서 시각적으로 공유**되므로 병합 시점의 품질 신뢰도가 상승한다. 또한 커밋 하나만으로도 모든 분야의 팀원이 **일관된 테스트와 빌드 결과를 항상 확보**할 수 있게 된다. 


### 선택 도구 : Github Actions

선택한 이유는 다음과 같습니다.

(1) 비용:  

- Travis CI, CircleCi 등 부분 무료로 운영되며 기능이 제한적인 ci 도구가 많음.
- GitHub Actions의 경우 public repo는 무료 사용 가능. private repo를 사용한다고 가정해도, 기본 러너 성능(2-core, 7GB RAM)은 현재 워크로드에 무리 없이 사용 가능. 500mb / 2000분(월) 무료 사용량 기준으로, 5분 정도의 ci 속도를 가정하였을때  하루에 10회씩 커밋 테스트를 실행해도 여유로움. main merge시에만 ci 가능하도록 설정하는 것을 감안할 때, 초기 프로젝트 진행 중 크레딧이 모자라지 않을 것으로 추산함.

(2) Github 사용: 

- 프로젝트를 github로 관리할 것이므로, 공식적으로 내장된 기능인 actions를 사용해 관리에 용이하게 하고자 함. 한 플랫폼에서 관리 가능. 또한 github와 연동이 어려운 ci 도구는 배제. 외부 계정 연동과 퍼미션 이슈 등 또한 존재하지 않음.

-> github 사용 이유 :

1. GitHub는 개발자들이 가장 많이 사용하는 버전 관리 플랫폼

- GitHub는 전 세계 개발자들 사이에서 가장 널리 사용되는 버전 관리 플랫폼으로, 협업과 자동화 도구 연동이 용이
- 높은 점유율을 바탕으로 다양한 오픈소스 자료, 코드 예제, 툴이 GitHub 중심으로 구성되어 있어 개발 생산성을 높일 수 있음
- 팀 내외 협업에서 사용법 공유가 쉽고, 개발자 친화적인 UI/UX를 제공

2. 브랜치 전략

- Git은 분산 버전 관리 시스템(DVCS)으로, 로컬에서 브랜치를 자유롭게 만들고 병합할 수 있어 Git Flow, GitHub Flow 전략을 쉽게 적용할 수 있음
- 반면 SVN은 중앙집중형(CVCS)으로 브랜치 생성이 무겁고 병합 충돌이 자주 발생해 기능 단위 개발 전략에 부적합
- 우리 프로젝트는 기능 단위 브랜치 전략(ex. `feature/login`)을 통해 안정성을 유지하고자 하므로 Git 기반 플랫폼이 필요

(3) 관리 문제: 

- Jenkins는 무료지만 Jenkins용 EC2 서버를 띄우거나 로컬에서 자체적으로 돌리는 등 설치가 필요함. 

(4) 문서 및 오픈소스: 

- github actions는 젠킨스보다는 사용 빈도가 낮지만, 인지도가 높고 관련 레퍼런스가 많은 편에 속함.

(5) 보안 관리: 

- github action secrets를 통해 github 내에서 토큰 등 관리 가능.

다른 ci 도구를 선택하지 않은 이유는 다음과 같습니다. 

도구 | 장점 | 단점 | 우리 프로젝트에 부적합한 이유
-- | -- | -- | --
Jenkins | - 오픈소스, 유연한 플러그인  - 복잡한 파이프라인 설계 가능 | - 설치 및 관리 부담 큼  - 별도 서버/인프라 필요 | 인프라 관리 부담 + 러닝 커브가 커 초기 셋업에 시간 소모됨
Travis CI | - GitHub와 연동 쉬움  - 간단한 설정 | - 무료 플랜 사용 제한 많음  - 속도 느림  - 유지보수 불안정 | 개인용/소규모에 적합, 팀 개발에는 신뢰성/속도 미흡
CircleCI | - 빠른 빌드 속도  - Docker 환경 최적화 | - 무료 플랜에서 동시 실행 제한  - UI 복잡함 | React/Java/Python이 분리된 구조에선 구성 복잡도 증가
GitLab CI | - GitLab과 완전 통합  - 자체 Runner 가능 | - GitHub와 연동 어려움  - 사내 GitLab이 없으면 이점 없음 | GitHub 기반 프로젝트와 구조 상 충돌됨
Bitbucket Pipelines | - Bitbucket 사용 시 내장 | - 기능 제한 많음  - 설정 유연성 부족 | GitHub를 사용하므로 사용 불가


### 파이프라인 단계별 수행 작업, 사용 기술, 입력/출력

| 레포 | 브랜치 | Lint | Unit Test | Integration | Build | Artifact |
| --- | --- | --- | --- | --- | --- | --- |
| FE | feature | ✅ | ✅ | ❌ | ❌ | ❌ |
| FE | develop | ✅ | ✅ | ✅ | ❌ | ❌ |
| FE | main | ✅ | ✅ | ✅ | ✅ | ✅ (`build/`) |
| BE | feature | ✅ | ✅ | ❌ | ❌ | ❌ |
| BE | develop | ✅ | ✅ | ✅ | ❌ | ❌ |
| BE | main | ✅ | ✅ | ✅ | ✅ | ✅ (`.jar`) |
| AI | feature | ✅ | ✅ | ❌ | ❌ | ❌ |
| AI | develop | ✅ | ✅ | ✅ | ❌ | ❌ |
| AI | main | ✅ | ✅ | ✅ | ❌ *(생략)* | ✅ (전체 소스) |

1. `feature/*` 브랜치에서는 **Prettier + 유닛 테스트만 수행**하여 빠른 피드백 제공
2. `develop` 브랜치에서는 **통합 테스트까지 포함**하여 시나리오 검증
3. `main` 브랜치에서는 **빌드와 아티팩트 저장까지 포함**한 최종 배포 대상 검증 완료

| 레포 | Lint 도구 | Unit Test 도구 | Integration Test 도구 |
| --- | --- | --- | --- |
| FE | Prettier | Jest | Jest (컴포넌트 통합) or Cypress |
| BE | Prettier | JUnit 5 | JUnit + Spring 통합 환경 |
| AI | flake8 | pytest | pytest + requests (FastAPI 연동) |

### CI 결과 활용 방안

- **빌드 배지 표시**
    
    → README.md에 현재 빌드 상태 뱃지 삽입:
    

```markdown
markdown
복사편집
![CI Status](https://github.com/OWNER/REPO/actions/workflows/ci.yml/badge.svg)

```

- **Discord 알림 연동**
    
    → 실패 시 웹훅으로 알림 보내도록 설정
    
- **PR 병합 차단**
    
    → branch protection rule을 통해 테스트 실패 시 병합 차단
    

---

## 🛠️ 4. 설정 및 스크립트 명세

1. fe repo

```jsx
# .github/workflows/ci.yml
name: Frontend CI Pipeline

on:
  pull_request:
    branches: [main, develop]

jobs:
  frontend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Setup Node
        uses: actions/setup-node@v3
        with:
          node-version: 18

      - name: Install dependencies
        run: npm ci

      - name: Lint (Prettier)
        run: npm run format:check

      - name: Unit Test (Jest)
        run: npm run test:unit

      - name: Integration Test (Jest or Cypress)
        if: github.ref == 'refs/heads/main' || github.ref == 'refs/heads/develop'
        run: npm run test:integration

      - name: Build (main only)
        if: github.ref == 'refs/heads/main'
        run: npm run build

      - name: Upload Artifact (main only)
        if: github.ref == 'refs/heads/main'
        uses: actions/upload-artifact@v3
        with:
          name: frontend-build
          path: build/
          
      - name: Discord Notify
  if: always()  # 성공/실패와 관계없이 실행됨
  env:
    DISCORD_WEBHOOK: ${{ secrets.DISCORD_WEBHOOK }}
  run: |
    STATUS=${{ job.status }}
    curl -H "Content-Type: application/json" \
         -X POST \
         -d "{\"content\": \"🔔 CI 결과: **${STATUS}**\n📦 Repo: \`${{ github.repository }}\`\n🔁 Branch: \`${{ github.ref_name }}\`\"}" \
         $DISCORD_WEBHOOK
```

2. be repo

```jsx
name: Backend CI Pipeline

on:
  pull_request:
    branches: [main, develop]

jobs:
  backend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Setup Java
        uses: actions/setup-java@v3
        with:
          java-version: '17'
          distribution: 'temurin'

      - name: Lint (Prettier)
        run: prettier --check "src/**/*.java"

      - name: Unit Test (JUnit)
        run: ./gradlew test

      - name: Integration Test (Spring)
        if: github.ref == 'refs/heads/main' || github.ref == 'refs/heads/develop'
        run: ./gradlew integrationTest

      - name: Build (main only)
        if: github.ref == 'refs/heads/main'
        run: ./gradlew build

      - name: Upload JAR (main only)
        if: github.ref == 'refs/heads/main'
        uses: actions/upload-artifact@v3
        with:
          name: backend-jar
          path: build/libs/*.jar
             
       - name: Discord Notify
  if: always()  # 성공/실패와 관계없이 실행 됨
  env:
    DISCORD_WEBHOOK: ${{ secrets.DISCORD_WEBHOOK }}
  run: |
    STATUS=${{ job.status }}
    curl -H "Content-Type: application/json" \
         -X POST \
         -d "{\"content\": \"🔔 CI 결과: **${STATUS}**\n📦 Repo: \`${{ github.repository }}\`\n🔁 Branch: \`${{ github.ref_name }}\`\"}" \
         $DISCORD_WEBHOOK        
```

3. ai repo

```jsx
name: AI Server CI Pipeline

on:
  pull_request:
    branches: [main, develop]

jobs:
  ai:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Setup Python
        uses: actions/setup-python@v4
        with:
          python-version: 3.10

      - name: Install Dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt
          pip install flake8 pytest requests

      - name: Lint (flake8)
        run: flake8 app

      - name: Unit Test (pytest)
        run: pytest tests/unit

      - name: Integration Test (FastAPI requests)
        if: github.ref == 'refs/heads/main' || github.ref == 'refs/heads/develop'
        run: pytest tests/integration

      - name: Upload Source (main only)
        if: github.ref == 'refs/heads/main'
        uses: actions/upload-artifact@v3
        with:
          name: ai-source
          path: .
          
      - name: Discord Notify
  if: always()  # 성공/실패와 관계없이 실행됨
  env:
    DISCORD_WEBHOOK: ${{ secrets.DISCORD_WEBHOOK }}
  run: |
    STATUS=${{ job.status }}
    curl -H "Content-Type: application/json" \
         -X POST \
         -d "{\"content\": \"🔔 CI 결과: **${STATUS}**\n📦 Repo: \`${{ github.repository }}\`\n🔁 Branch: \`${{ github.ref_name }}\`\"}" \
         $DISCORD_WEBHOOK
```

 

### CI 파이프라인 단계 요약표

| 레포 | 단계 | 역할 | 성공/실패 기준 | 산출물 위치 |
| --- | --- | --- | --- | --- |
| FE (React) | Lint | Prettier로 코드 스타일 검사 | 오류 발생 시 실패 | - |
| FE | Unit Test | Jest로 단위 테스트 수행 | 테스트 실패 시 실패 | `coverage/
HTML 형식의 커버리지 리포트` |
| FE | Integration Test | Jest로 통합 시나리오 검증 | 시나리오 실패 시 실패 | - |
| FE | Build | npm run build 사용한 정적 리소스 번들링 (`build/`) | 빌드 실패 시 중단 | `build/` |
| FE | Artifact 저장 | `build/` 저장 (배포/테스트용) | 이전 단계 성공 시 저장 | GitHub Artifacts: `frontend-build` |

| 레포 | 단계 | 역할 | 성공/실패 기준 | 산출물 위치 |
| --- | --- | --- | --- | --- |
| BE (Spring) | Lint | Prettier or Checkstyle로 자바 스타일 검사 | 규칙 위반 시 실패 | - |
| BE | Unit Test | JUnit5 + Mockito 기반 단위 테스트 | 테스트 실패 시 실패 | build/test-results/ |
| BE | Integration Test | Spring 환경 통합 테스트 (DB/API 포함) | 요청 실패 시 실패 | - |
| BE | Build | Gradle로 .jar 파일 빌드 | 컴파일/의존성 오류 시 실패 | build/libs/*.jar |
| BE | Artifact 저장 | .jar 파일 저장 | 성공 시 저장 | GitHub Artifacts: backend-jar |

| 레포 | 단계 | 역할 | 성공/실패 기준 | 산출물 위치 |
| --- | --- | --- | --- | --- |
| AI (FastAPI) | Lint | flake8  | 스타일 위반 시 실패 | - |
| AI | Unit Test | pytest로 기능 단위 테스트 | 실패 시 중단 | - |
| AI | Integration Test | FastAPI 서버에 HTTP 요청 테스트 (requests) | 실패 시 중단 | - |
| AI | Artifact 저장 | 전체 소스 압축 저장 | 성공 시 저장 | GitHub Artifacts: ai-source |

---

## 📎 5. 추가 자료 (선택)

CI 도입 전후의 변화를 나타내는 **지표나 사례**를 제시할 수 있습니다. (예: CI 전에는 배포 전 테스트에 평균 2시간 소요 -> CI 후 15분으로 단축된 **그래프**, 또는 과거에 놓쳤던 버그를 CI로 사전에 잡아낸 사례 요약) 이러한 자료는 CI 파이프라인 구축의 가치를 팀과 이해관계자에게 납득시키는 데 도움이 됩니다.