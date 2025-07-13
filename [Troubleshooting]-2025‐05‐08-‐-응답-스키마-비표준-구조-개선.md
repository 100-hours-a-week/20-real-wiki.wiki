# 2025-05-08 Pydantic 응답 스키마로 표준화되지 않아 Swagger 문서 미반영

## 🐞 에러 내용
- 기존에 Dict[str, Any] 또는 { "message": ..., "data": ... } 형태로 직접 dict 반환
- 내부 프론트엔드 및 외부 테스트 환경에서 정해진 형식과 불일치하여 파싱 실패
<br>

## 🔍 원인 분석
- FastAPI의 response_model에 명확한 Pydantic 모델이 지정되지 않음
- 응답 데이터도 명시적 Pydantic 스키마가 아닌 dict로 생성됨
<br>

## ✅ 해결 방법
- NoticeData, DiscordNewsData 등 내부 데이터 구조를 정의하는 모델 생성
- NoticeResponse, DiscordNewsResponse 등 상위 응답 모델 정의 및 message, data 필드 포함
- 각 컨트롤러에서 dict가 아닌 Pydantic 객체로 응답 래핑
- Router의 response_model을 dict → Response 모델로 변경
<br>

## 회고
- 명확한 스키마 설계는 API 테스트, 프론트 연동, 오류 디버깅 모든 과정에서 중요
- Swagger UI 자동 문서화의 강점을 살리기 위해서는 모든 요청/응답에 타입 명세 필수
- 향후 모든 API는 request/response 모델부터 정의 후 구현하는 습관 필요