## 🐞 에러 내용
- async def summarize_headiline_discordnews_service(...)와 async def summarize_notice_service(...) 내에서 json.loads() 수행 시 파싱 오류 발생
- LLM 응답은 출력되지만, 문자열 내부의 제어문자(\n, \t, \r)로 인해 유효한 JSON 형식이 아니라고 판단되어 오류 발생

## 🔍 원인 분석
- LLM 응답 문자열 내부에 포함된 \n, \t, \r 등의 제어문자가 JSON 문자열로서 escape 처리되지 않음
- 기존에는 문제가 없었으나, 최근 응답 포맷 변경 또는 LLM 응답 생성 방식 및 모델 변경의 미묘한 변화로 인해 갑작스레 오류 발생

## ✅ 해결 방법
- re.sub()을 통해 문자열 내의 \n, \r, \t 제거
- .strip()을 사용해 응답 문자열 양 끝의 불필요한 공백 제거

```python
import re
import json

response = re.sub(r'(\\n|\\t|\\r|\n|\t|\r)+', '', response).strip()
parsed = json.loads(response)
```



## 회고
- 이번 문제는 LLM을 활용할 때 응답 포맷의 불안정성이 얼마나 쉽게 시스템 장애로 이어질 수 있는지를 보여준 사례였습니다.
- LLM이 출력하는 문자열을 신뢰하고 곧바로 json.loads()로 처리하던 기존 방식은 예외 상황에 취약했으며, 이를 통해 LLM 기반 시스템에선 응답 전처리 및 예외 처리 로직이 필수적임을 확인했습니다.
- 추후에는 LLM 출력 포맷을 명확히 제어하거나, escape-safe JSON 응답을 생성하는 템플릿 설계가 필요할 것으로 예상됩니다.
