# 빅뱅 배포 구축 보고서

# 🛠️ 1. Terraform

🔗 Repository Link: [20-real-cloud Repository](https://github.com/100-hours-a-week/20-real-cloud)

## 1.1. Terraform 도입 배경

춘비서 프로젝트는 초기 MVP 배포 시에 **수작업 중심의 빅뱅 배포** 전략을 채택했지만, 클라우드 인프라 구성 자체는 반복성과 정확성이 요구되는 작업이다. 또한, 팀원이 3명인 만큼 분업 적절히 분배하는 것도 중요하다. 이에 따라 인프라 리소스는 수동이 아닌 코드로 선언하는 방식인 Terraform 기반의 IaC(Infrastructure as Code) 전략을 채택했다.

Terraform 도입을 통해 다음과 같은 이점을 기대할 수 있다.

| 목적 | 설명 |
| --- | --- |
| **반복 가능성 확보** | 동일한 환경을 누구나 정확하게 재현 가능하게 함 |
| **가시성 향상** | 모든 리소스 정의가 코드로 명확하게 드러나 추적/검토가 쉬움 |
| **협업 효율성 증가** | Git 기반 협업이 가능하며 변경 이력을 관리할 수 있음 |
| **테스트 및 확장 용이성** | 변경 전 시뮬레이션(`plan`)을 통해 리스크를 사전에 확인 가능 |
| **장기적인 확장 대비** | 향후 CI/CD 또는 멀티 환경(dev/prod) 구성 시 자연스럽게 전환 가능 |

## 1.2. 모듈화 전략

Terraform에서는 모듈화가 핵심이다. 본 프로젝트에서는 다음과 같은 이유로 **모듈화 전략**을 적용했다.

| 이유 | 설명 |
| --- | --- |
| **재사용성 확보** | EC2, VPC, 보안 그룹 등의 모듈은 환경(dev/prod)에 따라 재사용 가능 |
| **환경별 구성 분리** | envs/mvp, dev, prod 디렉토리로 분리하여 변수만 바꿔 적용 |
| **유지보수성 향상** | 특정 리소스의 수정이 전체 코드에 영향을 주지 않음 |
| **공통 태그 관리** | 프로젝트명, 버전, 담당자 등 공통 태그를 모듈에 자동 전달 |

## 1.3. 디렉토리 구조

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
│   │   │   ├── alb/   # ALB, Listener, Target Group
│   │   │   │   ├── main.tf
│   │   │   │   ├── variables.tf
│   │   │   │   ├── outputs.tf
│   │   │   │   ├── locals.tf
│   │   │   ├── cdn/   # CloudFront, Route 53
│   │   │   │   ├── main.tf
│   │   │   │   ├── variables.tf
│   │   │   │   ├── outputs.tf
│   │   │   │   ├── locals.tf
│   │   │   ├── compute/   # EC2
│   │   │   │   ├── main.tf
│   │   │   │   ├── variables.tf
│   │   │   │   ├── outputs.tf
│   │   │   │   ├── locals.tf
│   │   │   ├── iam/   # IAM Role
│   │   │   │   ├── main.tf
│   │   │   │   ├── variables.tf
│   │   │   │   ├── outputs.tf
│   │   │   │   ├── locals.tf
│   │   │   ├── network/   # VPC, Subnet, Route Table, IGW
│   │   │   │   ├── main.tf
│   │   │   │   ├── variables.tf
│   │   │   │   ├── outputs.tf
│   │   │   │   ├── locals.tf
│   │   │   ├── security_group/  # Ingress Rules, Egress Rules
│   │   │   │   ├── main.tf
│   │   │   │   ├── variables.tf
│   │   │   │   ├── outputs.tf
│   │   │   │   ├── locals.tf
│   │   │   ├── storage/ # S3 Bucket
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
│   │   │   │   ├── backend.tf
│   │   │   │   ├── provider.tf
│   │   │   │   ├── versions.tf
│   │   │   │   └── terraform.tfvars
│   │   ├── backend/
│   │   │   ├── main.tf
│   │   │   └── outputs.tf
│   │   └── README.md # 버전별 가이드 (필요 시)
│   ├── v2/           # 구조 개선 또는 확장 예정
│   ├── v3/           # 신규 기능 추가 및 개선 예정
│   ├── v4/           # 대규모 리팩토링 및 확장 예정
```

## 1.4. 모듈 요약

| 모듈명 | 주요 구성 요소 | 설명 |
| --- | --- | --- |
| `alb/` | ALB, Target Group, Listener | Application Load Balancer 설정을 담당 |
| `cdn/` | CloudFront, Route53 | 정적 파일 CDN과 도메인 라우팅 설정 |
| `compute/` | EC2 | 웹/앱 서버 인스턴스 생성 및 설정 |
| `iam/` | IAM Role, Instance Profile | EC2 또는 서비스에 필요한 권한 부여 |
| `network/` | VPC, Subnet, Route Table, IGW | 네트워크 인프라 기본 구성 |
| `security_group/` | 보안 그룹 (Ingress, Egress) | 인스턴스에 대한 접근 제어 |
| `storage/` | S3 Bucket | 정적 리소스, 로그 등을 저장할 버킷 구성 |

## 1.5. 모듈 공통 `.tf` 파일 설명

| 파일명 | 설명 |
| --- | --- |
| `main.tf` | 리소스 생성 로직을 작성하는 핵심 파일 |
| `variables.tf` | 모듈에서 사용할 변수 선언. 외부에서 값을 주입받음 |
| `outputs.tf` | 모듈에서 생성된 리소스 정보를 외부로 출력 |
| `locals.tf` | 내부 연산, 반복 변수, 태그 등 지역 변수 정의  |

## 1.6. 환경 내부 `.tf` 파일 설명

| 파일명 | 설명 |
| --- | --- |
| `main.tf` | 필요한 모듈을 호출하고 실제 리소스를 생성하는 중심 파일 |
| `variables.tf` | 해당 환경에서 사용하는 변수 선언 |
| `outputs.tf` | 환경별 리소스 출력 정의 |
| `locals.tf` | 공통 태그, 이름 규칙 등 지역 변수 정의 |
| `backend.tf` | Terraform 상태 파일 저장(S3 + DynamoDB) 설정 |
| `provider.tf` | AWS, GCP 등 클라우드 Provider 정의 |
| `versions.tf` | Terraform 버전 및 Provider 버전 고정 |
| `terraform.tfvars` | 위에서 선언한 변수들에 대한 실제 값 입력 |

# 2. AWS Cloud

## **2.1. Route 53**

CloudFront에 대해 A 레코드를 생성해 트래픽을 해당 리소스로 라우팅하기 위한 용도. 추가적으로 ACM 인증서 발급 시 도메인 소유 인증 및 HTTPS 설정 시 DNS 검증 자동화

### 2.1.1. Domain

- 도메인 이름: `kakaotech.com`
- 만료 날짜: 2026.05.01

### 2.1.2. Hosting

- 레코드 이름: `www.kakaotech.com`
- 레코드 유형: `A` 타입
- 트래픽 라우팅 대상: CloudFront (`www.kakaotech.com`)
- 라우팅 정책: 단순 라우팅

## **2.2. CloudFront**

### 2.2.1. 오리진 1: S3 정적 파일 버킷

- 정적 웹 리소스를 빠르게 전송하고 사용자 요청에 대해 S3 정적 파일을 캐싱하여 EC2 서버 부하 분산
- ACM 인증서를 통해 HTTPS 통신 지원
- 오리진 접근 제어: **Origin Access Control(OAC)**를 생성해 S3 버킷을 비공개로 보호
    - 서명 프로토콜: `IAM sigv4`
- 경로 매핑: `/images/*` 경로를 해당 S3 오리진으로 매핑
- 프로토콜 정책: `redirect-to-https`
- 허용 메소드: `GET`, `HEAD`
- Cache 정책: `default_ttl=3600`, `max_ttl=86400` 설정, 캐시 무효화 필요 시 수동 수행

### 2.2.2. 오리진 2: Application Load Balancer

- ALB를 오리진으로 사용하여 EC2의 동적 요청 처리
- ACM 인증서를 통해 HTTPS 통신 지원
- 경로 매핑: `/` 또는 `/api/*` 등 대부분의 기본 경로는 ALB로 전달
- 프로토콜 정책: `redirect-to-https`
- 허용 메소드: `GET`, `HEAD`, `OPTIONS`, `PUT`, `POST`, `PATCH`, `DELETE`
- Cache 정책: `default_ttl = 0`, `max_ttl = 0` → 캐시 비활성화, 또한 모든 요청은 ALB로 실시간 전달
- 전달 항목:
    - 쿼리 스트링: 전달 (`query_string = true`)
    - 헤더: 전체 전달 (`headers = [”*”]`)
    - 쿠키: 전체 전달 (`cookies.forward = “all”`)

## **2.3. ACM**

- 적용 도메인: `kakaotech.com`, `*.kakaotech.com`
- 검증 방식: DNS 기반 CNAME 검증 → Route 53을 통해 자동 검증
- 활용 서비스: CloudFront, ALB
- 암호화 방식:
    - 공개 키 알고리즘: `RSA 2048`
    - 서명 알고리즘: `SHA-256 with RSA`
- 유효 기간: 2025-05-01 ~ 2026-06-01

## **2.4. IAM**

- EC2 인스턴스가 S3 IAM Role을 Assume 할 수 있도록 신뢰 정책을 생성
- 실제 S3 권한은 이 Role에 추가적인 정책으로 연결되어야 하고, 이는 S3 리소스를 생성할 때 만듦

## **2.5. VPC**

- VPC CIRD Block: `10.0.0.0/16`
- 하나의 퍼블릿 서브넷으로 구성: `10.0.1.0/24`
- 리전: `ap-northeast-2a`
- 서브넷과 연결되어 있는 라우트 테이블과 인터넷 게이트웨이를 생성하고 둘을 연결

## **2.6. EC2 인스턴스 (All-in-one)**

- Frontend + Backend + DB가 하나의 EC2 인스턴스에 통합되어 실행
- 초기 비용 절감 및 간단한 운영을 위해 단일 인스턴스로 구성 (t3.medium)
- 실행 서비스
    - Next.js: 프론트엔드 서버 (SSR 지원)
    - Spring Boot: 백엔드 API 서버
    - MySQL: RDBMS

### 2.6.1. EC2 설정 정보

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

### 2.6.2. EC2 스크립트

1. Nginx configure (/etc/nginx/conf.d/app.conf)

```bash
server {
    listen 80;
    server_name kakaotech.com *.kakaotech.com;
    
    location /healthz {
	  access_log off;
	  return 200 'OK';
	  add_header Content-Type text/plain;
    }

    # Next.js SSR 서버 프록시 (localhost:3000)
    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }

    # Spring Boot API 서버 프록시 (localhost:8080)
    location /api/ {
        proxy_pass http://localhost:8080/api/;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

2. deploy_springboot.sh

```bash
#!/bin/bash

# 📂 기본 경로 설정
APP_DIR="/home/ubuntu/app/spring"
JAR_DIR="$APP_DIR/build/libs"
JAR_FILE="backend-0.0.1-SNAPSHOT.jar"
BACKUP_DIR="/home/ubuntu/backup"
LOG_DIR="/home/ubuntu/logs"
LOG_FILE="$LOG_DIR/spring.log"
DATE=$(date +"%Y-%m-%d_%H-%M-%S")
HEALTH_CHECK_URL="http://localhost:8080/api/healthz"
ROLLBACK_LOG="$LOG_DIR/rollback.log"

# 📦 백업 파일 경로
BACKUP_JAR="$BACKUP_DIR/$JAR_FILE-$DATE"
BACKUP_LOG="$BACKUP_DIR/spring-$DATE.log"

# 🌐 스프링 부트 앱 중지
echo "Stopping existing Spring Boot app..."
sudo pkill -f "$JAR_FILE"

# 🗂️ 기존 JAR 백업
if [ -f "$JAR_DIR/$JAR_FILE" ]; then
    echo "Backing up existing JAR..."
    mkdir -p "$BACKUP_DIR"
    mv "$JAR_DIR/$JAR_FILE" "$BACKUP_JAR"
    echo "JAR file backed up to $BACKUP_JAR"
fi

# 🧹 기존 로그 백업
if [ -f "$LOG_FILE" ]; then
    mv "$LOG_FILE" "$BACKUP_LOG"
    echo "Log file backed up to $BACKUP_LOG"
fi

# 🚀 새로운 JAR 빌드
echo "Building new JAR..."
cd "$APP_DIR" || exit
./gradlew clean build

# 🏃‍♂️ Spring Boot 시작
echo "Starting Spring Boot app..."
nohup java -jar "$JAR_DIR/$JAR_FILE" > "$LOG_FILE" 2>&1 &

# ⏳ 1분 대기 (앱 시작 대기)
echo "Waiting for 1 minute for app to start..."
sleep 60

# 🔎 헬스체크
echo "Performing health check..."
if curl -s -o /dev/null -w "%{http_code}" "$HEALTH_CHECK_URL" | grep -q "200"; then
    echo "✅ Health check successful."
else
    echo "❌ Health check failed. Rolling back..."

    # 🔄 롤백 (기존 JAR 복원)
    sudo pkill -f "$JAR_FILE"
    mv "$BACKUP_JAR" "$JAR_DIR/$JAR_FILE"
    mv "$BACKUP_LOG" "$LOG_FILE"

    # 기존 버전 재시작
    nohup java -jar "$JAR_DIR/$JAR_FILE" > "$LOG_FILE" 2>&1 &

    echo "🚑 Rollback completed. Previous version restored."
    echo "[$(date +"%Y-%m-%d %H:%M:%S")] Rollback completed. Previous version restored." >> "$ROLLBACK_LOG"
    exit 1
fi

echo "🎉 Deployment completed successfully."
````

3. deploy_next.sh

```bash
#!/bin/bash

APP_NAME="next-app"
APP_DIR="/home/ubuntu/app/next-app"
BACKUP_DIR="/home/ubuntu/backup"
LOG_DIR="/home/ubuntu/logs"
BUILD_DIR=".next"
DATE=$(date +"%Y-%m-%d_%H-%M-%S")
BACKUP_FILE="$BACKUP_DIR/$APP_NAME-$DATE.tar.gz"
ENV_BACKUP_FILE="$BACKUP_DIR/.env-$DATE.bak"
LOG_FILE="$LOG_DIR/next.log"
HEALTH_CHECK_URL="http://localhost:3000/api/healthz"
ROLLBACK_LOG="$LOG_DIR/rollback.log"

# 📦 백업 디렉토리 생성
mkdir -p "$BACKUP_DIR"
mkdir -p "$LOG_DIR"

# 🌐 기존 Next.js 앱 중지
echo "Stopping existing Next.js app..."
pm2 delete "$APP_NAME" 2>/dev/null

# 🗂️ 기존 빌드 파일 및 환경 변수 백업
echo "Backing up existing build and env files..."
tar -czf "$BACKUP_FILE" -C "$APP_DIR" "$BUILD_DIR" "public" "next.config.js" "package.json" "server.js"
cp "$APP_DIR/.env" "$ENV_BACKUP_FILE"
echo "Backup completed: $BACKUP_FILE"

# 🚀 새로운 빌드
echo "Installing dependencies..."
cd "$APP_DIR" || exit 1
pnpm install

echo "Building new Next.js app..."
pnpm build

# 🏃‍♂️ Next.js 시작
echo "Starting Next.js app..."
pm2 start "pnpm start" --name "$APP_NAME"

# ⏳ 1분 대기 (앱 시작 대기)
echo "Waiting for 1 minute for app to start..."
sleep 60

# 🔎 헬스체크
echo "Performing health check..."
if curl -s -o /dev/null -w "%{http_code}" "$HEALTH_CHECK_URL" | grep -q "200"; then
    echo "✅ Health check successful."
else
    echo "❌ Health check failed. Rolling back..."

    # 🔄 롤백 (기존 빌드 복원)
    pm2 delete "$APP_NAME"
    tar -xzf "$BACKUP_FILE" -C "$APP_DIR"
    mv "$ENV_BACKUP_FILE" "$APP_DIR/.env"

    # 기존 버전 재시작
    pm2 start "pnpm start" --name "$APP_NAME"

    echo "🚑 Rollback completed. Previous version restored."
    echo "[$(date +"%Y-%m-%d %H:%M:%S")] Rollback completed. Previous version restored." >> "$ROLLBACK_LOG"
    exit 1
fi

# 🗄️ PM2 상태 저장
pm2 save
pm2 list

echo "🎉 Deployment completed successfully."
```

## **2.7. Application Load Balancer**

- 외부에서 들어오는 HTTP/HTTPS 요청을 EC2 인스턴스로 전달하는 ALB
- Public Subnet에 위치에 있고 인터넷에서 접근 가능

### 2.7.1. 타겟 그룹

- EC2 인스턴스를 대상으로 구성 (포트: `80`)
- 프로토콜: HTTP
- 헬스체크:
    - 경로: `/healthz`
    - 성공 코드: HTTP 200
    - 주기: 30초, 연속 2회 성공 시 Healthy, 2회 실패 시 Unhealthy

### 2.7.2. HTTP 리스너 설정 (80 포트)

- HTTP 요청 수신 시 자동으로 HTTPS로 리다이렉션
- 기능:
    - 포트 80 수신
    - `default_action` → HTTPS(443)로 `301 Moved Permanently` 리다이렉션 수행

> 모든 트래픽을 HTTPS로 강제 전환하여 보안 강화
> 

### 2.7.3. HTTPS 리스너 설정

- 실제 HTTPS 트래픽 수신 및 Target Group으로 요청 전달
- 주요 설정:
    - 포트: 443 수신, 프로토콜: `HTTPS`
    - 암호화 정책: `ELBSecurityPolicy-2016-08`
    - ACM 인증서 사용
    - `default_action` → 타겟 그룹으로 요청 전달 (`forward`)

> HTTPS 기반 통신 보장, 인증서 기반 트래픽 암호화
> 

## **2.8. Security Group**

### 2.8.1. 인바운드 규칙

| 유형 | 프로토콜 | 대상 리소스 | 포트 | 소스 | 설명 |
| --- | --- | --- | --- | --- | --- |
| SSH | TCP | EC2 | 22 | `0.0.0.0/32` (미정) | 관리자의 고정 IP로부터 SSH 접속 허용 *(보안성 확보)* |
| HTTP | TCP | EC2, ALB | 80 | `0.0.0.0/0` | 전 세계에서 HTTP 요청 수신 허용 *(웹 서버 접속 허용)* |
| HTTPS | TCP | ALB | 443 |  |  |
| ICMP | ICMP | EC2 | 전체 | GCE 고정 IP | GCP 측 모니터링 또는 핑 테스트를 위한 일시 허용 |

> ⚠️ SSH 접속은 특정 IP에만 허용하여 보안 위험 최소화, ICMP는 특정 상황(예: 트러블 슈팅 중 GCP에서 핑 확인)에서만 임시적으로 허용됨
> 

### 2.8.2. 아웃바운드 규칙

| 유형 | 프로토콜 | 포트 | 대상 | 설명 |
| --- | --- | --- | --- | --- |
| 모든 트래픽 | 전체 | 전체 | `0.0.0.0/0` | EC2 인스턴스에서 외부 인터넷으로 모든 트래픽 허용 |

> 기본 설정으로 모든 outbound를 허용하고 있으나, 필요에 따라 제한적으로 구성 가능
> 

## **2.9. Log files Bucket (S3)**

- 버킷 이름: `${name_prefix}-{env}-log` (예: `KTB-CA-mvp-log`)
- EC2 인스턴스에서 발생하는 로그를 중앙에서 수집 및 보관하는 용도의 버킷
- 삭제 방지 정책 활성을 통해 로그 데이터 보호
- 버전관리 정책: 로그 파일을 덮어써도 이전 버전 보관 → 복원 가능
- 라이프사이클 정책:
    - 모든 객체에 대해 설정
    - 30일 후 자동 삭제
    - 저장 비용 최소화 및 보안 유지를 위한 주기적 정리 가능
- 버킷 정책:
    - 지정된 IAM Role(EC2 IAM Role)에 대해 `PutObject` 권한만 부여 (쓰기 전용)
    - 객체 읽기 권한은 부여하지 않음 → 보안 강화 (읽기 불가 로그 저장소)
- 보안 정책:
    - ACL은 `private`로 설정
    - 외부 서비스 접근 차단, 오직 명시된 IAM Role만 접근 허용

## **2.10. Static files Bucket (S3)**

- 버킷 이름: `${name_prefix}-${env}-static` (예: `KTB-CA-mvp-static`)
- 프론트엔드의 정적 자산(HTML, CSS, JS 등)을 저장하고 CloudFront를 통해 캐싱 서빙
- 삭제 방지 정책 활성을 통해 실수로 삭제되지 않도록 보호
- 오리진 연동:
    - CloudFront 배포와 연결
    - `AWS: SourceArn` 조건을 활용하여 특정 CloudFront 배포만 접근 가능하도록 정책 구성
- 버킷 정책:
    
    
    | 정책 목적 | 내용 |
    | --- | --- |
    | **CloudFront에서 GetObject 허용** | CloudFront 서비스(`cloudfront.amazonaws.com`)가 오리진으로 이 버킷을 사용할 수 있도록 허용조건: `AWS:SourceArn = CloudFront 배포 ARN` |
    | **IAM Role에 List 권한 부여** | EC2 인스턴스에 연결된 IAM Role이 버킷 내부 객체 목록을 조회할 수 있도록 허용 |
    | **IAM Role에 객체 권한 부여** | EC2 IAM Role이 `GetObject`, `PutObject`, `DeleteObject` 권한을 가짐 |
- 보안 정책:
    - 퍼블릭 접근 완전 차단
    - CloudFront와 IAM Role을 통한 간접 접근만 허용

# 3. Google Cloud Platform

## **3.1. VPC (10.178.0.0/20)**

- AWS와는 직접적으로 연결되어 있지 않고, 인터넷을 통해 통신
- 방화벽 규칙에 AWS EC2의 퍼블릭 IP만을 허용
- AI 서버의 포트만을 허용

## **3.2. Compute Engine (AI Model API)**

- FastAPI 기반의 AI 모델 서빙
- AWS EC2 인스턴스의 백엔드(Spring Boot)에서 이 서버와 통신
- GPU 인스턴스 (n1-standard-4 + T4)
- 인스턴스에 외부 IP 활성화 (정적 IP 주소 할당)
- Route53 + Let's Encrypt 기반 HTTPs 통신 구현

```bash
server {
    listen 80;
    server_name ai.kakaotech.com;
    
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl http2;
    server_name ai.kakaotech.com;

    ssl_certificate /etc/letsencrypt/live/ai.kakaotech.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/ai.kakaotech.com/privkey.pem;
    include /etc/letsencrypt/options-ssl-nginx.conf;
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;

    add_header Strict-Transport-Security "max-age=63072000; includeSubDomains; preload" always;
    add_header X-Frame-Options "DENY" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header Referrer-Policy "no-referrer-when-downgrade" always;
    add_header Content-Security-Policy "default-src 'self';" always;
    
    location / {
        proxy_pass http://localhost:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```