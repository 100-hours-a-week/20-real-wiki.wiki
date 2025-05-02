-
![ktb final-EKS 아키텍처 drawio](https://github.com/user-attachments/assets/38dcbca2-7541-47a6-847d-f5c3d4e101f6)

<h1>☁️ EKS 기반 클러스터 이식 설계 및 타당성 보고서</h1>
<h2>1. 설계 배경 및 도입 목적</h2>
<p>초기 프로젝트는 Docker 기반 컨테이너를 EC2 인스턴스에 수작업으로 배포하는 단순 구조로 시작했으며, 이후 kubeadm을 활용해 자체 Kubernetes 클러스터를 구성했다. 이 과정에서 컨테이너 오케스트레이션의 기본 기능을 학습하고 직접 제어할 수 있었다는 점은 의미가 있었으나, 다음과 같은 한계에 직면했다:</p>
<ul>
<li><strong>운영자 의존성</strong>: 클러스터 업그레이드, 인증서 갱신, 제어 플레인 장애 처리 등 모든 관리 작업을 수동으로 수행해야 한다.</li>
<li><strong>확장성 부족</strong>: Auto Scaling과 로드 밸런싱에 대한 관리 부담이 크다.</li>
<li><strong>보안 취약점</strong>: IAM 연동, Secret 관리, TLS 구성 등 보안 컴포넌트를 수동으로 구성해야 한다.</li>
<li><strong>고가용성 구성의 어려움</strong>: 마스터 노드 HA 구성과 다중 AZ 배치가 수작업으로 매우 복잡하다.</li>
</ul>
<p>이러한 한계를 극복하기 위해 <strong>완전관리형 Kubernetes 서비스인 AWS EKS</strong>로의 이식이 필요하며, 다음과 같은 요구사항을 충족할 수 있다:</p>
<ul>
<li>고가용성 및 자동 제어 플레인 운영</li>
<li>IAM 기반 세분화된 권한 제어</li>
<li>EC2 기반 NodeGroup 또는 Fargate 기반 Pod 수준 오토스케일링</li>
<li>VPC CNI 기반 고성능 네트워킹과 로깅, 모니터링 통합</li>
</ul>
<hr>
<h2>2. Kubernetes 리소스 설계 및 의사결정 근거</h2>
<h3>2.1 서비스 배포 단위 결정</h3>

서비스 | 리소스 유형 | 선택 이유
-- | -- | --
Web (Next.js) | Deployment | Stateless SSR 서비스이며, 빠른 롤링 업데이트가 중요하다.
App (Spring) | Deployment | Stateless REST API 서버로, 수평 확장에 적합하다.
AI 모듈 | Deployment | 비상태 추론 API 서비스로 향후 Pod 분리가 용이하다.
RDS (MySQL) | AWS RDS | 상태 관리 및 백업 기능을 제공하므로 DB는 K8s 외부에서 관리한다.
Fluent Bit | DaemonSet | 노드 로그 수집을 위한 필수 구성이다.
Prometheus | StatefulSet | 시계열 데이터 저장에 따른 Volume 유지가 필요하다.
Grafana | Deployment | Stateless 대시보드 시각화 도구이다.
ArgoCD | Deployment | GitOps 배포를 위한 중앙 컨트롤러이다.


<h3>향후 개선 방향</h3>
<ul>
<li>Fargate 기반 서버리스 워크로드로의 이식을 검토한다.</li>
<li>Spot Instance 조합을 통해 비용을 절감한다.</li>
<li>Multi-Cluster Mesh 구성을 탐색한다(예: Istio, Linkerd).</li>
</ul>
<hr>
<h2>✅ 결론</h2>
<p>Kubernetes 도입은 서비스의 확장성과 운영 일관성을 확보하는 데 필요한 핵심 선택이었으며, kubeadm을 통해 구조적 이해를 확보한 이후 EKS로의 이식은 <strong>운영 안정성, 자동화, 보안, 확장성</strong>을 모두 갖춘 프로덕션 환경을 구축하는 데 필수적이다.</p>
<p>AWS EKS는 다음과 같은 요구를 충족한다:</p>
<ul>
<li>운영자 개입 없는 제어 플레인 관리</li>
<li>IAM 기반의 세분화된 접근 제어</li>
<li>CloudWatch 기반 로깅/모니터링 통합</li>
<li>GitOps 및 Helm 기반 배포 자동화</li>
</ul>
<p>따라서, 이번 아키텍처 이식은 실질적인 서비스 안정성 확보를 위한 전략적 전환이다.</p>
<!-- notionvc: 28cc822f-4ea6-4562-b4b4-66a808b69216 -->