## 🐞 에러 내용

- FastAPI 기반 챗봇 API (/api/v2/chatbots) 호출 시, userId의 타입 불일치로 인해  KeyError 또는 비정상 응답이 발생함.

## 🔍 원인 분석
- chat_service_v2.py, chat_schema_v2.py, chat_history.py 등 여러 모듈에서 userId의 타입이 일관되지 않게 정의되어 있었음.
- 이로 인해, dictionary 기반 히스토리 저장소에서 키 매칭 실패 → KeyError 유발.

## ✅ 해결 방법
- 관련 파일(chat_service_v2.py, chat_schema_v2.py, chat_history.py)에서 모든 userId 타입을 int로 통일.

## 회고
- API 레벨에서의 데이터 유효성 검증도 중요하지만, 내부 로직과의 타입 정합성 검증도 반드시 병행해야 한다.
- 현재 사용 중인 Qwen3 모델은 Qwen2.5보다 히스토리 기반 응답에 더 강력한 성능을 보이지만, 여전히 긴 히스토리 컨텍스트 처리에는 한계가 있다. → 추후 모델 교체(Qwen1.5 또는 Mistral 등) 고려 예정이다.
