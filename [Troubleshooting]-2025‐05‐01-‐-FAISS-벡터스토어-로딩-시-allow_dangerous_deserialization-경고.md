## 🐞 에러 내용
FAISS vectorstore 로드 시 allow_dangerous_deserialization=False로 인해 경고 또는 예외 발생
<br>

## 🔍 원인 분석
- LangChain의 FAISS.load_local() 함수는 안전하지 않은 역직렬화를 막기 위해 기본적으로 해당 옵션을 False로 설정
- 사내에서 생성한 인덱스가 로드 시 안전하지 않은 구조로 판단되어 경고 출력됨
<br>

## ✅ 해결 방법
- load_vectorstore() 함수 내에서 allow_dangerous_deserialization=True 명시적으로 설정
- 안전성 경고 해제 후 정상 작동 확인
<br>

## 회고
- 외부 라이브러리에서 기본적으로 보안을 어떻게 설계하는지 알 수 있었음
- 의도적인 예외 허용을 문서화하고 관리하여 외부 서비스나 배포 환경에서는 보안 설정을 엄격히 유지할 필요가 있음을 알게 됨
