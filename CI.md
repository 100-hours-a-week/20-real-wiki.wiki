# 목차
> - [1.📘 개요](#-1-개요)
> - [2.📊 CI 파이프라인 다이어그램](#-2-ci-파이프라인-다이어그램)
> - [3.📄 CI 설계 문서](#-3-ci-설계-문서)
>    - [3.1. CI 도입 배경](#31-ci-도입-배경)
>    - [3.2. 선택 도구: GitHub Actions](#32-선택-도구-github-actions)
>    - [3.3. 파이프라인 구성](#33-파이프라인-구성)
>    - [3.4. CI 결과 활용 방안](#34-ci-결과-활용-방안)
> - [4.🛠️ 설정 및 스크립트 명세](#-4-설정-및-스크립트-명세)
>    - [4.1 스크립트 명세](#41-스크립트-명세)
>    - [4.2 CI 파이프라인 단계 요약표](#42-ci-파이프라인-단계-요약표)
> - [5.📎 추가 자료 (선택)](#-5-추가-자료-선택)


# 📘 1. 개요
이 문서는 "춘이네 비서실" 프로젝트에서 사용되는 CI(지속적 통합) 파이프라인의 설계 및 구현 내용을 정리한 문서이다.  
해당 파이프라인은 GitHub Actions 기반으로 구축되었으며, 프론트엔드(React), 백엔드(Spring Boot), AI 서버(FastAPI)의 세 레포지토리에 분산된 코드에 대해 **자동으로 Lint, 테스트, 빌드, 아티팩트 저장** 작업을 수행한다.

CI 도입을 통해 수작업 빌드 및 테스트에서 발생하던 **품질 문제, 속도 지연, 협업 단절** 등의 문제를 해결하고,  
**안정적이고 일관된 통합 환경을 구성**하는 것을 목표로 한다.

이 문서에서는 CI 파이프라인의 도입 배경, 도구 선택 이유, 단계별 구성, 주요 설정, 실행 흐름 등을 자세히 설명한다.

---

# 📄 2. CI 설계 문서

---

## 2.1. CI 도입 배경

초기에는 로컬에서 빌드 및 테스트 후 SFTP로 파일을 전송하고, EC2에 접속해 수동으로 배포하는 **Big Bang 방식**을 사용했다. 하지만 다음과 같은 문제들로 인해 CI 도입의 필요성이 제기되었다. 

- 신뢰성 및 테스트 확보

> "춘이네 비서실"`은 공지 기반 챗봇으로 **신뢰성**이 요구됨. <br>
> 수동 배포 과정에서 발생 가능한 문제: 테스트 누락, 스크립트 오류, 잘못된 파일 업로드

> **무음 오류 대응**: 챗봇 응답 실패, 뉴스 발송 누락 등 UI 오류처럼 바로 인지되지 않는 문제 → CI를 통한 사전 테스트로 예방 <br>
> **시간 기반 로직 테스트**: “오전 9시 뉴스 발송” 등 시간 조건은 QA에서 빠지기 쉽고, 특정 시간 조건을 맞추기 어려움 → CI에서 mocking을 통해 테스트

- 속도 및 비용 절감 *(정량 수치 추후 기입)*

> 수동 빌드: 평균 `-분` 소요  <br>
> 자동 CI: 평균 `-분` 내외 완료 → **개발-리뷰-배포 사이클 단축**

- 운영 효율성

> 클라우드 담당자 없이도 **CI 서버가 자동 처리**하므로, 작업 공백이 없는 프로세스 유지가 가능 <br>
> 반복 업무 제거 → 클라우드 담당자는 운영 이슈 대응에 집중 가능

- 보안성 강화

> SSH 접속 방식에서 발생 가능한 보안 이슈 제거,  **CI 실행 환경 격리**로 안전한 운영 가능

- 협업 효율성 향상

> BE와 FE 담당자가 각 한 명씩 존재해 상호 빠른 코드 리뷰가 이루어지기 어려움. -> **자동 테스트** 및 **CI 로그 시각화**, **일관된 결과 확보**로 리뷰 품질 향상 <br>
> 또한 커밋 하나만으로도 모든 분야의 팀원이 **일관된 테스트와 빌드 결과를 항상 확보**할 수 있게 됨 

---

## 2.2. CI 도구 선택

### 2.2.1 GitHub 사용 이유

| 항목 | 내용 |
|------|------|
| **높은 점유율** | 전 세계 개발자들이 가장 많이 사용하는 버전 관리 플랫폼| 
| **브랜치 전략** | 분산 VCS 기반 브랜치 전략 운영 가능| 

### 2.2.2 GitHub Actions 사용 이유

| 항목 | 내용 |
|------|------|
| **비용** | Public Repo 무료, Private Repo도 기본 제공량 충분. [1] |
| **GitHub 연동** | 같은 플랫폼에서 관리 가능, 별도 연동 불필요 |
| **간편한 관리** | Jenkins 등 대비 설치 및 유지 부담 없음 |
| **참조 문서** | 오픈소스/공식 문서 풍부 |
| **보안성** | Secrets 기능으로 민감 정보 안전하게 관리 가능 |

> [1] 500mb / 2000분(월) 무료 사용량 기준으로 5분 정도의 ci 속도를 가정하였을때 하루에 10회씩 커밋 테스트를 실행해도 여유로워, 초기 프로젝트 진행 중 크레딧이 모자라지 않을 것으로 추산함.


### 2.2.3 다른 CI 도구와의 비교

| 도구 | 장점 | 단점 | 부적합한 이유 |
|------|------|------|----------------|
| Jenkins | 오픈소스, 플러그인 풍부 | 설치/관리 부담, 서버 필요 | 러닝 커브 높고 인프라 필요 |
| Travis CI | GitHub 연동 쉬움 | 제한적 무료 플랜, 속도 느림 | 팀 단위 테스트에는 불충분 |
| CircleCI | 빠름, Docker 친화 | 동시 실행 제한, UI 복잡 | 다중 레포 구성 시 어려움 |
| GitLab CI | GitLab에 최적화 | GitHub 연동 어려움 | GitHub 기반 프로젝트와 충돌 |
| Bitbucket Pipelines | Bitbucket 내장 | 기능 제한, 유연성 낮음 | GitHub 사용으로 사용 불가 |

---

## 2.3. 파이프라인 구성
### 📊 2.3.1 CI 파이프라인 다이어그램

![gitflow-gitflow drawio](https://github.com/user-attachments/assets/aaa03fb3-ce53-46dd-94a4-584d36a1eda8)

### 2.3.2 브랜치별 테스트 흐름

| 브랜치 | Lint | Unit Test | Integration Test | Build | Artifact |
|--------|------|-----------|------------------|-------|----------|
| `feature/*` | ✅ | ✅ | ❌ | ❌ | ❌ |
| `develop`   | ✅ | ✅ | ✅ | ❌ | ❌ |
| `main`      | ✅ | ✅ | ✅ | ✅ | ✅ |

> `feature/*`: 빠른 피드백 제공  
> `develop`: 통합 시나리오 검증  
> `main`: 빌드 및 아티팩트 생성 포함

### 2.3.3 레포별 테스트 도구

| 레포 | Lint 도구 | Unit Test | Integration Test |
|------|-----------|-----------|------------------|
| FE (React) | Prettier | Jest | Cypress 또는 통합 Jest |
| BE (Spring) | Prettier | JUnit 5 | Spring 통합 테스트 |
| AI (FastAPI) | flake8 | pytest | pytest + requests |

---

## 2.4. CI 결과 활용 방안
### 2.4.1 GitHub Actions 결과 확인

GitHub Actions를 통해 실행된 각 빌드의 상세 결과는 다음 경로에서 확인 할 수 있다. 

- **Actions 탭:** 각 워크플로우 실행 이력을 시간순으로 확인할 수 있으며, 실행된 각 Job과 Step별 로그를 확인할 수 있음
- **워크플로우별 상태 필터링:** `All Workflows`, `Failed`, `Success` 등 조건별 필터로 상태 관리 가능
- **리포지토리 커밋 히스토리 옆 아이콘:** 커밋 목록에서도 각 커밋에 대한 CI 결과(success/failure)를 직관적으로 확인할 수 있음

> 예: 커밋 옆 초록색 체크 ✔️ 또는 빨간색 ❌ 표시를 통해 CI 상태 즉시 확인 가능

워크플로우의 결과를 GitHub 자체 UI를 통해 직관적으로 접근할 수 있기 때문에, 협업 중에도 빠르게 실패 지점을 추적하고 디버깅할 수 있다.
### 2.4.2 빌드 배지 표시
- README.md에 현재 빌드 상태 뱃지 삽입:

- AI:    ```![AI CI](https://github.com/100-hours-a-week/20-real-ai/actions/workflows/ci.yml/badge.svg) ```
- 백엔드:     ```![BE CI](https://github.com/100-hours-a-week/20-real-be/actions/workflows/ci.yml/badge.svg) ```
- 클라우드:   ```![Cloud CI](https://github.com/100-hours-a-week/20-real-cloud/actions/workflows/ci.yml/badge.svg)```
- 프론트엔드: ```![FE CI](https://github.com/100-hours-a-week/20-real-fe/actions/workflows/ci.yml/badge.svg) ```

> ci.yml 은 실제 ci yml 파일 명으로 변경 필요. 


### 2.4.3 Discord 알림 연동  
- 실패 시 웹훅으로 알림 보내도록 설정
```jsx
- name: Discord Notify
  if: always()  # 성공/실패와 관계없이 실행
  env:
    DISCORD_WEBHOOK: ${{ secrets.DISCORD_WEBHOOK }}
  run: |
    STATUS=${{ job.status }}
    RUN_URL="https://github.com/${{ github.repository }}/actions/runs/${{ github.run_id }}"

    MESSAGE="🔔 CI 결과: **${STATUS}**\n📦 Repo: \`${{ github.repository }}\`\n🔁 Branch: \`${{ github.ref_name }}\`"

    if [ "$STATUS" != "success" ]; then
      MESSAGE="${MESSAGE}\n❌ [실패 로그 보러 가기](${RUN_URL})"
    fi

    curl -H "Content-Type: application/json" \
         -X POST \
         -d "{\"content\": \"${MESSAGE}\"}" \
         $DISCORD_WEBHOOK

```
> Success Example: <br>
🔔 CI 결과: **success** <br>
📦 Repo: `username/my-repo`<br>
🔁 Branch: `main`

> Failure Example: <br>
🔔 CI 결과: **failure** <br>
📦 Repo: `username/my-repo`<br>
🔁 Branch: `feature/login-fix` <br>
❌ [실패 로그 보러 가기](https://github.com/username/my-repo/actions/runs/1234567890) <br>

    
### 2.4.4 PR 병합 차단  
- branch protection rule을 통해 테스트 실패 시 병합 차단

---

# 🛠️ 3. 설정 및 스크립트 명세

## 3.1 [Backend Repository](CI/Backend)
## 3.2 [Frontend Repository](CI/Frontend)
## 3.3 [AI Repository](CI/AI)

### (1) fe repo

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

### (2) be repo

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

### (3) ai repo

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

 

## 3.2 CI 파이프라인 단계 요약표
## 3.2 CI 파이프라인 단계 요약표

### (1) fe repo
| 레포지토리 | 단계 | 역할 | 성공/실패 기준 | 산출물 위치 |
| --- | --- | --- | --- | --- |
| FE (React) | Lint | Prettier로 코드 스타일 검사 | 오류 발생 시 실패 | - |
| FE | Unit Test | Jest로 단위 테스트 수행 | 테스트 실패 시 실패 | `coverage/
HTML 형식의 커버리지 리포트` |
| FE | Integration Test | Jest로 통합 시나리오 검증 | 시나리오 실패 시 실패 | - |
| FE | Build | npm run build 사용한 정적 리소스 번들링 (`build/`) | 빌드 실패 시 중단 | `build/` |
| FE | Artifact 저장 | `build/` 저장 (배포/테스트용) | 이전 단계 성공 시 저장 | GitHub Artifacts: `frontend-build` |

### (2) be repo
| 레포지토리 | 단계 | 역할 | 성공/실패 기준 | 산출물 위치 |
| --- | --- | --- | --- | --- |
| BE (Spring) | Lint | Prettier or Checkstyle로 자바 스타일 검사 | 규칙 위반 시 실패 | - |
| BE | Unit Test | JUnit5 + Mockito 기반 단위 테스트 | 테스트 실패 시 실패 | build/test-results/ |
| BE | Integration Test | Spring 환경 통합 테스트 (DB/API 포함) | 요청 실패 시 실패 | - |
| BE | Build | Gradle로 .jar 파일 빌드 | 컴파일/의존성 오류 시 실패 | build/libs/*.jar |
| BE | Artifact 저장 | .jar 파일 저장 | 성공 시 저장 | GitHub Artifacts: backend-jar |

### (3) ai repo
| 레포지토리 | 단계 | 역할 | 성공/실패 기준 | 산출물 위치 |
| --- | --- | --- | --- | --- |
| AI (FastAPI) | Lint | flake8  | 스타일 위반 시 실패 | - |
| AI | Unit Test | pytest로 기능 단위 테스트 | 실패 시 중단 | - |
| AI | Integration Test | FastAPI 서버에 HTTP 요청 테스트 (requests) | 실패 시 중단 | - |
| AI | Artifact 저장 | 전체 소스 압축 저장 | 성공 시 저장 | GitHub Artifacts: ai-source |

---

# 📎 4. 추가 자료 (선택)

CI 도입 전후의 변화를 나타내는 **지표나 사례**를 제시할 수 있습니다. (예: CI 전에는 배포 전 테스트에 평균 2시간 소요 -> CI 후 15분으로 단축된 **그래프**, 또는 과거에 놓쳤던 버그를 CI로 사전에 잡아낸 사례 요약) 이러한 자료는 CI 파이프라인 구축의 가치를 팀과 이해관계자에게 납득시키는 데 도움이 됩니다.