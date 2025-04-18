> - [API 명세서 - 구글 시트](https://docs.google.com/spreadsheets/d/1rnoAV_rxmMhZovyEA49WCW62nsklfFJXjG45f3iZRzw/edit?usp=sharing)
<br>

## 📘 API 설계 문서를 읽기 전에 API 설계 문서를 읽기 전, **아래 사항을 확인**해 주세요:
### url 정의 

| url | 설명                              |
|------|-----------------------------------|
| v1   | MVP 버전         |
| v2   | 2차 배포 버전 |
| v3   | 3차 배포 버전 |

> 각 버전은 URI 기준(`/api/v1/...`)으로 명시하며, 하위 호환성을 고려합니다.

<br>

### 기본값 `default: -` 표기 방식

- API 문서 내에서 `default: -` 표기는 **해당 항목이 적용되지 않음**을 의미합니다.
- 향후 버전에서 기능 확장 또는 정책 변경 시 업데이트될 수 있습니다.

<br>

## 📡 엔드포인트 목록 및 기능 설명

| 기능 | Request Method | URL | Body 예시 | 설명 |
|------|----------------|-----|-----------|------|
| 챗봇 | `POST` | `/api/v1/chat` | `{ "question": "오늘 공지사항 뭐야?" }` | **필수** `question`: 사용자의 질문 (String) |
| 소통방 뉴스 헤드라인 생성 | `POST` | `/api/v1/headline` | `{ "title": "AI 기술이 드디어 인간을 넘어섰다", "content": "최근 연구에 따르면 AI의 인지 능력이..." }` | **필수** `content`: 소통방 뉴스 내용 (String)<br>**선택** `title`: 뉴스 제목 (String) |
| 위키 기반 뉴스 생성 | `POST` | `/api/v2/wikinews` | `{ "title": "river.Park(박창수)", "content": "# 1. 정보 \\n - 기수: 2기 - 부서: 20조 레알 ..." }` | **필수** `title`: 위키 문서 제목 (String)<br>**필수** `content`: 위키 문서 본문 (String) |
| 공지 및 뉴스 요약 | `POST` | `/api/v2/summary` | `{ "title": "파이널 프로젝트 팀 매칭 안내", "content": "파이널 프로젝트 팀 매칭 안내 @everyone \\n 카테부 여러분, 안녕하세요!..." }` | **필수** `content`: 공지/뉴스 전체 내용 (String)<br>**선택** `title`: 제목 (String) |
| 위키 기반 퀴즈 생성 | `POST` | `/api/v3/wikiquiz` | `{ "title": "river.Park(박창수)", "content": "# 1. 정보 \\n - 기수: 2기 - 부서: 20조 레알 ..." }` | **필수** `title`: 위키 문서 제목 (String)<br>**필수** `content`: 문서 본문 (String) |
<br>

---

## 📡 LLM 챗봇 응답 API

### 🔹 Endpoint
- **Method**: `POST`
- **Path**: `/api/v1/chat`
- **기능**: LLM 기반 챗봇 응답 반환


---

### 📥 Request Body

| Name     | Type   | Mandatory | Default | Description                |
|----------|--------|-----------|---------|----------------------------|
| question | String | ✅        | -       | 사용자가 AI에게 전달하는 질문 |

#### 🧪 Sample
```json
{
  "question": "휴가 신청하는 방법을 알려줘."
}
```

---

### 📤 Response Body

| Name   | Type   | Description       |
|--------|--------|-------------------|
| answer | String | AI가 생성한 응답 |

#### ✅ Sample
```json
{
  "answer": "휴가 신청하는 방법은 ..."
}
```

---

### 📊 Result Codes

| 상태 코드 | 설명           | 응답 예시 |
|-----------|----------------|-----------|
| 200       | 성공            | `{ "answer": "휴가 신청하는 방법은 ..." }` |
| 400       | 잘못된 요청     | `{ "error": "질문 내용이 비어 있습니다." }` |
| 500       | 서버 내부 오류 | `{ "error": "서버 내부 오류가 발생했습니다. 관리자에게 문의해주세요." }` |



<br><br>

---

## 📡 소통방 뉴스 헤드라인 생성 API

### 🔹 Endpoint
- **Method**: `POST`
- **Path**: `/api/v1/headline`
- **기능**: 소통방 내용 기반 관심을 끌 수 있는 뉴스 헤드라인 생성
- **비고**: 버전2부터는 위키문서 기반 뉴스 생성 예정으로, 해당 API는 버전1에서만 사용

---

### 📥 Request Body

| Name     | Type   | Mandatory | Default | Description                |
|----------|--------|-----------|---------|----------------------------|
| title | String |        | -       | 소통방 Message 제목 |
| content | String | ✅        | -       | 소통방 Message 내용 |

#### 🧪 Sample
```json
{
  "title": "AI 기술이 드디어 인간을 넘어섰다",
  "content": "최근 연구에 따르면 AI의 인지 능력이 특정 테스트에서 인간을 능가했다고 보고되었다. 이에 대한 전문가들의 논의가 활발하다."
}
```

---

### 📤 Response Body

| Name   | Type   | Description       |
|--------|--------|-------------------|
| headline | String | 생성된 뉴스 헤드라인 |

#### ✅ Sample
```json
{
  "headline": "AI가 인간을 이겼다고? 이제 출근도 AI가 대신 좀 해줘라!"
}
```

---

### 📊 Result Codes

| 상태 코드 | 설명           | 응답 예시 |
|-----------|----------------|-----------|
| 200       | 성공            | `{ "headline": "AI가 인간을 이겼다고? 이제 출근도 AI가 대신 좀 해줘라!" }` |
| 400       | 잘못된 요청     | `{ "error": "뉴스 내용이 비어 있습니다." }` |
| 500       | 서버 내부 오류 | `{ "error": "서버 내부 오류가 발생했습니다. 관리자에게 문의해주세요." }` |

<br><br>

---

## 📡 위키 기반 뉴스 생성

### 🔹 Endpoint
- **Method**: `POST`
- **Path**: `/api/v2/wikinews`
- **기능**: 위키 문서 기반 뉴스 본문 및 헤드라인 생성

---

### 📥 Request Body

| Name     | Type   | Mandatory | Default | Description                |
|----------|--------|-----------|---------|----------------------------|
| title | String |  ✅      | -       | 위키 문서 제목 |
| content | String | ✅        | -       | 위키 문서 본문 |

#### 🧪 Sample
```json
{
  "title": "river.Park(박창수)",
  "content": "# 1. 정보 \n - 기수: 2기 - 부서: 20조 레알 ..."
}
```

---

### 📤 Response Body

| Name   | Type   | Description       |
|--------|--------|-------------------|
| date | String | 생성 날짜 |
| headline | String | 생성된 뉴스 헤드라인 |
| news_content | String | 생성된 뉴스 본문 |

#### ✅ Sample
```json
{
  "date": "2025-04-15",
  "headline": "20조 리버가 101가지를 사랑한다는 그것은 ...",
  "news_content": "한강의 낭만을 노래하는 밴드부 보컬 겸 기타리스트, ‘리버블라블라’로 감성을 물들이다...."
}
```

---

### 📊 Result Codes

| 상태 코드 | 설명           | 응답 예시 |
|-----------|----------------|-----------|
| 200       | 성공            | `{ "date": "2025-04-15", "headline": "20조 리버가 101가지를 사랑한다는 그것은 ...", "news_content": "한강의 낭만을 노래하는 밴드부 보컬 겸 기타리스트, ‘리버블라블라’로 감성을 물들이다...." }` |
| 400       | 잘못된 요청     | `{ "error": "요청 본문이 비어 있습니다." }` |
| 500       | 서버 내부 오류 | `{ "error": "서버 내부 오류가 발생했습니다. 관리자에게 문의해주세요." }` |


<br><br>

---

## 📡 텍스트 요약

### 🔹 Endpoint
- **Method**: `POST`
- **Path**: `/api/v2/summary`
- **기능**: 뉴스 및 공지사항 요약

---

### 📥 Request Body

| Name     | Type   | Mandatory | Default | Description                |
|----------|--------|-----------|---------|----------------------------|
| title | String |        | -       | 공지 및 뉴스 제목 |
| content | String | ✅        | -       | 공지 및 뉴스 본문 |

#### 🧪 Sample
```json
{
	"title" : "파이널 프로젝트 팀 매칭 안내",
	"content" : "파이널 프로젝트 팀 매칭 안내 @everyone \n 카테부 여러분, 안녕하세요!..."
}
```

---

### 📤 Response Body

| Name   | Type   | Description       |
|--------|--------|-------------------|
| summary | String | 간단한 요약 |

#### ✅ Sample
```json
{
  "summary " : "- 불참자는 연락을 남기라고 한다. \n - 첨부파일 확인 필요."
}
```

---

### 📊 Result Codes

| 상태 코드 | 설명           | 응답 예시 |
|-----------|----------------|-----------|
| 200       | 성공            | `{ "summary": "- 불참자는 연락을 남기라고 한다. \n - 첨부파일 확인 필요." }` |
| 400       | 잘못된 요청     | `{ "error": "content 필드가 누락되었거나 비어 있습니다." }` |
| 500       | 서버 내부 오류 | `{ "error": "AI 서버 처리 실패. 잠시 후 다시 시도해주세요." }` |

<br><br>

---

## 📡 퀴즈 생성

### 🔹 Endpoint
- **Method**: `POST`
- **Path**: `/api/v3/wikiquiz`
- **기능**: 위키 문서 기반 퀴즈 생성



---

### 📥 Request Body

| Name     | Type   | Mandatory | Default | Description                |
|----------|--------|-----------|---------|----------------------------|
| title | String | ✅        | -       | 위키 문서 제 |
| content | String | ✅        | -       | 위키 문서 본문 |

#### 🧪 Sample
```json
{
  "title": "river.Park(박창수)",
  "content": "# 1. 정보 \n - 기수: 2기 - 부서: 20조 레알 ..."
}
```

---

### 📤 Response Body

| Name   | Type   | Description       |
|--------|--------|-------------------|
| question | String | 퀴즈 문제 |
| answer | List<String> | 퀴즈 정답 |

#### ✅ Sample
```json
{
  "question": "river의 식성은?",
  "answer": ["탄수화물", "밥", "면"]
}
```

---

### 📊 Result Codes

| 상태 코드 | 설명           | 응답 예시 |
|-----------|----------------|-----------|
| 200       | 성공            | `{ "question": "river의 식성은?", "answer": "탄수화물" }` |
| 400       | 잘못된 요청     | `{ "error": "content 필드가 누락되었거나 비어 있습니다." }` |
| 500       | 서버 내부 오류 | `{ "error": "AI 서버 처리 실패. 잠시 후 다시 시도해주세요." }` |


<br>
