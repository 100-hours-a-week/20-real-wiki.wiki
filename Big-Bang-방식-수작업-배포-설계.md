# 빅뱅 배포 설계

# 1. 빅뱅 배포 계획 수립 및 분석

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
| 단순하고 직관적인 운영 환경 | FTP를 활용한 소스코드 업로드 방식, 콘솔 리소스 직접 확인 및 조작 가능 |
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

| 역할 | 사용 클라우드 | 세부 설명 |
| --- | --- | --- |
| AI 모델 서빙 (FastAPI) | GCP | 고성능 연산(GPU 등)을 요하는 AI 모델 실행을 위해 GCP 인스턴스 사용 |
| 프론트엔드 (Next.js) | AWS | EC2에서 SSR 지원 |
| 백엔드 (Spring Boot) | AWS | EC2에서 jar 실행 |
| 데이터베이스 (MySQL) | AWS | EC2에서 MySQL 설치 및 관리 |
| 정적 파일 서빙 | AWS | S3 버킷 + CloudFront 조합으로 정적 리소스 (이미지, JS/CSS) 전달 속도 향상 |
| 사용자 도메인 관리 | AWS | Route 53을 통해 도메인 네임 서비스 구성, CloudFront 및 EC2와 연동 |
| 트래픽 분산 및 HTTPS 지원 | AWS | ALB를 통해 EC2 인스턴스에 대한 요청을 분산하고, CloudFront와 연계하여 HTTPS 인증서 적용 |

## 1.5. 현 배포 방식의 한계 및 분석

| 한계 | 설명 |
| --- | --- |
| 인적 오류 가능성 | 빌드/업로드/실행 과정 중 하나라도 실수 시 전체 서비스 오류 |
| 환경변수 관리의 어려움 | 수동으로 `.env`를 다루면 실수로 민감 정보 유출 가능성 존재 |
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
- 📄 **환경 변수 관리**: 수동으로 `.env` 파일을 수정/업로드해야 하며, 잘못된 key-value 조합으로 인해 **배포 실패 가능성** 존재
- ⚠️ **보안 취약**: 현재 배포는 최소 보안 조치로 SSH 접근 제한, S3 공개 접근 차단 및 HTTPS 인증서 적용 등을 설정했지만, 이는 장기적으로 봤을 때 불안정해 IAM, WAF, 모니터링 솔루션 등의 도입이 필요

이러한 요소들은 향후 서비스 고도화 또는 실사용자 증가 시, 반드시 자동화 및 멀티 환경 대응으로의 전환이 필요한 이유가 된다.

# 2. 빅뱅 배포 아키텍처 다이어그램

![ktb_final-BigBang_아키텍처_다이어그램](https://github.com/user-attachments/assets/d7b8c94d-ac80-46fc-8692-e00152c05b7c)

## 2.1. 구성 요소 설명

### 2.1.1. AWS Cloud

1. **Route 53**
    - 사용자 도메인을 구매하고, Route 53에서 DNS 설정
    - CloudFront 및 ALB에 대해 CNAME 레코드 연결
    - SLA 보장된 글로벌 DNS 서비스로, 안정적인 도메인 해석 제공
2. **CloudFront**
    - S3 버킷을 오리진으로 사용해 정적 리소스(이미지, JS/CSS)를 빠르게 서빙
    - HTTPS 통신 가능 (ACM 인증서 연동), EC2 서버의 부하 감소
    - 글로벌 캐시 기능으로 사용자의 위치에 따라 응답 속도 향상
    - ALB와 S3(Static files Bucket) 오리진 라우팅 정책 생성
    - 즉시 S3 파일 업데이트 반영을 위해 캐시 무효화 작업 수행
3. **ACM**
    - SSL 인증서 생성 → CloudFront에 해당 인증서 연결
4. **VPC (172.31.0.0/16)**
    - 하나의 퍼블릿 서브넷으로 구성: `172.31.0.0/24`
    - 리전: `ap-northeast-2a`
5. **EC2 인스턴스 (All-in-one)**
    - Frontend + Backend + DB가 하나의 EC2 인스턴스에 통합되어 실행
    - 초기 비용 절감 및 간단한 운영을 위해 단일 인스턴스로 구성 (t3.small)
    - 실행 서비스
        - Next.js: 프론트엔드 서버 (SSR 지원)
        - Spring Boot: 백엔드 API 서버
        - MySQL: RDBMS
    - 인스턴스에 정적 IP 주소 할당
    - FTP로 소스코드 업로드 → 스크립트 파일로 배포
6. **Internet Gateway**
    - GCP AI 서버와 양방향 통신 가능하도록 설정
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

# 3. 빅뱅 배포 프로세스 설계

## 3.1. 개요

본 문서는 팀 프로젝트의 MVP 버전을 클라우드 환경에 **스크립트 기반 수작업 배포**하는 전체 절차를 설명한다.

AI 모델은 GCP 인스턴스에, 프론트엔드 및 백엔드는 AWS EC2에 배포되며, 배포는 **FTP를 통해 업로드된 파일을 기준으로 배포 스크립트**로 실행된다.

또한, CI/CD, Docker, Cloud SQL 등 자동화 및 관리형 서비스를 사용하지 않고, **직접 빌드 → 파일 업로드 → 스크립트 실행**을 통해 서비스를 일괄 배포한다.

## 3.2. 배포 전략 요약

| 항목 | 내용 |
| --- | --- |
| 배포 방식 | 스크립트 기반 빅뱅 수작업 배포 |
| 배포 환경 | GCP (GCE - GPU 모델), AWS (EC2 - FE/BE/DB) |
| 배포 대상 | 프론트엔드 (Next.js), 백엔드 (Spring Boot), DB (MySQL), AI 모델 (FastAPI) |
| 업로드 방식 | FTP (로컬 → EC2, GCE) |
| 실행 방식 | EC2 및 GCE 내 스크립트 실행 (`deploy_ec2.sh`, `deploy_gce.sh`) |
| 다운타임 | - 정적 파일 교체 시 발생 (약 20초)
- `jar` 교체 및 프로세스 재시작 시점 발생 (약 1분 30초)
- gunicorn 재시작 시점 발생 (약 5분) |
| 롤백 전략 | 신규 버전 배포 이 후, 헬스체크 진행 → 문제 발생 시 롤백 진행 |
| 정적 리소스 배포 | 정적 리소스는 S3에 업로드되며, CloudFront를 통해 서빙 |
| 도메인 및 HTTPS 구성 | Route 53에서 도메인을 구매하고, CloudFront 및 ALB에 연결해 HTTPS 인증 구성 |

## 3.3. 배포 정의

| 항목 | 내용 |
| --- | --- |
| 인프라 구성 | Google Compute Engine 기반 인스턴스, AWS EC2 인스턴스, AWS S3, AWS VPC |
| 프론트엔드 배포 | 로컬에서 빌드 → FTP로 AWS EC2에 업로드 |
| 백엔드 배포 | 로컬 빌드 → `jar` 파일을 FTP로 EC2에 업로드  → 프로세스 백그라운드 실행 |
| AI모델 배포 | `server.py` 파일 FTP로 GCE에 업로드 → 프로세스 백그라운드 실행 |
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
[4] FTP를 통해 EC2 서버에 빌드 산출물 업로드
	[4-1] 백엔드: app.jar -> ~/builds/app.jar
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
| 5 | FTP 업로드 | 프론트/백(로컬) | FileZilla, curl 등 | 2~5분 | ❌ |
| 6 | EC2 및 GCE 접속 | 클라우드 | EC2 Console, GCP Console | 5분 | ✅ |
| 7 | 자동 백업 및 신규 복사 스크립트 실행 | 스크립트 | `bash deploy_ec2.sh`, `bash deploy_gce.sh` | 5분| ✅ |
| 8 | 프론트 및 백엔드 실행 (`java -jar`) | 스크립트 | nohup | 자동 | ✅ |
| 9 | AI 서버 실행 (`gunicorn`) | 스크립트 | gunicorn | 자동 | ❌ |
| 10 | 헬스체크 및 조건부 롤백 | 스크립트 | curl | 10초 + (조건부 30초) | 조건부(헬스체크 실패 시) |
| 11 | 수동 테스트 및 보고 | 전원 | 브라우저, Postman | 5분 | ❌ |

## 3.7. 스크립트

### 3.7.1. EC2 환경 설정 스크립트(`setup_ec2.sh`)

```bash
#!/bin/bash

# - openjdk-17-jdk: Spring Boot 앱 실행을 위해 필요
# - mysql-server: 데이터베이스 설치
# - curl, unzip, git: 빌드, 테스트, 외부 요청 및 버전 관리

echo "🔧 시스템 의존성 설치 중..."
sudo apt update -y
sudo apt install -y openjdk-17-jdk mysql-server curl unzip git

echo "📦 Node.js 환경 구성 중..."   # ✅ Node.js & npm 설치 (프론트 빌드용)
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs
node -v
npm -v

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

echo "📦 백업 수행"   # 업데이트 실패 시, 롤백을 위한 이전 버전 저장
cp ~/app/app.jar ~/backup/app_rollback.jar
cp -r /var/www/html ~/backup/frontend

nohup java -jar ~/app/app.jar > ~/logs/app.log 2>&1 &   # 애플리케이션 백그라운드 실행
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

## 3.8. 수동 체크리스트

| 항목 | 상태 | 확인자 | 확인 일시 |
| --- | --- | --- | --- |
| 인스턴스 환경 설정 성공 | ☐ |  |  |
| FTP로 파일 업로드 완료 | ☐ |  |  |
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