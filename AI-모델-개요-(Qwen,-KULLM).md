## 모델 후보군 선정 기준 및 고려 이유
모델을 검토함에 있어 아래 기준을 중심으로 모델 후보군을 구성하였으며, 이 중 Qwen2.5-14B Instruct와 KULLM3를 유력 후보로 선정하여 비교 및 테스트를 진행하였습니다.
<br><br>

### 🔍 선정 기준
| 기준 항목               | 설명 |
|--------------------------|------|
| **1. 모델 크기 대비 성능** | 7B~14B 범위 내에서 성능 효율이 우수한 모델 선호 |
| **2. GPU 호환성 (T4)**   | NVIDIA T4 기반 환경에서 실행 가능 여부 |
| **3. 양자화 가능 여부** | GGUF, GPTQ 등으로 경량화 및 배포 가능성 |
| **4. 한국어 지원**       | 한국어 instruction-following 및 응답 품질 |
| **5. 확장성**            | Streaming 출력 지원, LangChain / RAG 구조 연동 가능 여부 |
<br>

### 📝 후보 모델 비교 요약
| 항목             | Qwen2.5-14B Instruct | KULLM3 |
|------------------|----------------------|--------|
| 모델 크기         | 14B                  | 10.7B  |
| 한국어 지원       | ✅ (멀티랭귀지)        | ✅ (한국어 특화) |
| T4 호환성         | ✅                   | ✅     |
| 양자화 가능 여부 | ✅ (GGUF 다수 제공)   | 🔄 직접 변환 필요 |
| Streaming 지원   | ✅ (`TextStreamer`)   | ✅     |
| LangChain 연계   | ✅                   | ✅     |
| 라이선스         | Apache 2.0           | Apache 2.0 |
<br>

---

# Qwen2.5-14B-Instruct

[Hugging Face](https://huggingface.co/Qwen/Qwen2.5-14B-Instruct)  
<br>
[GitHub](https://github.com/QwenLM/Qwen2.5)
<br><br>

### 📌 모델 요약
- **Qwen2.5**는 알리바바에서 만든 최신 대규모 언어 모델 시리즈
- **파라미터 크기**: 0.5B ~ 72B까지 다양한 사이즈 공개
- 2.5시리즈는 다음 분야에서 특히 향상됨
    - **코딩** 및 **수학 능력** 대폭 향상 (전문 모델 활용)
    - **Instruction following** (지시 따르기) 성능 개선
    - **8K 이상 긴 텍스트 생성** 성능 향상
    - **표나 JSON 같은 구조화 데이터 이해/생성** 능력 증가
    - **시스템 프롬프트 다양성에 대한 강건함** (역할극, 조건 설정에 유리)
    - **멀티 languages 지원**: 한국어 포함 29개 언어 이상
    - **긴 문맥 지원**: 최대 128K 토큰 읽기, 최대 8K 토큰 생성

### ⚙️ 세부 정보
| 항목             | 설명                                                                 |
|------------------|----------------------------------------------------------------------|
| **타입**         | Causal Language Model (자연어 생성형)                                 |
| **학습 과정**    | 사전학습(Pretraining) + 지시응답 튜닝(Post-training)                 |
| **파라미터 수**  | 총 14.7B (비임베딩 파라미터: 13.1B)                                    |
| **레이어 수**    | 48개                                                                  |
| **어텐션 구조**  | GQA (Grouped Query Attention)<br>Q: 40개, KV: 8개                      |
| **컨텍스트 길이**| 입력: 131,072 tokens<br>생성: 최대 8,192 tokens                        |
| **아키텍처 구성**| RoPE, SwiGLU, RMSNorm, Attention QKV Bias 포함                         |

<br>

# KULLM3
[Hugging Face](https://huggingface.co/nlpai-lab/KULLM3)  
<br>
[GitHub](https://github.com/nlpai-lab/KULLM)
<br><br>

### 📌 모델 요약
- KULLM3는 고려대학교 NLP&AI 연구실에서 개발한 고성능 한국어 언어 모델
- Instruction Following 성능에서 GPT-3.5-turbo 수준에 근접
- 한국어와 영어를 모두 지원하며, 자연스러운 대화가 가능
- 공개된 한국어 특화 모델 중 최상위 성능
- Apache 2.0 라이선스로 상업적 활용 가능
- SOLAR-10.7B-v1.0 기반 파인튜닝

### ⚙️ 세부 정보

| 항목             | 설명                                                                 |
|------------------|----------------------------------------------------------------------|
| **타입**         | Causal Language Model (자연어 생성형)                                 |
| **학습 과정**    | SOLAR-10.7B 기반 파인튜닝<br>지시응답 데이터 기반 Post-training 수행     |
| **지원 언어**    | 한국어, 영어                                                         |
| **기반 모델**    | [upstage/SOLAR-10.7B-v1.0](https://huggingface.co/upstage/SOLAR-10.7B-v1.0) |
| **학습 데이터**  | vicgalle/alpaca-gpt4 + 한국어 지시 응답 데이터 (gpt 기반 + 수작업 혼합) |
| **데이터량**     | 약 66,000개 이상의 예제 사용                                           |
| **라이선스**     | Apache 2.0                                                           |
| **시스템 프롬프트** | "당신은 고려대학교 NLP&AI 연구실에서 만든 AI 챗봇입니다..." 등 고정 프롬프트 사용 |