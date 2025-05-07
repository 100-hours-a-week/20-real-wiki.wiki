# 목차
> - [🚀 1. 빅뱅 배포 계획 수립 및 분석](#1-빅뱅-배포-계획-수립-및-분석)
>   - [1.1. 빅뱅 배포 정의](#11-빅뱅-배포-정의)
>   - [1.2. 도입 배경 및 목적](#12-도입-배경-및-목적)
>   - [1.3. 빅뱅 방식의 장점](#13-빅뱅-방식의-장점)
>   - [1.4. 빅뱅 배포 시 리소스 구성](#14-빅뱅-배포-시-리소스-구성)
>   - [1.5. 현 배포 방식의 한계 및 분석](#15-현-배포-방식의-한계-및-분석)
> - [📐 2. 빅뱅 배포 아키텍처 다이어그램](#2-빅뱅-배포-아키텍처-다이어그램)
>   - [2.1. 구성 요소 설명](#21-구성-요소-설명)
> - [🍡 3. 빅뱅 배포 프로세스 설계](#3-빅뱅-배포-프로세스-설계)
>   - [3.1. 개요](#31-개요)
>   - [3.2. 배포 전략 요약](#32-배포-전략-요약)
>   - [3.3. 배포 정의](#33-배포-정의)
>   - [3.4. 배포 담당 역할 분담](#34-배포-담당-역할-분담)
>   - [3.5. 배포 시나리오 (전체 흐름)](#35-배포-시나리오-전체-흐름)
>   - [3.6. 수작업 배포 단계별 설명](#36-수작업-배포-단계별-설명)
>   - [3.7. 스크립트](#37-스크립트)
>   - [3.8. 수동 체크리스트](#38-수동-체크리스트)
> - [🛠️ 4. Terraform](#%EF%B8%8F4-Terraform)
>   - [4.1. Terraform 도입 배경](#41-Terraform-도입-배경)
>   - [4.2. 모듈화 전략](#42-모듈화-전략)
>   - [4.3. 디렉토리 구조](#43-디렉토리-구조)
>   - [4.4. 주요 모듈 기능 요약](#44-주요-모듈-기능-요약)

# 빅뱅 배포 설계

# 🚀 1. 빅뱅 배포 계획 수립 및 분석

## 1.1. 빅뱅 배포 정의

> **빅뱅 배포(Big Bang Deployment)**는 하나의 배포 이벤트를 통해 시스템의 모든 구성 요소를 **동시에 일괄 배포**하는 방식이다.
개별적으로 업데이트하거나 점진적으로 릴리즈하는 방식과 달리, 초기 단계에서는 전체 시스템을 한 번에 배포하여 MVP 수준의 서비스가 즉시 동작 가능하도록 한다.
> 

## 1.2. 도입 배경 및 목적

현재 프로젝트는 초기 사용자의 피드백 확보와 서비스 핵심 가치 제공을 위한 **MVP 단계의 서비스**로, 주요 기능이 완성된 직후 빠르게 전체 시스템을 사용자에게 공개할 필요가 있다.

이러한 상황에서, 다음과 같은 현실적 조건과 팀의 판단에 따라 **빅뱅 배포 전략**을 선택하게 되었다:

### ⏰  짧은 개발 일정과 빠른 피드백 루프의 필요성

일정 내 MVP를 출시하고 사용자 피드백을 기반으로 빠르게 개선해나가기 위해 단일 환경에서 단순한 방식으로 전체 기능을 한 번에 공개하는 배포 전략이 가장 현실적이었다.

### 💰 초기 비용 및 관리 부담 최소화

현재 프로젝트의 자금은 크게 제한되어 있다. 따라서, 전체 프로젝트 과정에서 효율적인 비용 관리로 서비스를 운영하는게 주요 과제로 제시된다. 초반부터 복잡한 배포 환경이나 고급 클라우드 서비스를 구성할 경우, 초기 비용 및 운영 부담이 크다. 따라서 초기 배포 단계에서는 관리 포인트가 적은 단일 인스턴스 환경에서 직접 관리하고 통제할 수 있는 구조가 적합했다.

### 🧠 서비스 가치 제공을 위한 최소 구성 확보

MVP 단계에서 사용자들에게 제공할 기능은 다음과 같다:

- 춘비서: 사용자와 대화하여 정보를 제공하는 AI 챗봇
- 공지 모아주기: 노션, 디스코드 등 외부 플랫봄에 등록된 공지들을 수집하고 요약하는 정보
- 뉴스: 디스코드 등록된 소통방의 내용을 수집하여 보여주는 정보

이 프로젝트의 핵심 가치는 **”카카오테크 부트캠프 인원들의 연결성 중심의 경험을 제공하는 것”**이다. 공지 리스트만 제공하거나 챗봇만 제공해서는 이 핵심 가치를 온전히 제공할 수 없다. 위의 기능들이 함께 존재해야만 사용자는 이 프로젝트에서 제공하는 핵심 가치를 느낄 수 있다.

또한, 가치 흐름이 명확해야 실효성 있는 피드백이 가능하다고 판단했다. 예를들어 챗봇으로 질문을 했지만, 관련 정보나 공지가 없으면 사용자는 실제 사용 흐름 기준의 문제 해결 경험이 안 되기 때문에 MVP로서의 기능 검증도, 피드백도 애매해진다.

> 위와 같은 이유들로 미루어 보아, 빠른 피드백 제공성, 비용 효율성 그리고 서비스 핵심 가치 제공성을 고려할 때, 점진적 배포나 자동화보다 수작업 중심의 빅뱅 배포 방식이 가장 현실적인 선택이었다.
> 

## 1.3. 빅뱅 방식의 장점

| 장점 | 설명 |
| --- | --- |
| 신속한 배포로 빠른 피드백 수용 가능 | 초기 MVP 상황에 맞춘 간단한 수작업으로 빠르게 배포 및 피드백 가능 |
| 기술 스택 단순화 | 컨테이너, CI/CD 설계 없이 바로 배포 가능 |
| 초기 비용 최소화 | 서버 수 최소화, 관리형 서비스 미사용으로 초기 비용 최소화 가능 |
| 단순하고 직관적인 운영 환경 | SFTP를 활용한 소스코드 업로드 방식, 콘솔 리소스 직접 확인 및 조작 가능 |
| 사용자들에게 핵심 가치 제공 가능 | 빅뱅 배포를 통해 사용자들에게 연결성 중심의 경험을 제공할 수 있음 |

## 1.4. 빅뱅 배포 시 리소스 구성

목차(1.2. 도입 배경 및 목적)에서 언급했듯, 효율적인 비용 관리로 서비스를 운영하는 것이 팀에서 주요 과제이다. 추가적으로, 서비스가 고도화되면서 현실성/장기운영성/확장성을 고려해야 한다. 따라서 본 프로젝트는 초기 MVP 릴리스를 위해 **GCP와 AWS를 혼합 사용하는 이원화 클라우드 전략**을 채택하였다.

### 1.4.1. GCP 리소스를 사용하는 이유

1. **목표**
    
    전체를 AWS로만 구성했을 때와 GCP + AWS 혼합 구성했을 때, 즉, AI 모델만 GCP로 옮겼을 때 실제 발생하는 **절감 비용**을 수치로 나타내 혼합 구성을 정당화해 GCP 리소스를 사용하는 이유를 제시하는 것이 목표다.
    
2. **AWS vs GCP GPU 인스턴스 단가 비교**
    
    
    | 클라우드 | 인스턴스 | 시간당 요금 (서울 리전) |
    | --- | --- | --- |
    | AWS | g4dn.xlarge | 약 $0.65/hour ≒ ₩923/hour |
    | GCP | n1-standard-4 + NVIDIA T4 | 약 $0.43/hour ≒ ₩611/hour |
    
    → 단순 비교만으로도 **1시간당 약 312원 절감**
    
    → 하루 8시간 실행 x 30일 = ₩74,880 차이
    
3. **시나리오별 월간 비용 비교 예시**
    - **[시나리오 A] 모든 구성 AWS 사용**
        
        
        | 항목 | 월간 비용 추청 (720시간 기준) |
        | --- | --- |
        | 프론트/백/DB (t3.medium) | ₩53,280 |
        | AI 서버 (g4dn.xlarge) | ₩664,560 |
        | 총합 | ₩718,840 |
    - **[시나리오 B] AI 서버만 GCP로 분리**
        
        
        | 항목 | 월간 비용 추청 (720시간 기준) |
        | --- | --- |
        | 프론트/백/DB (t3.medium) | ₩53,280 |
        | AI 서버 (g4dn.xlarge) | ₩439,920 |
        | 총합 | ₩493,200 |
    
    → 절감: ₩225,640
    

> GCP AI 인스턴스는 AWS AI 인스턴스 대비 약 31% 저렴하고, 추가적으로 크레딧이 소진되기 전까지는 AI 인스턴스를 완전 무상으로 사용할 수 있어, 현재 시점에서 비용 절감 측면에서 GCP 사용은 이상적인 선택이라 볼 수 있다.
> 

### 1.4.2. AWS 리소스를 사용하는 이유

1. **클라우드 주류 환경 대응**
    
    AWS는 현재 대부분의 기업 환경에서 실질적인 표준으로 사용되고 있으며, 장기적인 서비스 운영 및 인프라 마이그레이션에 대비해 AWS 기반의 리소스 운영을 확보하는 것이 필수적이다.
    
2. **GCP 크레딧 만료 이후를 대비한 이식성 확보**
    
    GCP 크레딧 소진 이후를 고려했을 때, 프론트엔드/백엔드/DB는 AWS에 배치함으로써, 향후 비용 구조가 안정화된 이후에도 별도의 마이그레이션 없이 운영을 지속할 수 있는 구조를 선택했다.
    
3. **역할 분리 & 장애 분산을 위한 이중 클라우드 구성 전략**
    
    모델 인퍼런스 트래픽이 급증하거나 GCP 리소스가 일시적으로 느려지더라고, AWS에 배포된 웹/백엔드 서비스에는 영향을 주지 않도록 클라우드 이원화 구조를 선택했다.
    

### 1.4.3. 리소스 구성 전략

| 역할 | 클라우드 | 리소스 | 세부 설명 |
| --- | --- | --- | --- |
| AI 모델 서빙 (FastAPI) | GCP | GCE | 고성능 연산(GPU 등)을 요하는 AI 모델 실행을 위해 GCP 인스턴스 사용 |
| 프론트엔드 (Next.js) | AWS | EC2 | EC2에서 SSR 지원 |
| 백엔드 (Spring Boot) | AWS | EC2 | EC2에서 `jar` 실행 |
| 데이터베이스 (MySQL) | AWS | EC2 | EC2에서 MySQL 설치 및 관리 |
| 정적 파일 서빙 | AWS | S3 | S3 버킷 + CloudFront 조합으로 정적 리소스 (이미지, JS/CSS) 전달 속도 향상 |
| 사용자 도메인 관리 | AWS | Route 53 | Route 53을 통해 도메인 네임 서비스 구성, CloudFront 및 EC2와 연동 |
| 트래픽 분산 | AWS | ALB | ALB를 통해 EC2 인스턴스에 대한 요청을 분산 |
| HTTPS 지원 | AWS | ACM + CloudFront | ACM과 CloudFront를 연계하여 HTTPS 인증서 적용 |
| 로그 파일 저장 | AWS | S3 | EC2 내부의 로그들을 관리하는 버킷 생성 |

## 1.5. 현 배포 방식의 한계 및 분석

| 한계 | 설명 |
| --- | --- |
| 인적 오류 가능성 | 빌드/업로드/실행 과정 중 하나라도 실수 시 전체 서비스 오류 |
| 환경변수 관리의 어려움 | 수동으로 `.env` 등의 파일을 다루면 실수로 민감 정보 유출 가능성 존재 |
| 모니터링 부족 | 로그 수집 및 알림 체계 부재 → 장애 인지 지연 |
| 무중단 배포 불가 | 새 버전 반영 시, 기존 프로세스를 반드시 중단해야 함 → 다운 타임 발생 |
| 보안 취약 | 기본적인 보안 조치는 수행했으나, 고도화된 보안 체계의 부재 |
| 지속적인 운영 부담 | 같은 작업을 반복해야 하므로 장기적으로 비효율적 |
| 확장성 제약 | 이후 트래픽 증가, 멀티 인스턴스 운영이 어려움 |

수작업 기반의 빅뱅 배포 방식은 단순하고 비용 효율적이지만, 아래와 같은 정량적/구체적 리스크를 수반한다:

- 🔁 **배포 시간**: 전체 배포 프로세스 (프론트/백엔드 업로드 및 실행 포함)는 최소 20분 이상 소요 예상
- ⏱️ **다운타임**: 백엔드 jar 교체 시점에 평균 **1~2분의 서비스 중단**이 발생 예상
- 🧍 **운영 인력 의존도**: 담당자의 실수로 jar 파일이 잘못 올라가거나 실행 실패 시, **롤백에만 5~10분 이상 소요 예상**
- 📈 **트래픽 대응 어려움**: 현재는 단일 인스턴스 구조로 되어 있어, 동시접속자가 일정 수준(예: 50명 이상) 넘어갈 경우 병목 발생 가능성이 존재
- 📄 **환경 변수 관리**: 수동으로 환경 설정 파일들을 수정/업로드해야 하며, 잘못된 key-value 조합으로 인해 **배포 실패 가능성** 존재
- ⚠️ **보안 취약**: 현재 배포는 최소 보안 조치로 SSH 접근 제한, S3 공개 접근 차단 및 HTTPS 인증서 적용 등을 설정했지만, 이는 장기적으로 봤을 때 불안정해 IAM, WAF, 모니터링 솔루션 등의 도입이 필요

이러한 요소들은 향후 서비스 고도화 또는 실사용자 증가 시, 반드시 자동화 및 멀티 환경 대응으로의 전환이 필요한 이유가 된다.

# 📐 2. 빅뱅 배포 아키텍처 다이어그램

![ktb final-BigBang 아키텍처 다이어그램 ](https://github.com/user-attachments/assets/0a5072bf-9be0-4598-9d71-ff59d4121726)

## 2.1. 구성 요소 설명

### 2.1.1. AWS Cloud

1. **Route 53**
    - 사용자 도메인을 구매하고, Route 53에서 DNS 설정
    - Domain Name: `kakaotech.com`
    - CloudFront 및 ALB에 대해 CNAME 레코드 연결
    - SLA 보장된 글로벌 DNS 서비스로, 안정적인 도메인 해석 제공
2. **CloudFront**
    - S3 버킷을 오리진으로 사용해 정적 리소스(이미지, JS/CSS)를 빠르게 서빙
    - 다운 타임 발생 시, S3에서 에러 페이지 서빙
    - HTTPS 통신 가능 (ACM 인증서 연동), EC2 서버의 부하 감소
    - 글로벌 캐시 기능으로 사용자의 위치에 따라 응답 속도 향상
    - ALB와 S3(Static files Bucket) 오리진 라우팅 정책 생성
    - 즉시 S3 파일 업데이트 반영을 위해 캐시 무효화 작업 수행
3. **ACM**
    - 적용 도메인: `kakaotech.com`, `*.kakaotech.com`
    - 검증 방식: DNS 기반 CNAMD 검증 → Route 53을 통해 자동 검증
    - 활용 서비스: CloudFront, ALB
    - 암호화 방식:
        - 공개 키 알고리즘: `RSA 2048`
        - 서명 알고리즘: `SHA-256 with RSA`
    - 유효 기간: 2025-05-01 ~ 2026-06-01
4. **VPC**
    - VPC CIRD Block: `10.0.0.0/16`
    - 하나의 퍼블릿 서브넷으로 구성: `10.0.1.0/24`
    - 리전: `ap-northeast-2a`
    - 서브넷과 연결되어 있는 라우트 테이블과 인터넷 게이트웨이를 생성하고 둘을 연결
5. **Security Group**
    - 인바운드 규칙
        
        
        | 유형 | 프로토콜 | 포트 | 소스 | 설명 |
        | --- | --- | --- | --- | --- |
        | SSH | TCP | 22 | `0.0.0.0/32` (미정) | 관리자의 고정 IP로부터 SSH 접속 허용 *(보안성 확보)* |
        | HTTP | TCP | 80 | `0.0.0.0/0` | 전 세계에서 HTTP 요청 수신 허용 *(웹 서버 접속 허용)* |
        | ICMP | ICMP | 전체 | GCE 고정 IP | GCP 측 모니터링 또는 핑 테스트를 위한 일시 허용 |
        
        > ⚠️ SSH 접속은 특정 IP에만 허용하여 보안 위험 최소화, ICMP는 특정 상황(예: 트러블 슈팅 중 GCP에서 핑 확인)에서만 임시적으로 허용됨
        > 
    - 아웃바운드 규칙
        
        
        | 유형 | 프로토콜 | 포트 | 대상 | 설명 |
        | --- | --- | --- | --- | --- |
        | 모든 트래픽 | 전체 | 전체 | `0.0.0.0/0` | EC2 인스턴스에서 외부 인터넷으로 모든 트래픽 허용 |
        
        > 기본 설정으로 모든 outbound를 허용하고 있으나, 필요에 따라 제한적으로 구성 가능
        > 
6. **EC2 인스턴스 (All-in-one)**
    - Frontend + Backend + DB가 하나의 EC2 인스턴스에 통합되어 실행
    - 초기 비용 절감 및 간단한 운영을 위해 단일 인스턴스로 구성 (t3.medium)
    - 실행 서비스
        - Next.js: 프론트엔드 서버 (SSR 지원)
        - Spring Boot: 백엔드 API 서버
        - MySQL: RDBMS
    - EC2 설정 정보
        
        
        - OS 및 런타임 환경
            
            
            | 구성 요소 | 버전 |
            | --- | --- |
            | OS | Ubuntu 22.04 LTS |
            | Node.js | 20.x (NodeSource) |
            | npm | 11.3.0 |
            | Java | OpenJDK 21 (Temurin) |
            | MySQL | 8.0 |
            | Nginx | 최신 apt 패키지 |
            | Process Manager | pm2 |
            | 패키지 매니저 | pnpm (npm 기반) |
        - 애플리케이션 배치 경로 (AMI 생성 시점에는 생성되지 않음)
            
            
            | 요소 | 경로 |
            | --- | --- |
            | 프론트엔드 | `/builds/frontend` |
            | 백엔드 | `/builds/backend` |
            | 환경 설정 | `/etc/nginx/conf.d/app.conf` |
            | 백업 | `/backup` |
            | 로그 | `/logs` |
        
        - 사전 설치 패키지 및 설정 목록
            1. **Java 21 (OpenJDK)** 설치 및 확인
            2. **MySQL 8.0** APT 저장소 등록 및 서버 설치
                1. DB: `choon_assistant`
                2. 사용자: `'SECRETS'@'%'`, 패스워드: `SECRETS`
                3. 외부 접속 허용 및 권한 부여
            3. **Node.js 20.x + npm 11.3.0 + pnpm + pm2** 설치
            4. **Nginx 설치 및 리버스 프록시 설정**
                1. `/etc/nginx/conf.d/app.conf`:
                    1. `/` → Next.js (port 3000)
                    2. `/healthz` → FE 헬스체크 엔드포인트
                    3. `/api/` → Spring Boot (port 8080)
                    4. `/api/healthz` → BE 헬스체크 엔드포인트
            5. **서비스 자동 실행 설정**
                1. `nginx`: `systemctl enable && restart`
                2. `mysql`: `sudo mysql.server start`
        - AMI 설정 스크립트: [페이지 링크]
7. **Log files Bucket (S3)**
    - EC2 인스턴스에서 발생하는 로그를 중앙에서 수집
    - 로그를 EC2 내에 저장하지 않고, 추후 분석/백업이 용이하게 처리
8. **Static files Bucket (S3)**
    - 정적 리소스를 저장할 뿐 아니라, CloudFront 오리진으로 활용
    - 버킷 정책을 통해 공용 읽기 권한 부여
9. **Application Load Balancer**
    - EC2 인스턴스가 단일이긴 하나, 추후 Auto Scaling 대비 및 HTTPS 인증을 위해 도입
    - HTTP/HTTPS 트래픽을 EC2로 라우팅, Target Group 설정 필요
    - CloudFront → ALB → EC2 흐름으로 구성, CloudFront 오리진으로 활용

### 2.1.2. Google Cloud Platform

1. **VPC (10.178.0.0/20)**
    - AWS와는 직접적으로 연결되어 있지 않고, 인터넷을 통해 통신
    - 방화벽 규칙에 AWS EC2의 퍼블릭 IP만을 허용
    - AI 서버의 포트만을 허용
2. **Compute Engine (AI Model API)**
    - FastAPI 기반의 AI 모델 서빙
    - AWS EC2 인스턴스의 백엔드(Spring Boot)에서 이 서버와 통신
    - GPU 인스턴스 (n1-standard-4 + T4)
    - 인스턴스에 외부 IP 활성화 (정적 IP 주소 할당)

# 🍡 3. 빅뱅 배포 프로세스 설계

## 3.1. 개요

본 문서는 팀 프로젝트의 MVP 버전을 클라우드 환경에 **스크립트 기반 수작업 배포**하는 전체 절차를 설명한다.

AI 모델은 GCP 인스턴스에, 프론트엔드 및 백엔드는 AWS EC2에 배포되며, 배포는 **SFTP를 통해 업로드된 파일을 기준으로 배포 스크립트**로 실행된다.

또한, CI/CD, Docker, Cloud SQL 등 자동화 및 관리형 서비스를 사용하지 않고, **직접 빌드 → 파일 업로드 → 스크립트 실행**을 통해 서비스를 일괄 배포한다.

## 3.2. 배포 전략 요약

| 항목 | 내용 |
| --- | --- |
| 배포 방식 | 스크립트 기반 빅뱅 수작업 배포 |
| 배포 환경 | GCP (GCE - GPU 모델), AWS (EC2 - FE/BE/DB) |
| 배포 대상 | 프론트엔드 (Next.js), 백엔드 (Spring Boot), DB (MySQL), AI 모델 (FastAPI) |
| 업로드 방식 | SFTP (로컬 빌드 → EC2, GCE) |
| 실행 방식 | EC2 및 GCE 내 스크립트 실행 (`deploy_ec2.sh`, `deploy_gce.sh`) |
| 다운타임 | - 정적 파일 교체 시 발생 (약 20초) - `jar` 교체 및 프로세스 재시작 시점 발생 (약 1분 30초) - gunicorn 재시작 시점 발생 (약 5분) |
| 롤백 전략 | 신규 버전 배포 이 후, 헬스체크 진행 → 문제 발생 시 롤백 진행 |
| 정적 리소스 배포 | 정적 리소스는 S3에 업로드되며, CloudFront를 통해 서빙 |
| 도메인 및 HTTPS 구성 | Route 53에서 도메인을 구매하고, CloudFront 및 ALB에 연결해 HTTPS 인증 구성 |

## 3.3. 배포 정의

| 항목 | 내용 |
| --- | --- |
| 인프라 구성 | Google Compute Engine 기반 인스턴스, AWS EC2 인스턴스, AWS S3, AWS VPC |
| 프론트엔드 배포 | 로컬에서 빌드 → SFTP로 AWS EC2에 업로드 |
| 백엔드 배포 | 로컬 빌드 → `jar` 파일을 SFTP로 EC2에 업로드  → 프로세스 백그라운드 실행 |
| AI모델 배포 | `server.py` 파일 SFTP로 GCE에 업로드 → 프로세스 백그라운드 실행 |
| 데이터베이스 구성 | 인스턴스 내부에 직접 MySQL 설치 및 초기화 수행 |
| 배포 흐름 | `코드 빌드 -> 업로드 -> EC2 인스턴스 접속 -> 수동 실행`의 반복 |

## 3.4. 배포 담당 역할 분담

| 역할 | 담당자 | 주요 업무 |
| --- | --- | --- |
| 배포 총괄 | 클라우드 담당자 | 전체 스크립트 실행, 배포 스케줄 조율, 배포 점검 체크, 최종 승인 |
| 프론트 배포자 | 프론트엔드 개발자 | 프론트 빌드 → 클라우드 환경에 업로드 |
| 백엔드 배포자 | 백엔드 개발자 | jar 빌드 → 클라우드 환경에 업로드 |
| AI 모델 배포자 | AI 개발자 | 클라우드 환경에 업로드 |
| 테스트 | 전원 | 배포 후 기능 Smoke Test 수행 |

## 3.5. 배포 시나리오 (전체 흐름)

```
[1] 인스턴스 환경 설정 스크립트 실행
	[1-1] 의존성 설치
	[1-2] MySQL 설치 및 설정
	[1-3] 로그 및 백업 디렉토리 생성
[2] 프론트 및 백엔드에서 로컬 빌드 수행
[3] 프론트엔드 정적 파일 배포
	[3-1] 프론트 빌드 결과물 중 정적 리소스(js, img 등)를 S3 Bucket에 업로드
	[3-2] CloudFront 캐시 무효화 요청 수행
	[3-3] 사용자 요쳥은 CloudFront -> S3 버킷으로 전달되어 빠른 정적 리소스 응답 제공
[4] SFTP를 통해 EC2 서버에 빌드 산출물 업로드
	[4-1] 백엔드: app.jar -> ~/builds/backend/app.jar
	[4-2] 프론트엔드: build/ -> ~/builds/frontend/
	[4-3] AI 모델: server.py -> ~/builds/server.py
[5] EC2에서 배포 스크립트(deploy.sh) 수동 실행
[6] 기존 프로세스 종료 -> 백업 수행 -> 신규 파일 복사 및 실행
[7] 10초 후 헬스체크 수행 -> 실패 시 자동 롤백
[8] 헬스체크 통과 시 성공 메시지 출력
[9] 수동 체크리스트 기반 점검
[10] 수동 Smoke Test 수행 -> 배포 완료 보고
[11] 새 버전 릴리스 시 [2]로 돌아가 다시 시나리오 시작
```

## 3.6. 수작업 배포 단계별 설명

| 단계 | 설명 | 수행자 | 사용 도구 | 예상 소요 | 다운타임 여부 |
| --- | --- | --- | --- | --- | --- |
| 1 | EC2 및 GCE 환경 설정 스크립트 실행 | 클라우드 | EC2 Console, GCP Console, `bash setup.sh` | 1분 | ❌ |
| 2 | 프론트 빌드 (`npm run build`) | 프론트(로컬) | Node.js | 3분 | ❌ |
| 3 | 백엔드 `jar` 빌드 (`./gradlew build`) | 백엔드(로컬) | Gradle | 3분 | ❌ |
| 4 | CloudFront 정적 리소스 배포 | 프론트 | AWS S3 | 1분 | ❌ |
| 5 | SFTP 업로드 | 프론트/백(로컬) | FileZilla, curl 등 | 2~5분 | ❌ |
| 6 | EC2 및 GCE 접속 | 클라우드 | EC2 Console, GCP Console | 5분 | ✅ |
| 7 | 자동 백업 및 신규 복사 스크립트 실행 | 스크립트 | `bash deploy_ec2.sh`, `bash deploy_gce.sh` | 5분 | ✅ |
| 8 | 프론트 및 백엔드 실행 (`java -jar`) | 스크립트 | nohup | 자동 | ✅ |
| 9 | AI 서버 실행 (`gunicorn`) | 스크립트 | gunicorn | 자동 | ❌ |
| 10 | 헬스체크 및 조건부 롤백 | 스크립트 | curl | 10초 + (조건부 30초) | 조건부(헬스체크 실패 시) |
| 11 | 수동 테스트 및 보고 | 전원 | 브라우저, Postman | 5분 | ❌ |

## 3.7. 스크립트

### 3.7.1. EC2 환경 설정 스크립트(`setup_ec2.sh`)

```bash
#!/bin/bash

# - openjdk-21-jdk: Spring Boot 앱 실행을 위해 필요
# - mysql-server: 데이터베이스 설치
# - curl, unzip, git: 빌드, 테스트, 외부 요청 및 버전 관리

echo "🔧 시스템 의존성 설치 중..."
sudo apt update -y
sudo apt install -y openjdk-21-jdk mysql-server curl unzip git

echo "📦 Node.js 환경 구성 중..."   # ✅ Node.js & npm 설치 (프론트 빌드용)
curl -fsSL https://deb.nodesource.com/setup_23.x | sudo -E bash -
sudo apt-get install -y nodejs
node -v
npm -v
npm install pnpm

echo "🗃 MySQL 설정 시작..."   # ✅ MySQL 설정

sudo systemctl start mysql
sudo systemctl enable mysql

echo "🔐 MySQL 보안 설정"   # 보안을 위한 초기 설정 (비밀번호 설정은 사용자가 직접 입력)
sudo mysql_secure_installation

echo "📁 테스트 DB 및 계정 생성"   # 테스트용 기본 사용자 생성 (예시 이후 수정 필요)
sudo mysql -u root -p <<EOF
CREATE DATABASE IF NOT EXISTS myappdb;
CREATE USER IF NOT EXISTS 'myuser'@'localhost' IDENTIFIED BY 'mypassword';
GRANT ALL PRIVILEGES ON myappdb.* TO 'myuser'@'localhost';
FLUSH PRIVILEGES;
EOF

echo "📁 디렉토리 구조 생성"   # ✅ 로그 및 백업 디렉토리 생성
mkdir -p ~/logs
mkdir -p ~/backup
mkdir -p ~/app
mkdir -p ~/builds/frontend ~/builds/backend
```

### 3.7.2. GCP 환경 설정 스크립트(`setup_gce.sh`)

```bash
#!/bin/bash

# - python3, pip: FastAPI 실행에 필요
# - gunicorn: FastAPI 서버 실행용 WSGI 서버
# - curl, unzip, git: 외부 요청 및 배포 연동

echo "🔧 시스템 의존성 설치 중... (GCP)"
sudo apt update -y
sudo apt install -y python3 python3-pip curl unzip git

echo "📦 FastAPI 서버 패키지 설치"   # ✅ Python 패키지 설치 (FastAPI, Gunicorn)
pip3 install fastapi gunicorn uvicorn

echo "📁 디렉토리 구조 생성"   # ✅ 디렉토리 구조 생성
mkdir -p ~/logs
mkdir -p ~/backup
mkdir -p ~/app/ai
mkdir -p ~/build
```

### 3.7.3. EC2 백업 및 실행 스크립트(`deploy_ec2.sh`)

```bash
#!/bin/bash

echo "🛠 기존 프로세스 종료"   # 기존 실행중인 애플리케이션 프로세스 강제 종료
pkill -f 'java -jar' || true
sudo pm2 delete 0

echo "📦 백업 수행"   # 업데이트 실패 시, 롤백을 위한 이전 버전 저장
cp ~/app/app.jar ~/backup/app_rollback.jar
cp ~/home/ubuntu/app/netx-app ~/backup/next-app

sudo sh ./home/ubuntu/app/scripts/spring.sh   # 애플리케이션 백그라운드 실행
sudo sh ./home/ubuntu/app/scripts/next.sh
```

### 3.7.4. GCE 백업 및 실행 스크립트(`deploy_gce.sh`)

```bash
#!/bin/bash

echo "🛠 기존 프로세스 종료"   # 기존 실행중인 애플리케이션 프로세스 강제 종료
pkill -f 'gunicorn' || true

echo "📦 백업 수행"   # 업데이트 실패 시, 롤백을 위한 이전 버전 저장
cp ~/app/ai/server.py ~/backup/server_rollback.py

nohup gunicorn -w 2 -b 127.0.0.1:8000 server:app > ~/logs/ai.log 2>&1 &   # 애플리케이션 백그라운드 실행
```

### 3.7.5. EC2 헬스체크 및 롤백 스크립트(`healthcheck_rollback_ec2.sh`)

```bash
#!/bin/bash

echo "🔍 헬스체크 수행 중..."   #업데이트 성공 여부를 확인하기 위한 헬스체크 진행
sleep 10
HEALTH=$(curl -s -o /dev/null -w "%{http_code}" http://localhost:8080/healthcheck)

if [ "$HEALTH" != "200" ]; then   #헬스체크 실패시 롤백 로직 실행
  echo "❌ 헬스체크 실패. 롤백 시작"

  echo "🔁 백엔드 롤백"
  pkill -f 'java -jar'
  cp ~/backup/app_rollback.jar ~/app/app.jar
  nohup java -jar ~/app/app.jar > ~/logs/app_rollback.log 2>&1 &

  echo "🔁 프론트엔드 롤백"
  rm -rf /var/www/html/*
  cp -r ~/backup/frontend/* /var/www/html/

  exit 1
fi

echo "✅ 배포 및 헬스체크 성공"
```

### 3.7.6. GCE 헬스체크 및 롤백 스크립트(`healthcheck_rollback_gce.sh`)

```bash
#!/bin/bash

echo "🔍 헬스체크 수행 중..."   #업데이트 성공 여부를 확인하기 위한 헬스체크 진행
sleep 10
HEALTH=$(curl -s -o /dev/null -w "%{http_code}" http://localhost:8000/healthcheck)

if [ "$HEALTH" != "200" ]; then   #헬스체크 실패시 롤백 로직 실행
  echo "❌ 헬스체크 실패. 롤백 시작"

	echo "🔁 FastAPI 롤백"
  pkill -f 'gunicorn'
  cp ~/backup/server_rollback.py ~/app/ai/server.py
  nohup gunicorn -w 2 -b 127.0.0.1:8000 server:app > ~/logs/ai_rollback.log 2>&1 &

  exit 1
fi

echo "✅ 배포 및 헬스체크 성공"
```
### 3.7.7. Spring Boot 배포 스크립트(`spring.sh`)
```bash
#!/bin/bash
git pull
git submodule update --init --recursive
rm -rf src/main/resources/application.properties
mv 20-real-be-properties/application.properties src/main/resources

sudo chmod +x gradlew
./gradlew clean build -x test

JAR_PATH=$(ls -t build/libs/*.jar | head -n 1)
LOG_FILE="/home/ubuntu/spring.log"

echo "Starting Spring Boot app..."

nohup java -jar "$JAR_PATH" > "$LOG_FILE" 2>&1 &

echo "Spring Boot started in background. Log: $LOG_FILE"
```

### 3.7.8 Next.js 배포 스크립트(next.sh)
```bash
#!/bin/bash

git pull
git submodule update --init --recursive
rm -rf .env.production
mv 20-real-fe-env/.env.production ..

APP_NAME="next-app"
APP_DIR="/home/ubuntu/next-app"

cd "$APP_DIR" || exit 1

echo "Installing dependencies..."
pnpm install

echo "Killing existing PM2 process if exists..."
pm2 delete "$APP_NAME" 2>/dev/null

echo "Starting development server with PM2..."
pm2 start "pnpm dev" --name "$APP_NAME"

pm2 save
pm2 list
```

## 3.8. 수동 체크리스트

| 항목 | 상태 | 확인자 | 확인 일시 |
| --- | --- | --- | --- |
| 인스턴스 환경 설정 성공 | ☐ |  |  |
| SFTP로 파일 업로드 완료 | ☐ |  |  |
| `deploy.sh` 파일 실행 (`deploy_ec2.sh`, `deploy_gce.sh`) | ☐ |  |  |
| 기존 프로세스 정상 종료 확인 | ☐ |  |  |
| 백업 파일 생성 여부 확인 | ☐ |  |  |
| 신규 빌드 파일 정상 실행 여부 | ☐ |  |  |
| 헬스체크 응답 200 확인 | ☐ |  |  |
| 로그 확인 (`tail -f log.txt`) | ☐ |  |  |
| 프론트 UI 정상 동작 | ☐ |  |  |
| 백엔드 API 정상 동작 | ☐ |  |  |
| AI 모델 응답 확인 | ☐ |  |  |
| 최종 배포 완료 보고 | ☐ |  |  |

# 🛠️ 4. Terraform

#### 🔗 Repository Link: [20-real-cloud](https://github.com/100-hours-a-week/20-real-cloud)

## 4.1. Terraform 도입 배경

춘비서 프로젝트는 초기 MVP 배포 시에 **수작업 중심의 빅뱅 배포** 전략을 채택했지만, 클라우드 인프라 구성 자체는 반복성과 정확성이 요구되는 작업이다. 또한, 팀원이 3명인 만큼 분업 적절히 분배하는 것도 중요하다. 이에 따라 인프라 리소스는 수동이 아닌 코드로 선언하는 방식인 Terraform 기반의 IaC(Infrastructure as Code) 전략을 채택했다.

Terraform 도입을 통해 다음과 같은 이점을 기대할 수 있다.

| 목적 | 설명 |
| --- | --- |
| **반복 가능성 확보** | 동일한 환경을 누구나 정확하게 재현 가능하게 함 |
| **가시성 향상** | 모든 리소스 정의가 코드로 명확하게 드러나 추적/검토가 쉬움 |
| **협업 효율성 증가** | Git 기반 협업이 가능하며 변경 이력을 관리할 수 있음 |
| **테스트 및 확장 용이성** | 변경 전 시뮬레이션(`plan`)을 통해 리스크를 사전에 확인 가능 |
| **장기적인 확장 대비** | 향후 CI/CD 또는 멀티 환경(dev/prod) 구성 시 자연스럽게 전환 가능 |

## 4.2. 모듈화 전략

Terraform에서는 모듈화가 핵심이다. 본 프로젝트에서는 다음과 같은 이유로 **모듈화 전략**을 적용했다.

| 이유 | 설명 |
| --- | --- |
| **재사용성 확보** | EC2, VPC, 보안 그룹 등의 모듈은 환경(dev/prod)에 따라 재사용 가능 |
| **환경별 구성 분리** | envs/mvp, dev, prod 디렉토리로 분리하여 변수만 바꿔 적용 |
| **유지보수성 향상** | 특정 리소스의 수정이 전체 코드에 영향을 주지 않음 |
| **공통 태그 관리** | 프로젝트명, 버전, 담당자 등 공통 태그를 모듈에 자동 전달 |

## 4.3. 디렉토리 구조

```hcl
/ (root)
├── .github/          # GitHub Actions 워크플로우, ISSUE 템플릿 등 관리 예정
├── README.md         # 레포지토리 소개 및 협업 가이드
├── scripts/          # 배포 자동화 스크립트 모음
│   ├── v1/           # 초기 버전 (MVP 배포용), 구조 확정
│   ├── v2/           # 구조 확정 전
│   ├── v3/           # 구조 확정 전
│   ├── v4/           # 구조 확정 전
├── terraform/
│   ├── v1/           # 초기 버전 (MVP 배포용), 구조 확정
│   │   ├── modules/
│   │   │   ├── network/   # VPC, Subnet, Route Table 등
│   │   │   │   ├── main.tf
│   │   │   │   ├── variables.tf
│   │   │   │   ├── outputs.tf
│   │   │   │   ├── locals.tf
│   │   │   ├── compute/   # EC2, AutoScaling Group 등
│   │   │   │   ├── main.tf
│   │   │   │   ├── variables.tf
│   │   │   │   ├── outputs.tf
│   │   │   │   ├── locals.tf
│   │   │   ├── security/  # Security Group 등
│   │   │   │   ├── main.tf
│   │   │   │   ├── variables.tf
│   │   │   │   ├── outputs.tf
│   │   │   │   ├── locals.tf
│   │   │   ├── storage/ # S3 등
│   │   │   │   ├── main.tf
│   │   │   │   ├── variables.tf
│   │   │   │   ├── outputs.tf
│   │   │   │   ├── locals.tf
│   │   ├── envs/
│   │   │   ├── mvp/
│   │   │   │   ├── main.tf
│   │   │   │   ├── variables.tf
│   │   │   │   ├── outputs.tf
│   │   │   │   ├── locals.tf
│   │   │   │   └── terraform.tfvars
│   │   ├── backend/
│   │   │   ├── main.tf
│   │   │   ├── outputs.tf
│   │   ├── provider.tf
│   │   ├── versions.tf
│   │   └── README.md # 버전별 가이드 (필요 시)
│   ├── v2/           # 구조 개선 또는 확장 예정
│   ├── v3/           # 신규 기능 추가 및 개선 예정
│   ├── v4/           # 대규모 리팩토링 및 확장 예정
```

## 4.4. 주요 모듈 기능 요약

| 모듈 | 기능 |
| --- | --- |
| `network` | VPC, Subnet, IGW, Route Table 구성 |
| `compute` | EC2 인스턴스 정의, AMI 및 user_data 적용 |
| `security` | 보안 그룹 규칙 관리 (SSH, HTTP, Custom) |
| `storage` | 정적 파일용 S3, 로그용 S3 구성 |
| `outputs` | 외부 참조를 위한 리소스 ID 출력 (e.g., EC2 ID, VPC ID) |

### 4.4.1. 주요 코드 예시

```hcl
# /terraform/v1/modules/network/main.tf

# VPC
resource "aws_vpc" "this" {
  cidr_block = var.vpc_cidr_block

  tags = merge(
    local.default_tags,
    {
      Name = "${var.name_prefix}-${var.common_tags.Environment}-vpc"
    }
  )
}

# Public Subnet
resource "aws_subnet" "this" {
  vpc_id            = aws_vpc.this.id
  cidr_block        = var.public_subnet_cidr_block
  availability_zone = var.availability_zone

  tags = merge(
    local.default_tags,
    {
      Name = "${var.name_prefix}-${var.common_tags.Environment}-public-subnet"
    }
  )
}

# Internet Gateway
resource "aws_internet_gateway" "this" {
  vpc_id = aws_vpc.this.id

  tags = merge(
    local.default_tags,
    {
      Name = "${var.name_prefix}-${var.common_tags.Environment}-internet-gateway"
    }
  )
}

# Route Table
resource "aws_route_table" "this" {
  vpc_id = aws_vpc.this.id

  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.this.id
  }

  tags = merge(
    local.default_tags,
    {
      Name = "${var.name_prefix}-${var.common_tags.Environment}-route-table"
    }
  )
}

# Subnet에 Route Table 연결
resource "aws_route_table_association" "this" {
  subnet_id      = aws_subnet.this.id
  route_table_id = aws_route_table.this.id
}
```

---

```hcl
# /terraform/v1/envs/mvp/main.tf

# network 관련 코드
module "network" {
  source = "../../modules/network"

  vpc_cidr_block           = var.vpc_cidr_block
  public_subnet_cidr_block = var.public_subnet_cidr_block
  availability_zone        = var.availability_zone
  gcp_cidr_block           = var.gcp_cidr_block

  common_tags = local.common_tags
  name_prefix = local.name_prefix
}

module "security" {
  source = "../../modules/security"
  
  vpc_id = module.network.vpc_id

  ingress_rules = var.ingress_rules
  egress_rules  = var.egress_rules

  common_tags = local.common_tags
  name_prefix = local.name_prefix
}
```