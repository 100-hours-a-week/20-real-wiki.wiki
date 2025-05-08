## 📌 목차

> - [⚙️ 1. Kubeadm 오케스트레이션 계획 수립 및 분석](#1-kubeadm-오케스트레이션-계획-수립-및-분석)  
>   - [1.1. Kubeadm 도입 배경 및 필요성](#11-kubeadm-도입-배경-및-필요성)  
>   - [1.2. 기대 효과 및 서비스에 주는 이익](#12-기대-효과-및-서비스에-주는-이익)  
>   - [1.3. 클러스터 구성 및 아키텍처](#13-클러스터-구성-및-아키텍처)   
>   - [1.4. 서비스 배포 및 운영 전략](#14-서비스-배포-및-운영-전략)  
>   - [1.5. CI/CD 및 배포 고도화](#15-cicd-및-배포-고도화)  
>   - [1.6. 모니터링 및 로깅 아키텍처](#16-모니터링-및-로깅-아키텍처)  
>   - [1.7. 보완 및 개선 방향](#17-보완-및-개선-방향)  
> - [📘 2. 설계 및 설정 명세](#2-설계-및-설정-명세)

# Kubeadm 설계

# ⚙️ 1. kubeadm 오케스트레이션 계획 수립 및 분석
## 1.1. Kubeadm 도입 배경 및 필요성

이번 프로젝트는 초기에는 Docker 기반으로 각 서비스를 컨테이너화하고, 이를 EC2 인스턴스에 수작업으로 배포하는 방식으로 진행되었다. 이러한 방식은 단순성과 초기 구성의 용이성 측면에서는 유리했지만, 다음과 같은 문제점이 있었다:

- **수동 배포에 따른 반복 작업과 오류 가능성**
- **서비스 복제 및 확장에 대한 자동화 부재**
- **장기적으로 운영 환경에 적합하지 않은 구조**
- **리소스 스케줄링, 자가 복구, 모니터링 등의 기능 부족**

이러한 문제점은 초기 MVP 수준에서는 감내할 수 있지만, 향후 서비스 확장이나 팀 협업, 지속적인 운영 및 배포 자동화 측면에서 **오케스트레이션 도구의 도입이 필수적**이라는 판단으로 이어졌다.

이번 설계 단계에서 Kubernetes의 도입은 **과제 요구 사항에 따른 필수적 선택**이었다. 따라서 EC2 위에서 Kubernetes를 직접 설치하고 구성할 수 있는 **Kubeadm**을 사용하여 **자체 관리형 Kubernetes 클러스터**를 구축하고자 한다.



## 1.2. 기대 효과 및 서비스에 주는 이익

Kubernetes 도입을 통해 기대할 수 있는 효과는 다음과 같다:

- **서비스 복원력 향상**: Pod 단위의 자가 복구(Self-healing) 기능을 통해 장애 발생 시 자동 복구가 가능하다.
- **배포 자동화 및 롤아웃 관리**: Rolling Update, Canary Deployment 등을 활용하여 점진적 배포가 가능하다.
- **리소스 효율성 증가**: 노드 간 자원 스케줄링을 통해 CPU, 메모리 등의 사용률을 최적화할 수 있다.
- **수평 확장 지원**: Auto Scaling 정책에 따라 트래픽 증가 시 자동으로 인스턴스 수를 확장할 수 있다.
- **운영 일관성 확보**: 개발-테스트-운영 환경 간 일관된 배포 전략이 가능해진다.

이러한 이점은 특히 **멀티 컨테이너 기반의 마이크로서비스 구조**를 운영하는 데 필수적인 기능들로, 서비스의 안정성과 유지 보수성을 동시에 확보하는 데 기여할 수 있다.

## 1.3. 클러스터 구성 및 아키텍처

### 1.3.1 노드 구성

- **마스터 노드**: EC2의 Private Subnet에 위치
- **워커 노드**: Auto Scaling Group을 기반으로 2개 구성, Private Subnet에 위치
- **퍼블릭 서브넷**: Bastion Host, Grafana 모니터링 서버 배치
- **DB Subnet**: Amazon RDS (MySQL) 별도 분리 구성

### 1.3.2 네트워크 구조

- **CNI**: Flannel 사용 (간단한 오버레이 네트워크, Pod 간 통신 중심)
- **노드 간 통신**: kubelet & kube-proxy를 통한 Pod 간 통신 구성
- **외부 통신**: Nginx Ingress Controller를 통해 서비스 라우팅

---

## 1.4. 서비스 배포 및 운영 전략

### 1.4.1 배포 단위 및 구성

각 서비스는 별도 `Deployment` 또는 `StatefulSet`으로 분리:

| 서비스 | 리소스 종류 | 스케일 | 비고 |
| --- | --- | --- | --- |
| Web (Next.js) | Deployment | 2 replicas | HPA 적용 |
| App (Spring Boot) | Deployment | 2 replicas | HPA 적용 |
| AI 모듈 | Deployment | 2 replicas | 향후 분리 가능 |
| RDS (MySQL) | RDS 서비스 | 1 instance | 외부 관리 DB |
| 로그 수집 | DaemonSet (Fluent Bit) | 각 노드 1개 | 로그 수집용 |
| 모니터링 | Deployment (Prometheus, Loki) | 1개씩 | PVC 사용 |
| 시각화 | Deployment (Grafana) | 1개 | 퍼블릭 서브넷 배치 |
| 배포 자동화 | Deployment (ArgoCD) | 1개 | GitOps 구성 |

### 1.4.2 오토스케일링 (HPA)

- `metric-server` 설치
- CPU 사용량 기준 HPA 구성 (예: 70% 초과 시 스케일 아웃)

```yaml
yaml
복사편집
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
spec:
  scaleTargetRef:
    kind: Deployment
    name: spring
  minReplicas: 2
  maxReplicas: 5
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70

```

### 1.4.3 장애 대응 및 롤링 배포

- 모든 Deployment에 `restartPolicy: Always` 적용
- Rolling Update로 배포, 상태 점검은 `readinessProbe`, `livenessProbe` 적용 예정
- 로그 수집: `Fluent Bit` → `Loki` → `Grafana`, 또는 S3에 저장 (S3 Sink 적용 고려)

---

## 1.5. CI/CD 및 배포 고도화

### 1.5.1 Helm Chart

- 모든 Deployment는 Helm Chart로 정의
- 인프라 리소스와 애플리케이션을 템플릿화하여 간편하게 설치 및 버전 관리

### 1.5.2 ArgoCD

- GitHub 저장소의 Helm Chart 디렉토리를 Watch
- GitOps 방식으로 **자동 동기화**, 배포 이력 추적
- AWS ECR → Pull → Deploy → HPA로 스케일 조정 흐름

---

## 1.6. 모니터링 및 로깅 아키텍처

### 1.6.1 Prometheus & Grafana

- `Prometheus`는 각 서비스의 메트릭 수집
- `Grafana`는 퍼블릭 서브넷에서 Prometheus 시각화
- Spring Boot 애플리케이션은 `Micrometer`와 `Actuator`를 통해 메트릭 제공

### 1.6.2 로그 수집

- `Fluent Bit` DaemonSet → Loki 저장소로 로그 수집
- 필요 시 S3에 로그 보존 (추후 Athena/Glue 분석 가능)

---

## 1.7. 보완 및 개선 방향

- 현재 구성은 Kubeadm 기반 수동 설치이므로, 관리형 서비스(EKS 등)로 이관 검토 가능
- 스토리지는 현재 PVC(local storage) 기반이나, EBS 혹은 EFS 도입 고려
- GitHub Actions와 ArgoCD 연계로 완전 자동화 배포 체계 구성 목표

---

# [📘 2. 설계 및 설정 명세](https://github.com/100-hours-a-week/20-real-wiki/wiki/kubeadm-%EC%84%A4%EC%A0%95-%EB%AA%85%EC%84%B8)

