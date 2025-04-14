# 🚀 CD 개요 및 배포 전략

## 1️⃣ CD 적용 범위

- **자동 배포**: prod 환경까지 자동 배포(빅뱅 배포 환경에서는 dev, stage 인프라 분리를 진행하지 않기 때문에)

## 2️⃣ 선택한 배포 전략: 빅뱅(Big-Bang) 배포

- 이유: 단일 EC2 환경에서는 간결하고 효과적인 구조
- 향후 계획: Kubernetes 도입 시 ArgoCD + Blue-Green 배포 전략 이행

## 3️⃣ 전략 요약

| 항목             | 선택                     |
|------------------|--------------------------|
| 배포 모델        | Continuous Delivery       |
| 배포 전략        | Big-Bang                 |
| 대상 환경        | EC2 (Spring Boot, Nginx, FastAPI) |
