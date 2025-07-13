## 🐞 에러 내용
- llm.invoke() 호출 시 IndexError: list index out of range 발생
- GPU OOM(Out of Memory) 현상으로 서버가 응답 중단됨
- 동시에 다수 요청 시 응답이 서로 뒤섞여 잘못된 사용자에게 전달되는 심각한 문제 발생

## 🔍 원인 분석
- LangChain 내부에서 llm.invoke() 호출 시 비동기와 동기가 혼용되어 generate() 응답 스트림이 제대로 처리되지 않음
- 비동기 제너레이터에서 응답을 기다리지 않고 list 접근을 시도하면서 IndexError가 발생
- 동시에 vLLM에서 full precision 모델을 사용할 경우 메모리 사용량이 과도하여 OOM 발생
- FastAPI 엔드포인트와 LLM 호출부에서 다수 요청을 병렬 처리할 때 응답이 섞임

## ✅ 해결 방법
- LLM 호출부 전체를 비동기 처리 일관성 확보
- FastAPI 엔드포인트 및 컨트롤러도 모두 async def 구조로 통일
- 요청마다 고유한 request_id를 생성하고 LLM 호출에 함께 전달
- 모델을 Qwen2.5-7B-Instruct의 8bit 양자화 버전으로 교체하여 메모리 부담 완화
- Related #55 

## 회고
- 단순한 응답 생성 이상으로 멀티 사용자 환경에서의 응답 정합성 유지가 매우 중요함을 실감함
- vLLM과 LangChain 연동 시 비동기 제너레이터 특성에 대한 이해 부족이 응답 꼬임과 예외 발생의 원인이었음
- FastAPI는 비동기 기반 프레임워크이므로, 내부 LLM 엔진 또한 비동기 호환이 되어야 안정적으로 작동함
- 이에 따라 vLLM에서 제공하는 권장 LLM 엔진 클래스인 AsyncLLMEngine을 기반으로 재구성하고, FastAPI의 async 라우터와 함께 응답 흐름을 설계함으로써 다중 사용자 환경에서도 안정적으로 처리할 수 있게 됨
- 양자화 모델 도입은 메모리와 응답속도 측면에서 효과적이지만, 품질 저하에 따른 대응책도 필요