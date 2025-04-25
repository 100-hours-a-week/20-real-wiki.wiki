# 목차
> - [1. 🚀 CD 도입 보고서](#1--cd-도입-보고서)
>    - [1-1. 개요](#1-1-개요)
>    - [1-2. 우리 서비스에 CD가 필요한 핵심 이유](#1-2-우리-서비스에-cd가-필요한-핵심-이유)
>    - [1-3. CD 파이프라인 다이어그램](#1-3-CD-파이프라인-다이어그램)
>    - [1-4. 기존 방식의 문제점 (수동 FTP 배포)](#1-4-기존-방식의-문제점-수동-ftp-배포)
>    - [1-5. CI/CD 전환 개요](#1-5-cicd-전환-개요)
>    - [1-6. 도식 비교 (Before vs After)](#1-6-도식-비교-before-vs-after)
>    - [1-7. 기대 효과](#1-7-기대-효과)
>    - [1-8. 결론](#1-8-결론)
>    - [📁 관련 문서](#-관련-문서)
> - [2. 🚀 CD 개요 및 배포 전략](#2--CD-개요-및-배포-전략)
>    - [2-1. CD 적용 범위](#2-1-cd-적용-범위)
>    - [2-2. 선택한 배포 전략: 빅뱅(Big-Bang) 배포](#2-2-선택한-배포-전략-빅뱅big-bang-배포)
>    - [2-3. 전략 요약](#2-3-전략-요약)
> - [3. 🔧 CD 파이프라인 설계 및 흐름도](#3--CD-파이프라인-설계-및-흐름도)
>    - [3-1. 전체 흐름 요약](#3-1-전체-흐름-요약)
>    - [3-2. 단계별 처리](#3-2-단계별-처리)
> - [4. ⚙️ GitHub Actions 워크플로우 및 배포 스크립트](#4-%EF%B8%8F-github-actions-워크플로우-및-배포-스크립트)
>    - [4-1. GitHub Actions - **cd.yml** 요약](#4-1-github-actions---cdyml-요약)
>    - [4-2. Next.js + Nginx - **appspec.yml** 요약](#4-2-nextjs--nginx---appspecyml-요약)
>    - [4-3. Spring Boot - **appspec.yml** 요약](#4-3-spring-boot---appspecyml-요약)
>    - [4-4. FastAPI - **appspec.yml** 요약](#4-4-fastapi---appspecyml-요약)
> - [5. Hook Scripts 예시](#5-hook-scripts-예시)
>    - [5-1. Next.js](#5-1-nextjs)
>    - [5-2. Spring Boot](#5-2-spring-boot)
>    - [5-3. FastAPI](#5-3-fastapi)

# 1. 🚀 CD 도입 보고서 <br>

## 1-1. 개요

본 문서는 기존 수동 FTP 배포 방식의 한계를 분석하고, GitHub Actions 기반의 CD 파이프라인을 도입함으로써 얻은 개선 효과를 설명한다.
특히, 뉴스/공지, 위키, 챗봇, 메시지 기능을 갖춘 본 서비스는 민감한 기능을 자주 업데이트할 필요가 있어, 빠르고 신뢰성 있는 자동 배포 체계가 필수다.

## 1-2. 우리 서비스에 CD가 필요한 핵심 이유
<br>

**1. 위키 기능은 UX 개선이 잦고 민감함**
- 사용자들이 직접 사용하는 기능 → 작은 버그나 UI 수정이 자주 발생.
- 예: “저장 버튼이 너무 작다”, “편집이 느리다” 같은 이슈.
- CD 없으면 매번 수동 빌드, 배포 반복 → 피로도 ↑
- CD 도입하면 UX 수정 → 커밋 → 바로 반영 → 빠른 피드백 루프
<br>

**2. 관리자 메시지 오류는 즉시 대응 필요**
- 메시지 발송 실패, 오타, 권한 오류 등은 서비스 신뢰도에 직결.
- 예: “수신자 목록 오류 → 모든 수강생에게 잘못된 메시지 전송”
- CD가 있으면 핫픽스를 **빠르게 반영해**, 사고 대응 속도 개선.
<br>

**3. 챗봇 기능은 반복적인 배포가 핵심**
- 챗봇 응답 수정, 새 지식 추가, 프롬프트 변경 등은 매우 자주 발생.
- CD 없으면: 매번 수동 수정 → 개발 서버 반영 → 운영 서버 복사
- CD 있으면: 프롬프트 개선 → 커밋 → 바로 배포 → 지속적인 성능 향상 가능
<br>

**4. 블루그린 배포는 안정성과 무중단을 동시에 보장**
- 기존 방식은 배포 도중 문제가 생기면 서비스 전체가 중단될 수 있음
- 블루그린은 현재 운영 중인 Blue 환경은 그대로 유지한 채, Green 환경에 새 버전 배포 -> 테스트 -> 전환하는 구조
- 실패 시 즉시 Blue 환경으로 롤백 가능
- 특히, 챗봇이나 공지 메시지처럼 사용자 접점이 잦은 서비스에서는 실시간 대응이 매우 중요

**수강생을 대상으로 하는 실시간 정보 서비스**인 우리 서비스에선,
- 빠른 배포 주기
- 반복 가능하고 안전한 핫픽스
- 운영자의 수고 절감 <br>
을 모두 가능하게 하는 **지속적 배포(CD)** 는 운영 안정성과 사용자 경험을 동시에 지키는 핵심 인프라기 때문에, 우리 서비스에 반드시 도입해야 한다.

<br>

---
## 1-3. CD 파이프라인 다이어그램 

<br>

![ktb final-CD 파이프라인 drawio](https://github.com/user-attachments/assets/14e8f893-9adf-49f6-90f3-c9e6aa1a378b)


<br>

## 1-4. 기존 방식의 문제점 (수동 FTP 배포)

<br>

- 수작업으로 인한 **배포 실수 및 누락** 발생
- 운영 서버 상태와 Git 커밋 상태의 **불일치**로 디버깅 어려움
- 배포 **이력 추적 불가** → 어떤 버전이 배포되었는지 알 수 없음
- **무중단 배포 구현 어려움** → 서비스 영향 가능성 존재
- **인력 의존도 높음** → 특정 인원이 없으면 배포 불가

<br>

---

## 1-5. CI/CD 전환 개요

<br>

- CI: GitHub Actions 기반 자동 빌드 및 테스트 실행
- CD: 빌드 산출물을 EC2 인스턴스에 자동 배포 (CodeDeploy 이용한 Blue-Green 배포 전략 도입)
- 트리거: `main` 브랜치 머지 & CI 파이프라인 성공
- 추가 요소: 배포 전 헬스 체크, 실패 시 자동 알림 또는 롤백 가능성 확보

<br>

---

## 1-6. 도식 비교 (Before vs After)

<br>

### 📦 기존: 수동 FTP 방식
로컬 빌드 → FTP 업로드 → 파일 덮어쓰기 → 서비스 재시작 → 수동 롤백

<br>

### ⚙️ 변경 후: CI/CD 파이프라인
GitHub 커밋 → CI (Build/Test) → CD (Blue-Green 무중단 배포 진행) → 헬스체크 → 배포 성공 or 롤백

<br>

---

## 🆚 Before & After 비교 표

<br>

| 항목             | 수동 FTP 방식           | CI/CD 파이프라인              |
|------------------|--------------------------|-------------------------------|
| 배포 방식        | 로컬 수동 업로드         | GitHub Actions 자동화         |
| 신뢰성           | 수작업 오류 가능성 높음   | 테스트 및 헬스체크 포함       |
| 이력 추적       | 불가능                   | Git 커밋 및 워크플로우 기록   |
| 롤백            | 수동으로 복원            | 자동화된 스크립트 및 전략 가능 |
| 확장성           | 환경 변화 대응 어려움     | ArgoCD, Helm 등 확장 용이     |

---

## 1-7. 기대 효과

<br>

- **배포 시간 단축** (수 분 → 수 초 ~ 1분 내외)
- **릴리즈 주기 증가** (주 1회 → 수 회 이상 가능)
- **테스트 및 검증 강화** (테스트 실패 시 자동 차단)
- **보안 및 일관성 확보** (환경 변수, 시크릿 통합 관리)
- **작업 분산 및 자동화** (개발자 누구나 배포 가능)

---

## 1-8. 결론

<br>

CI/CD 파이프라인은 단순한 자동화를 넘어서, **배포 품질과 속도, 안정성, 팀 생산성까지 향상**시키는 핵심 인프라다.

지속적인 개선과 모니터링 체계를 통해, 안정적인 서비스 운영과 빠른 기능 릴리즈를 동시에 달성할 수 있다.

우리 서비스처럼 사용자 상호작용이 중요한 경우, CD는 실시간 대응성과 민첩한 서비스 개선에 매우 중요하다.

---

# 2. 🚀 CD 개요 및 배포 전략

## 2-1. CD 적용 범위

<br>

- **자동 배포**: prod 환경까지 자동 배포(빅뱅 배포 환경에서는 dev, stage 인프라 분리를 진행하지 않기 때문에)

<br>

## 2-2. 선택한 배포 전략: Blue-Green 배포

<br>

- 이유: 단일 EC2 환경에서는 간결하고 효과적인 구조
- 향후 계획: Kubernetes 도입 시 ArgoCD + Blue-Green 배포 전략 이행

<br>

## 2-3. 전략 요약

<br>

| 항목             | 선택                     |
|------------------|--------------------------|
| 배포 모델        | Continuous Delivery       |
| 배포 전략        | Blue-Green                 |
| 대상 환경        | EC2 Auto Scailing Group (Spring Boot, Nginx, FastAPI) - Blue-TG, Green-TG |

<br>

---
# 3. 🔧 CD 파이프라인 설계 및 흐름도

<br>

## 3-1. 전체 흐름 요약

<br>

> GitHub Main Branch Merge <br>
> ↓ <br>
> CI (Build, Test) <br>
> ↓ <br>
> CD (S3 업로드 + CodeDeploy 트리거) <br>
> ↓ <br>
> 서비스 기동 + 헬스체크 <br>
> ↓ <br>
> 성공 → 트래픽 유지 / 실패 → 롤백 + 알림 <br>

## 3-2. 단계별 처리

<br>

| 단계       | 설명                                       |
|------------|--------------------------------------------|
| 배포 전    | 현재 트래픽을 받지 않는 TG 확인(Green)              |
| 배포 중    | Green TG 인스턴스에 배포 및 가동         |
| 검증 단계  | ALB 타겟 그룹을 통한 헬스체크 성공 확인       |
| 전환/복구  | 성공 시 Listener 전환 / 실패 시 인스턴스 삭제 후 기존 Blue 유지          |

# 4. ⚙️ GitHub Actions 워크플로우 및 배포 스크립트

<br>

## 4-1. GitHub Actions - `cd.yml` 요약

<br>

CI(CI.yml)의 빌드 및 테스트 Job이 **성공했을 경우에만** CD가 실행되도록 workflow를 설정한다.

<br>

```yaml
name: CD Pipeline

on:
  workflow_run:
    workflows: ["CI Pipeline"]
    types:
      - completed

jobs:
  deploy:
    if: ${{ github.event.workflow_run.conclusion == 'success' }}
    runs-on: ubuntu-latest
    name: Upload and Deploy

    env:
      S3_BUCKET: ${{ secrets.S3_BUCKET }}
      CODEDEPLOY_APP: ${{ secrets.CODEDEPLOY_APP_NAME }}
      DEPLOYMENT_GROUP: ${{ secrets.CODEDEPLOY_DEPLOYMENT_GROUP }}
      BUNDLE_NAME: appspec_bundle.zip
      AWS_REGION: ap-northeast-2

    steps:
      - name: 📥 Checkout Repository
        uses: actions/checkout@v3

      - name: 📦 압축 생성 (배포 번들)
        run: |
          mkdir -p bundle/scripts
          cp appspec.yml bundle/
          cp -r scripts/ bundle/scripts/
          cp -r build/* bundle/  # 또는 frontend/, app.jar 등 프로젝트 구조에 따라 수정
          zip -r $BUNDLE_NAME bundle/

      - name: ☁️ S3 업로드
        uses: jakejarvis/s3-sync-action@master
        with:
          args: --acl private
        env:
          AWS_S3_BUCKET: ${{ env.S3_BUCKET }}
          AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
          AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          AWS_REGION: ${{ env.AWS_REGION }}
          SOURCE_DIR: ./
          DEST_DIR: code-deploy/${{ env.CODEDEPLOY_APP }}
        
      - name: 🚀 CodeDeploy 트리거 실행
        run: |
          aws deploy create-deployment \
            --application-name $CODEDEPLOY_APP \
            --deployment-group-name $DEPLOYMENT_GROUP \
            --s3-location bucket=$S3_BUCKET,key=code-deploy/${{ env.CODEDEPLOY_APP }}/$BUNDLE_NAME,bundleType=zip \
            --deployment-config-name CodeDeployDefault.AllAtOnce \
            --region $AWS_REGION
        env:
          AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
          AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}

```
## 4-2. Next.js + Nginx - `appspec.yml` 요약

<br>

```yaml
# appspec-next.yml
version: 0.0
os: linux
files:
  - source: /
    destination: /var/www/html
permissions:
  - object: /var/www/html
    owner: www-data
    group: www-data
    mode: 755
    type:
      - directory
hooks:
  AfterInstall:
    - location: scripts/restart_nginx.sh
      timeout: 30
      runas: root
  ValidateService:
    - location: scripts/validate_nginx.sh
      timeout: 30
      runas: root

```

## 4-3. Spring Boot - `appspec.yml` 요약

<br>

```yaml
# appspec-springboot.yml
version: 0.0
os: linux
files:
  - source: app.jar
    destination: /home/ubuntu/app
permissions:
  - object: /home/ubuntu/app
    owner: ubuntu
    group: ubuntu
    mode: 755
    type:
      - file
hooks:
  BeforeInstall:
    - location: scripts/stop_springboot.sh
      timeout: 30
      runas: ubuntu
  AfterInstall:
    - location: scripts/start_springboot.sh
      timeout: 30
      runas: ubuntu
  ValidateService:
    - location: scripts/validate_springboot.sh
      timeout: 30
      runas: ubuntu

```

## 4-4. FastAPI - `appspec.yml` 요약

<br>

```yaml
# appspec-fastapi.yml
version: 0.0
os: linux
files:
  - source: server.py
    destination: /home/ubuntu/ai
permissions:
  - object: /home/ubuntu/ai
    owner: ubuntu
    group: ubuntu
    mode: 755
    type:
      - file
hooks:
  BeforeInstall:
    - location: scripts/stop_fastapi.sh
      timeout: 30
      runas: ubuntu
  AfterInstall:
    - location: scripts/start_fastapi.sh
      timeout: 30
      runas: ubuntu
  ValidateService:
    - location: scripts/validate_fastapi.sh
      timeout: 30
      runas: ubuntu

```

# 5. Hook Scripts 예시

## 5-1. Next.js

```bash
# restart_nginx.sh
#!/bin/bash

echo "🔁 Nginx restarting..."
sudo systemctl restart nginx
```

```bash
# validate_nginx.sh
#!/bin/bash

echo "🔍 Nginx Healthcheck"
curl -f http://localhost || exit 1
```

## 5-2. Spring Boot
```bash
# start_springboot.sh
#!/bin/bash

echo "🚀 Starting Spring Boot..."
nohup java -jar /home/ubuntu/app/app.jar > /home/ubuntu/logs/app.log 2>&1 &
````

```bash
# stop_springboot.sh
#!/bin/bash

echo "🛑 Stopping Spring Boot..."
pkill -f 'java -jar' || true
````

```bash
# validate_springboot.sh
#!/bin/bash

echo "🔍 Validating Spring Boot..."
curl -f http://localhost:8080/healthcheck || exit 1
```

## 5-3. FastAPI
```bash
# start_fastapi.sh
#!/bin/bash

echo "🚀 Starting FastAPI..."
cd /home/ubuntu/ai
nohup gunicorn -w 2 -b 127.0.0.1:8000 server:app > /home/ubuntu/logs/ai.log 2>&1 &
```

```bash
# stop_fastapi.sh
#!/bin/bash

echo "🛑 Stopping FastAPI (gunicorn)..."
pkill -f 'gunicorn' || true
```

```bash
# validate_fastapi.sh
#!/bin/bash

echo "🔍 Validating FastAPI..."
curl -f http://localhost:8000/health || exit 1
```