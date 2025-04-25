# 🌩️ AI Wiki
이 위키는 프로젝트의 AI 모델 및 API 설계 관련 전반적인 내용을 문서화한 공간입니다. 각 섹션은 실제 구성 시 참고할 수 있도록 다이어그램, 도구, 정책 등을 포함하고 있습니다.

[AI Repository](https://github.com/100-hours-a-week/20-real-ai)
<br><br>

---
## ⚙️ 01. 모델 서빙 및 최적화 설계
1. [모델 API 설계](https://github.com/100-hours-a-week/20-real-wiki/wiki/%EB%AA%A8%EB%8D%B8-API-%EC%84%A4%EA%B3%84)
2. [모델 추론 성능 최적화](https://github.com/100-hours-a-week/20-real-wiki/wiki/%EB%AA%A8%EB%8D%B8-%EC%B6%94%EB%A1%A0-%EC%84%B1%EB%8A%A5-%EC%B5%9C%EC%A0%81%ED%99%94)
3. [서비스 아키텍처 모듈화](https://github.com/100-hours-a-week/20-real-wiki/wiki/%EC%84%9C%EB%B9%84%EC%8A%A4-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-%EB%AA%A8%EB%93%88%ED%99%94)  
4. [LangChain 기반 멀티스텝 AI 구현 검토](https://github.com/100-hours-a-week/20-real-wiki/wiki/4.-LangChain-%EA%B8%B0%EB%B0%98-%EB%A9%80%ED%8B%B0%EC%8A%A4%ED%85%9D-AI-%EA%B5%AC%ED%98%84-%EA%B2%80%ED%86%A0)
5. [RAG (Retrieval Augmented Generation) 적용 설계](https://github.com/100-hours-a-week/20-real-wiki/wiki/5.-RAG-(Retrieval-Augmented-Generation)-%EC%A0%81%EC%9A%A9-%EC%84%A4%EA%B3%84)
6. [MCP (모델 컨텍스트 프로토콜) 활용 설계](https://github.com/100-hours-a-week/20-real-wiki/wiki/6.-MCP-(%EB%AA%A8%EB%8D%B8-%EC%BB%A8%ED%85%8D%EC%8A%A4%ED%8A%B8-%ED%94%84%EB%A1%9C%ED%86%A0%EC%BD%9C)-%ED%99%9C%EC%9A%A9-%EC%84%A4%EA%B3%84)
7. [서비스 인프라 확장성과 모니터링 설계](https://github.com/100-hours-a-week/20-real-wiki/wiki/7.-%EC%84%9C%EB%B9%84%EC%8A%A4-%EC%9D%B8%ED%94%84%EB%9D%BC-%ED%99%95%EC%9E%A5%EC%84%B1%EA%B3%BC-%EB%AA%A8%EB%8B%88%ED%84%B0%EB%A7%81-%EC%84%A4%EA%B3%84)
8. [최종 통합 설계 및 회고](https://github.com/100-hours-a-week/20-real-wiki/wiki/8.-%EC%B5%9C%EC%A2%85-%ED%86%B5%ED%95%A9-%EC%84%A4%EA%B3%84-%EB%B0%8F-%ED%9A%8C%EA%B3%A0)
<br>

## 📐 02. 주요 기능
- 메인 챗봇 응답 시스템
- 뉴스 헤드라인 생성
- 위키문서 기반 뉴스 생성
- 공지사항 및 뉴스 요약
- 위키문서 기반 퀴즈 생성
<br>

## 🗓️ 03. 개발 일정

| 스프린트 | 기간               | 주요 작업 |
|----------|--------------------|------------|
| Sprint 1 | 3/31 ~ 4/10 (9일)  | - 아이디어 구상<br>- 자료조사 및 문제 정의 기반 기획서 작성<br>- 화면설계서 및 기능 정의서 작성 |
| Sprint 2 | 4/14 ~ 4/25 (9일)  | - AI 모델 검토 <br>- 기술 검토 (벡터DB, 노션 및 디스코드 연동 등)<br>- API 설계<br>- 아키텍처 초안 설계 |
| Sprint 3 | 4/28 ~ 5/9 (7일)   | - 개발 환경 및 프로젝트 세팅<br>- 모델 테스트 및 1차 배포<br>- 서비스 메인 챗봇 개발 |
| Sprint 4 | 5/12 ~ 5/23 (9일)  | - 사용자 피드백 기반 기능 보완 및 유지보수 |
| Sprint 5 | 5/26 ~ 6/13 (13일) | - 뉴스 요약 기능 구현 |
| Sprint 6 | 6/16 ~ 6/20 (4일)  | - 사용자 피드백 기반 기능 보완 및 유지보수 |
| Sprint 7 | 6/23 ~ 7/4 (9일)   | - 위키 기반 퀴즈 기능 구현 |
| Sprint 8 | 7/7 ~ 7/18 (9일)   | - 사용자 피드백 기반 기능 보완 및 유지보수<br>- 부하 테스트 |
| Sprint 9 | 7/21 ~ 8/1 (7일)   | - 유저 피드백 기반 서비스 개선 및 고도화 |
<br>