# 🌩️ AI Wiki
이 위키는 프로젝트의 AI 모델 및 API 설계 관련 전반적인 내용을 문서화한 공간입니다. 각 섹션은 실제 구성 시 참고할 수 있도록 다이어그램, 도구, 정책 등을 포함하고 있습니다.

[AI Repository](https://github.com/100-hours-a-week/20-real-ai)
<br><br>

---
## ⚙️ 01. 모델 서빙 및 최적화 설계
1. [모델 API 설계](https://github.com/100-hours-a-week/20-real-wiki/wiki/%EB%AA%A8%EB%8D%B8-API-%EC%84%A4%EA%B3%84)
2. [모델 추론 성능 최적화](https://github.com/100-hours-a-week/20-real-wiki/wiki/%EB%AA%A8%EB%8D%B8-%EC%B6%94%EB%A1%A0-%EC%84%B1%EB%8A%A5-%EC%B5%9C%EC%A0%81%ED%99%94)
3. [서비스 아키텍처 모듈화](https://github.com/100-hours-a-week/20-real-wiki/wiki/%EC%84%9C%EB%B9%84%EC%8A%A4-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-%EB%AA%A8%EB%93%88%ED%99%94)  
4. [LangChain 기반 멀티스텝 AI 구현 검토](https://github.com/100-hours-a-week/20-real-wiki/wiki/%5BTroubleshooting%5D-2025%E2%80%9005%E2%80%9012-LangChain---vLLM-invoke()-IndexError-%EB%B0%8F-OOM-%EB%8C%80%EC%9D%91)
5. [RAG (Retrieval Augmented Generation) 적용 설계](https://github.com/100-hours-a-week/20-real-wiki/wiki/5.-RAG-(Retrieval-Augmented-Generation)-%EC%A0%81%EC%9A%A9-%EC%84%A4%EA%B3%84)
6. [MCP (모델 컨텍스트 프로토콜) 활용 설계](https://github.com/100-hours-a-week/20-real-wiki/wiki/6.-MCP-(%EB%AA%A8%EB%8D%B8-%EC%BB%A8%ED%85%8D%EC%8A%A4%ED%8A%B8-%ED%94%84%EB%A1%9C%ED%86%A0%EC%BD%9C)-%ED%99%9C%EC%9A%A9-%EC%84%A4%EA%B3%84)
7. [서비스 인프라 확장성과 모니터링 설계](https://github.com/100-hours-a-week/20-real-wiki/wiki/7.-%EC%84%9C%EB%B9%84%EC%8A%A4-%EC%9D%B8%ED%94%84%EB%9D%BC-%ED%99%95%EC%9E%A5%EC%84%B1%EA%B3%BC-%EB%AA%A8%EB%8B%88%ED%84%B0%EB%A7%81-%EC%84%A4%EA%B3%84)
8. [최종 통합 설계 및 회고](https://github.com/100-hours-a-week/20-real-wiki/wiki/8.-%EC%B5%9C%EC%A2%85-%ED%86%B5%ED%95%A9-%EC%84%A4%EA%B3%84-%EB%B0%8F-%ED%9A%8C%EA%B3%A0)
<br>

## 📐 02. 주요 기능
1. [메인 챗봇 기능](https://github.com/100-hours-a-week/20-real-wiki/wiki/%EB%A9%94%EC%9D%B8-%EC%B1%97%EB%B4%87-%EA%B8%B0%EB%8A%A5)
2. [뉴스 기능](https://github.com/100-hours-a-week/20-real-wiki/wiki/%EB%89%B4%EC%8A%A4-%EA%B8%B0%EB%8A%A5)
3. [공지 요약 기능](https://github.com/100-hours-a-week/20-real-wiki/wiki/%EA%B3%B5%EC%A7%80-%EC%9A%94%EC%95%BD-%EA%B8%B0%EB%8A%A5)
<br>

## 📈 03. 최종 지표
1. [정량 평가](https://github.com/100-hours-a-week/20-real-wiki/wiki/%EC%A0%95%EB%9F%89-%ED%8F%89%EA%B0%80)
2. [정성 평가](https://github.com/100-hours-a-week/20-real-wiki/wiki/%EC%A0%95%EC%84%B1-%ED%8F%89%EA%B0%80)
<br>

## 🚨 04. 트러블슈팅
### a. 기능 구현 및 LLM 응답 이슈
- [[Troubleshooting] Qwen2.5의 CoT 응답 해결](https://github.com/100-hours-a-week/20-real-wiki/wiki/%5BTroubleshooting%5D-2025%E2%80%9005%E2%80%9002-Qwen2.5%EC%9D%98-CoT-%EC%9D%91%EB%8B%B5-%ED%95%B4%EA%B2%B0)
- [[Troubleshooting] 응답 스키마 비표준 구조 개선](https://github.com/100-hours-a-week/20-real-wiki/wiki/%5BTroubleshooting%5D-2025%E2%80%9005%E2%80%9008-%E2%80%90-%EC%9D%91%EB%8B%B5-%EC%8A%A4%ED%82%A4%EB%A7%88-%EB%B9%84%ED%91%9C%EC%A4%80-%EA%B5%AC%EC%A1%B0-%EA%B0%9C%EC%84%A0)
- [[Troubleshooting] 응답 템플릿/프롬프트 통합 및 중복 제거](https://github.com/100-hours-a-week/20-real-wiki/wiki/%5BTroubleshooting%5D-2025%E2%80%9005%E2%80%9008-%E2%80%90-%EC%9D%91%EB%8B%B5-%ED%85%9C%ED%94%8C%EB%A6%BF-%ED%94%84%EB%A1%AC%ED%94%84%ED%8A%B8-%ED%86%B5%ED%95%A9-%EB%B0%8F-%EC%A4%91%EB%B3%B5-%EC%A0%9C%EA%B1%B0)
- [[Troubleshooting] LangChain + vLLM invoke() IndexError 및 OOM 대응](https://github.com/100-hours-a-week/20-real-wiki/wiki/%5BTroubleshooting%5D-2025%E2%80%9005%E2%80%9012-LangChain---vLLM-invoke()-IndexError-%EB%B0%8F-OOM-%EB%8C%80%EC%9D%91)
- [[Troubleshooting] llm 응답 누락 및 request_id 전달 문제](https://github.com/100-hours-a-week/20-real-wiki/wiki/%5BTroubleshooting%5D-2025%E2%80%9005%E2%80%9013-%E2%80%90-llm-%EC%9D%91%EB%8B%B5-%EB%88%84%EB%9D%BD-%EB%B0%8F-request_id-%EC%A0%84%EB%8B%AC-%EB%AC%B8%EC%A0%9C)
- [[Troubleshooting] JSON 파싱 실패](https://github.com/100-hours-a-week/20-real-wiki/wiki/%5BTroubleshooting%5D-2025%E2%80%9005%E2%80%9026-JSON-%ED%8C%8C%EC%8B%B1-%EC%8B%A4%ED%8C%A8)
- [[Troubleshooting] 뉴스 요약 및 본문 생성 실패 이슈](https://github.com/100-hours-a-week/20-real-wiki/wiki/%5BTroubleshooting%5D-2025%E2%80%9006%E2%80%9012-%EB%89%B4%EC%8A%A4-%EC%9A%94%EC%95%BD-%EB%B0%8F-%EB%B3%B8%EB%AC%B8-%EC%83%9D%EC%84%B1-%EC%8B%A4%ED%8C%A8-%EC%9D%B4%EC%8A%88)

### b. 환경 및 인프라 관련 이슈
- [[Troubleshooting] GCP 환경에서 large 임베딩 모델 OOM 에러 발생](https://github.com/100-hours-a-week/20-real-wiki/wiki/%5BTroubleshooting%5D-2025%E2%80%9005%E2%80%9001-%E2%80%90-GCP-%ED%99%98%EA%B2%BD%EC%97%90%EC%84%9C-large-%EC%9E%84%EB%B2%A0%EB%94%A9-%EB%AA%A8%EB%8D%B8-OOM-%EC%97%90%EB%9F%AC-%EB%B0%9C%EC%83%9D)
- [[Troubleshooting] FAISS 벡터스토어 로딩 시 allow_dangerous_deserialization 경고](https://github.com/100-hours-a-week/20-real-wiki/wiki/%5BTroubleshooting%5D-2025%E2%80%9005%E2%80%9001-%E2%80%90-FAISS-%EB%B2%A1%ED%84%B0%EC%8A%A4%ED%86%A0%EC%96%B4-%EB%A1%9C%EB%94%A9-%EC%8B%9C-allow_dangerous_deserialization-%EA%B2%BD%EA%B3%A0)
- [[Troubleshooting] Qwen2.5 모델 OOM 오류로 인한 양자화 모델 전환](https://github.com/100-hours-a-week/20-real-wiki/wiki/%5BTroubleshooting%5D-2025%E2%80%9005%E2%80%9012-%E2%80%90-Qwen2.5-%EB%AA%A8%EB%8D%B8-OOM-%EC%98%A4%EB%A5%98%EB%A1%9C-%EC%9D%B8%ED%95%9C-%EC%96%91%EC%9E%90%ED%99%94-%EB%AA%A8%EB%8D%B8-%EC%A0%84%ED%99%98)
- [[Troubleshooting] 불필요한 async/await 제거 및 호출 체계 단순화 ](https://github.com/100-hours-a-week/20-real-wiki/wiki/%5BTroubleshooting%5D-2025%E2%80%9005%E2%80%9008-%E2%80%90-%EB%B6%88%ED%95%84%EC%9A%94%ED%95%9C-async-await-%EC%A0%9C%EA%B1%B0-%EB%B0%8F-%ED%98%B8%EC%B6%9C-%EC%B2%B4%EA%B3%84-%EB%8B%A8%EC%88%9C%ED%99%94)

### c. 데이터 타입 및 유틸리티 함수 이슈
- [[Troubleshooting] userId 타입 불일치로 인한 API 호출 오류 ](https://github.com/100-hours-a-week/20-real-wiki/wiki/%5BTroubleshooting%5D-2025%E2%80%9005%E2%80%9028-userId-%ED%83%80%EC%9E%85-%EB%B6%88%EC%9D%BC%EC%B9%98%EB%A1%9C-%EC%9D%B8%ED%95%9C-API-%ED%98%B8%EC%B6%9C-%EC%98%A4%EB%A5%98)
- [[Troubleshooting] split_documents() 호출 시 AttributeError 발생](https://github.com/100-hours-a-week/20-real-wiki/wiki/%5BTroubleshooting%5D-2025%E2%80%9006%E2%80%9005-split_documents()-%ED%98%B8%EC%B6%9C-%EC%8B%9C-AttributeError-%EB%B0%9C%EC%83%9D)
