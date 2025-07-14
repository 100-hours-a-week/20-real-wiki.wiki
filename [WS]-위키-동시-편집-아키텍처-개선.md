# Websocket 아키텍처 개선
## 기존 구조의 문제점
1. 보안 취약성
  - y-websocket-server 라이브러리는 인증 및 인가 기능을 제공하지 않음
  - 검증 없이 문서에 접근 가능해 데이터와 기능들이 외부 노출 가능성 존재

2. 비효율적인 데이터 흐름
  - 각 클라이언트마다 API 서버로 편집 내용을 전송
  - 동일 문서에 여러 사용자가 작업 중일 경우 중복 요청이 발생
  - 네트워크 리소스를 불필요하게 소모하고 서버 부하 증가
## 개선 구조
1. 커스텀 WebSocket 서버 구현
  - Node.js 기반으로 WebSocket 서버를 직접 구현
  - 클라이언트 연결 요청 시 HTTP upgrade 단계에서 JWT 기반 인증 구현

2. 중계 서버를 통한 통신 구조 간소화
  - 클라이언트는 API 서버로 직접 편집 요청을 보내지 않음
  - WebSocket 서버가 변경 이벤트 발생 시점에만 API 서버로 요청을 전송하여 불필요한 네트워크 요청 제거
  - 모든 문서 편집 데이터 흐름을 WebSocket 서버에서 통제함으로써 데이터 신뢰성 향상


## 아키텍처 구성
<img width="261" height="620" alt="Editor _ Mermaid Chart-2025-06-26-085946 1" src="https://github.com/user-attachments/assets/291d8d7b-3109-4da2-9ab3-091c6374739f" />

## 유저 흐름도
<img width="467" height="620" alt="Editor _ Mermaid Chart-2025-06-26-082640 1" src="https://github.com/user-attachments/assets/7690ebc7-d9b8-49f2-a5ab-fa9b03eae333" />
