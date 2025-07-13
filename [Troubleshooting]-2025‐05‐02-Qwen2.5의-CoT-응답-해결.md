
## 🐞 에러 내용

- 챗봇의 **Chain of Thought(CoT)** 제어가 되지 않아, 모델이 프롬프트를 무시하고  
  **의도하지 않은 생각의 흐름을 지속하거나**, **반복 응답 또는 무의미한 출력을 생성하는 오류가 발생했다.**

![Image](https://github.com/user-attachments/assets/d858d88a-99ae-414b-bd12-db51d3a001a9)



## 🔍 원인 분석

- LangChain의 `PromptTemplate` 또는 `ChatPromptTemplate`을 사용해 구성한 메시지를 Qwen2.5 모델에 전달할 경우,  
  **프롬프트 형식 불일치로 인해 모델이 이를 정상적으로 인식하지 못하는 문제가 발생한다.**
- 이는 Qwen2.5가 `system`, `user`, `assistant` 역할이 포함된 **ChatML 문자열 포맷만 처리 가능**하기 때문이다.
- 그러나 LangChain은 메시지를 내부적으로 `BaseMessage` 객체로 처리하기 때문에, 메시지에 `system`, `user`, `assistant` 역할을 명시하더라도, Qwen2.5가 요구하는 **ChatML 문자열로 자동 변환되지 않는다.**
- 결과적으로 LangChain 내부에서 생성된 메시지를 그대로 Qwen2.5에 전달할 경우, **형식 불일치로 인해 추론 실패 또는 비정상 출력이 발생한다.**



## ✅ 해결 방법

Qwen2.5와 정상적으로 작동하기 위해서는, LLM 호출 시 LangChain의 메시지 객체를 사용하지 말고,  
`tokenizer.apply_chat_template()`를 통해 **ChatML 형식의 문자열을 수동으로 생성하여 전달해야 한다.**

```python
# ChatML 메시지 구조를 수동으로 구성
messages = [
    {"role": "system", "content": "당신은 친절한 공지사항 전용 챗봇입니다. 반드시 한국어로 답변하세요."},
    {"role": "user", "content": "카카오테크 부트캠프 일정 알려줘."}
]

# ChatML 문자열 생성
chatml_prompt = tokenizer.apply_chat_template(
    messages,
    tokenize=False,
    add_generation_prompt=True
)
```

![Image](https://github.com/user-attachments/assets/b224fc4d-6861-42ad-9a05-cdcf83caa2ee)

## 회고

- LangChain은 강력한 프레임워크지만, 모델 특화된 형식(예: ChatML)과의 호환성에 제한이 있다.
- 앞으로는 모델의 요구 포맷(예: ChatML, PromptLayer 등)을 사전에 파악해야겠다.
- 모델 프롬프트에 집중하느라 챗봇 응답 구현 중 **모호한 입력에 대한 대응을** 완료하지 못한게 아쉽다. (예: "오늘 공지사항 알려줘" → "과정별로 상이합니다. 어떤 과정을 말씀하시는지 알려주세요.")
