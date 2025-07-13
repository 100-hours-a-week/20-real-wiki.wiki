## 🐞 에러 내용
intfloat/multilingual-e5-large 모델 사용 시 GCP 서버 환경에서 vectorstore 생성 도중 Out of Memory (OOM) 에러 발생
<br>

## 🔍 원인 분석
- large 모델의 파라미터 수가 많아 메모리 사용량이 급증
- vectorstore 생성 시 전체 문서 임베딩 처리 과정에서 메모리 초과 발생
<br> 

## ✅ 해결 방법
- 임베딩 모델을 intfloat/multilingual-e5-base로 교체
- base 모델은 성능은 다소 낮지만 상대적으로 메모리 사용량이 적어 안정적으로 작동
<br>

## 회고
- 배포가 우선이었기 때문에 우선 모델을 축소시키는 방향으로 갔지만, 추후 필요 시 서버 스펙 확장을 통해 향후 large 모델 재적용 가능성 열어둠
