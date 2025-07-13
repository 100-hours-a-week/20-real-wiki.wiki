## 🐞 에러 내용
뉴스 요약 및 디스코드 공지 요약 기능에서  llm_generate() 함수 호출 시 request_id 인자가 누락되어 TypeError가 발생
또한, LLM 응답이 중간에 잘려 <coroutine object> 또는 불완전한 JSON 형태로 출력됨
```
TypeError: llm_generate() missing 1 required positional argument: 'request_id'
```

## 🔍 원인 분석
- 뉴스/공지 요약 기능에서는 request_id를 전달하지 않고 호출 → TypeError 발생
- LLM의 출력이 아래와 같이 스트리밍 중간에 종료되어 JSON 파싱이 실패하는 문제 발견
    <img width="371" alt="Image" src="https://github.com/user-attachments/assets/487cf5cc-8291-49a1-b4a1-b875e6acc0fe" />

- llm_generate() 함수가 내부적으로 llm.generate()의 비동기 generator (async_generator)를 사용하고 있었으나, 기존에는 첫 번째 응답만 가져오는 outputs[0].text 구조로 되어 있었음
- 스트리밍 응답이 완전히 끝나지 않았음에도 응답을 마치면서 JSON이 닫히지 않은 상태로 반환 → 파싱 오류 발생

## ✅ 해결 방법
- 뉴스 및 공지 응답 로직(call_qwen)에서 request_id 누락된 호출부에 대해 인자 추가
- llm_generate() 내 응답 수집 방식을 get_last_output() 함수로 교체하여, async for 문을 통해 마지막 응답까지 수집하도록 수정
```
async def get_last_output(agen) -> str:
    last_text = ""
    async for item in agen:
        if item.outputs and item.outputs[0].text:
            last_text = item.outputs[0].text
    return last_text
```
- 뉴스/공지 요약 기능의 LLM 응답 흐름을 안정화하고, 전체 텍스트가 반환되도록 수정
- 테스트 시 응답이 JSON으로 완전하게 반환되고, 요약/헤드라인 모두 정확히 출력되는 것을 확인
    <img width="767" alt="Image" src="https://github.com/user-attachments/assets/5a5569d6-0f3a-4f97-baa2-dbf562491208" />

- Related #71 

## 회고
- request_id와 같은 식별자는 모든 서비스 계층에서 일관되게 전달되어야 디버깅 및 로깅에서도 혼선이 줄어듦
- outputs[0].text 방식은 빠르지만 불완전한 응답을 초래할 수 있으므로, async for 루프를 사용하여 모든 응답을 수집해야 함
- FastAPI와 vLLM의 비동기 호환 문제를 고려하여, 추후에도 비동기 흐름에서는 응답 생성 종료 여부를 명확히 확인해야 함