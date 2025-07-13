## 🐞 에러 내용
벡터스토어 생성을 위한 스크립트 실행 중, `MarkdownHeaderTextSplitter` 객체에서 `split_documents()` 메서드를 호출하면서 다음과 같은 에러가 발생함

## 🔍 원인 분석
- `MarkdownHeaderTextSplitter`는 `split_documents()` 메서드를 제공하지 않음
- 해당 객체는 `split_text()` 메서드만 제공하며, 입력값으로 `str` 또는 `page_content`가 필요함
- 함수 내에서 잘못된 메서드 호출 및 타입 불일치로 인해 런타임 에러 발생

## ✅ 해결 방법
- `split_documents([doc])` → `split_text(doc.page_content)`로 수정
- 누적 리스트 초기화 코드(`all_splitted = []`)를 루프 밖으로 이동
- 매개변수명 `documents` → `docs`로 통일하여 내부 변수와 일치시킴

## 💡 회고
- 외부 라이브러리를 사용할 때는 해당 API의 지원 메서드와 입력 타입을 정확히 확인해야 함
- 문서 분할 함수는 다양한 입력에 유연하게 대응할 수 있도록 유틸 함수로 관리하는 것이 바람직
- 향후 라이브러리 업데이트 시에는 changelog 확인과 함께 버전 호환성 테스트를 반드시 병행할 것



