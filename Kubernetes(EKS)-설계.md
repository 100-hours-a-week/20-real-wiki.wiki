## 📌 목차

> - [🧭 1. Kubernetes(EKS) 계획 수립 및 분석](#1-kuberneteseks-계획-수립-및-분석)  
>   - [1.1. 설계 배경 및 도입 목적](#11-설계-배경-및-도입-목적)  
>   - [1.2. Kubernetes 리소스 설계 및 의사결정 근거](#12-kubernetes-리소스-설계-및-의사결정-근거)  
>   - [1.3. EKS 아키텍처 구성도 및 상세 설계](#13-eks-아키텍처-구성도-및-상세-설계)  
>   - [1.4. 배포 전략 및 Auto Scaling 구성](#14-배포-전략-및-auto-scaling-구성)  
>   - [1.5. 로깅 및 모니터링 시스템 구성](#15-로깅-및-모니터링-시스템-구성)  
>   - [1.6. Helm 기반 GitOps 구성](#16-helm-기반-gitops-구성)  
>   - [1.7. 이식 절차 및 향후 개선 방향](#17-이식-절차-및-향후-개선-방향)  
>   - [1.8 결론](#18-결론)  
> - [📘 2. EKS 설계 및 설정 명세](#2-eks-설계-및-설정-명세)
> - [🌐 3. EKS 비용 산정](#3-eks-비용-산정)
> - [📐 4. EKS 아키텍처 다이어그램](#-4-eks-아키텍처-다이어그램)


# 1. Kubernetes(EKS) 계획 수립 및 분석
## 1.1. 설계 배경 및 도입 목적
<p>초기 프로젝트는 단일 EC2 인스턴스에 Docker 기반 컨테이너를 수동으로 배포하는 방식으로 시작되었다. 이후 kubeadm을 통해 자체 Kubernetes 클러스터를 구축하여 컨테이너 오케스트레이션의 핵심 개념을 직접 학습하는 과정을 거쳤다. 이러한 방식은 초기 학습 목적과 단기 운영에는 유효했으나, 다음과 같은 구조적, 운영적 한계에 직면하게 되었다:</p>
<h3>1.1.1 기존 kubeadm 클러스터의 한계</h3>
<ul>
<li><strong>운영자 의존성 과다</strong>: 제어 플레인의 업그레이드, 인증서 자동 갱신, 컨트롤 플레인 장애 복구 등 모든 운영 작업에 수동 개입이 필요했다.</li>
<li><strong>확장성의 제약</strong>: 노드 오토스케일링과 로드밸런서 구성 시 다수의 수동 작업이 요구되어 서비스 확장에 시간과 비용이 과다 소요되었다.</li>
<li><strong>보안 및 컴플라이언스 미흡</strong>: IAM 연동, Secret 암호화 저장, TLS 인증서 자동 갱신 등의 보안 구성에 별도의 운영 스크립트가 필요했다.</li>
<li><strong>고가용성 구성의 복잡성</strong>: Control Plane의 멀티 AZ HA 구성이 비표준적이며 유지 관리가 어려웠다.</li>
</ul>
<h3>1.1.2 EKS 도입 목적</h3>
<p>이러한 한계를 극복하고 프로덕션 수준의 안정성, 확장성, 자동화, 보안을 확보하기 위해 AWS의 완전관리형 Kubernetes 서비스인 <strong>Amazon EKS</strong>로 클러스터를 이식하고자 한다. EKS는 다음과 같은 핵심 기능을 제공한다:</p>
<ul>
<li><strong>제어 플레인 자동 관리 및 고가용성</strong>: AWS가 Control Plane을 자동으로 다중 AZ에 배치하고 관리한다.</li>
<li><strong>IAM 연동 및 보안 강화</strong>: Pod 단위 IAM 제어(IRSA)와 Secrets Manager 연동으로 안전한 리소스 접근 제어가 가능하다.</li>
<li><strong>Auto Scaling 연동</strong>: EC2 기반 NodeGroup과 Fargate 기반 Pod 수준의 유연한 오토스케일링이 가능하다.</li>
<li><strong>VPC CNI 기반 고성능 네트워킹</strong>: 클러스터 내부 Pod가 VPC IP를 직접 사용하여 네트워크 지연을 최소화한다.</li>
</ul>

## 1.2. Kubernetes 리소스 설계 및 의사결정 근거
<h3>1.2.1 서비스 배포 단위 및 구성 리소스</h3>

서비스명 | 리소스 유형 | 배포 전략 | 선택 근거
-- | -- | -- | --
Web (Next.js) | Deployment | Rolling Update | SSR 웹 서비스로 빠른 배포 및 무중단 롤링 배포에 적합
App (Spring Boot) | Deployment | Rolling Update | REST API 기반 서비스로 Stateless 환경에 적합
AI 서비스 (FastAPI) | Deployment | Rolling Update | 추론 API 성격으로 Pod 독립성과 수평 확장에 유리
DB (MySQL) | AWS RDS | - | 상태 저장 관리, 백업, 보안 관리에 RDS가 적합
로그 수집기 (Fluent Bit) | DaemonSet | - | 각 노드의 로그 수집을 위해 DaemonSet으로 구성
모니터링 서버 (Prometheus) | StatefulSet | - | 시계열 데이터 저장에 따른 Persistent Volume 유지 필요
대시보드 (Grafana) | Deployment | - | 외부 연동 가능하며 Stateless 구성으로 용이
GitOps 배포 툴 (ArgoCD) | Deployment | - | Git 저장소 기반 선언형 배포 적용을 위함

## 1.3. EKS 아키텍처 구성도 및 상세 설계

### 1.3.1 네트워크 및 클러스터 구성

- **VPC 설계**: 3개 가용 영역(AZ)에 퍼블릭, 프라이빗 서브넷을 각각 구성하여 고가용성 확보
- **NodeGroup 구성**:
    - EC2 기반 Auto Scaling Group으로 운영
    - 최소 1개, 최대 3개까지 가용영역별 확장 가능
- **Pod 네트워킹**: Amazon VPC CNI 플러그인으로 Pod에 직접 VPC IP 할당
- **Ingress Controller**: AWS Load Balancer Controller로 ALB Ingress 리소스 구성

### 1.3.2 보안 및 인증 체계 구성

- **IAM Roles for Service Account (IRSA)**: 서비스별로 세분화된 AWS IAM 권한을 Pod 단위로 부여
- **Secrets Manager 연동**: Spring Boot App의 DB 비밀번호, 외부 API 키 등을 안전하게 저장하고 Pod에서 참조
- **TLS 구성**:
    - AWS ACM을 이용한 도메인 인증서 자동 관리
    - Cert-Manager와 연동하여 클러스터 내 자동 인증서 갱신

<hr>
<h2>1.4. 배포 전략 및 Auto Scaling 구성</h2>
<h3>1.4.1 배포 전략</h3>
<ul>
<li><strong>기본 전략</strong>: Rolling Update를 활용한 무중단 배포</li>
<li><strong>확장 전략</strong>:
<ul>
<li>Canary 배포를 위한 Argo Rollouts 또는 Flagger 도입 고려</li>
<li>Blue-Green 전략은 필요 시 CodeDeploy 또는 ALB Weighted Target 방식으로 확장 가능</li>
</ul>
</li>
</ul>
<h3>1.4.2 오토스케일링 구성</h3>
<ul>
<li><strong>HPA (Horizontal Pod Autoscaler)</strong>:
<ul>
<li>CPU, 메모리 기반 자동 스케일링 설정</li>
<li>metrics-server 설치 필요</li>
</ul>
</li>
<li><strong>Cluster Autoscaler</strong>:
<ul>
<li>EC2 Auto Scaling Group과 연동하여 노드 수를 자동 조절</li>
</ul>
</li>
<li><strong>KEDA (옵션)</strong>:
<ul>
<li>Kafka, SQS, Redis 등 이벤트 기반 오토스케일링 적용 가능</li>
</ul>
</li>
</ul>
<hr>
<h2>1.5. 로깅 및 모니터링 시스템 구성</h2>

구성 요소 | 방식 | 역할
-- | -- | --
Fluent Bit | DaemonSet → CloudWatch Logs | 노드 로그 수집 및 전송
Prometheus | Helm Chart + ServiceMonitor | 리소스 사용량 및 메트릭 수집
Grafana | Datasource 연동 | Prometheus, Loki를 기반으로 대시보드 구성
AlertManager | Webhook 연동 | Slack, Discord 등으로 경고 알림 발송

<ul>
<li>Loki를 활용한 로그 검색 기능 추가 가능</li>
<li>EKS Metrics Server와 통합하여 Pod 및 노드 리소스 지표 실시간 시각화</li>
</ul>
<hr>

<h2>1.6. Helm 기반 GitOps 구성</h2>
<h3>1.6.1 Helm 활용</h3>
<ul>
<li>모든 애플리케이션 리소스를 Helm Chart로 템플릿화</li>
<li><code>infra/helm</code> 디렉토리에서 서비스별 Chart 관리</li>
<li>버전별 릴리스 및 롤백이 용이</li>
</ul>
<h3>1.6.2 ArgoCD 연동</h3>
<ul>
<li>Git 저장소를 선언형 소스로 활용한 GitOps 배포</li>
<li>EKS 클러스터에 ArgoCD 설치 후 Application CRD로 서비스 배포</li>
<li>롤백, 드리프트 감지, 배포 이력 관리를 중앙에서 수행</li>
</ul>
<hr>

<h2>1.7. 이식 절차 및 향후 개선 방향</h2>
<h3>1.7.1 단계별 이식 계획</h3>

단계 | 주요 작업 내용
-- | --
1단계 | eksctl또는 Terraform으로 EKS 클러스터 생성
2단계 | VPC, Subnet, IAM 연동 구성
3단계 | Helm Chart 기반 서비스 이식 (Next.js, Spring, FastAPI 등)
4단계 | ArgoCD 배포 및 GitHub Actions와 연계된 CI/CD 구성
5단계 | Fluent Bit, Prometheus, Grafana 등 운영 인프라 통합


<!-- notionvc: 4ea3e79e-b41b-44bd-a9f3-296598c781d8 -->
<h3>1.7.2 향후 개선 및 확장 방향</h3>
<ul>
<li><strong>Fargate 기반 Pod 이식</strong>: 서버리스 기반 워크로드로의 점진적 이전 고려</li>
<li><strong>Spot Instance 활용</strong>: 비핵심 워크로드에 대한 비용 최적화 전략 적용</li>
<li><strong>Service Mesh 도입 검토</strong>: Istio, Linkerd 등을 통한 Multi-Cluster 통신과 보안 강화 검토</li>
<li><strong>OIDC 인증 연동</strong>: SSO 통합을 위한 Cognito, Keycloak 등과의 연계</li>
</ul>
<hr>
<h2>1.8 결론</h2>
<p>기존의 kubeadm 기반 클러스터 운영은 컨테이너 오케스트레이션의 전반적인 개념을 학습하는 데 적절했으나, 안정성과 확장성 측면에서는 수동 운영의 한계를 명확히 드러냈다. AWS EKS로의 이식은 다음과 같은 측면에서 전략적인 전환이다:</p>
<ul>
<li><strong>제어 플레인 운영의 자동화</strong>: 관리 부담을 줄이고 장애 복구 시간을 최소화한다.</li>
<li><strong>보안 및 권한 제어 강화</strong>: IAM, Secrets Manager, ACM 등 AWS 리소스와의 긴밀한 통합으로 보안 체계를 강화한다.</li>
<li><strong>고가용성과 확장성 확보</strong>: 다중 AZ, Auto Scaling, 서비스 메시 확장 등 현대적 인프라 요건을 충족한다.</li>
<li><strong>CI/CD 및 GitOps 통합</strong>: ArgoCD, Helm, GitHub Actions 기반 자동화된 배포 환경을 정착시킨다.</li>
</ul>
<p>따라서, 본 클러스터 이식은 단순한 기술 변경이 아닌, <strong>프로덕션 수준의 안정성과 유연성을 확보하기 위한 필수적 진화 과정</strong>이다.</p>
<!-- notionvc: 54fc14f0-05ec-4acf-9b9f-ea7cfb973c42 -->




# [2. EKS 설계 및 설정 명세](https://github.com/100-hours-a-week/20-real-wiki/wiki/EKS-%EC%84%A4%EA%B3%84-%EB%B0%8F-%EC%84%A4%EC%A0%95-%EB%AA%85%EC%84%B8)


# [3. EKS 비용 산정](https://github.com/100-hours-a-week/20-real-wiki/wiki/EKS-%EB%B9%84%EC%9A%A9-%EC%82%B0%EC%A0%95-%EB%AA%85%EC%84%B8%EC%84%9C)

# 📐 4. EKS 아키텍처 다이어그램
<img width="796" height="798" alt="스크린샷 2025-07-29 오전 9 53 30" src="https://github.com/user-attachments/assets/36b1143f-6c4b-4404-8557-511bf2851a3a" />

