# 1. 폴더 구조

```markdown
choon-assistant/
├── public/
│   ├── fonts/              # 웹폰트 파일
│   └── images/             # 공용 이미지 파일
│
├── src/
│   ├── app/                # Next.js App Router 라우팅 구성. feature의 페이지 가져옴
│   │   └── layout.tsx
│   │   └── page.tsx
│
│   ├── features/           # 기능 단위 디렉토리
│   │   ├── wiki/           
│   │   │   ├── components/ # 기능 관련 컴포넌트
│   │   │   ├── hooks/      # 기능 관련 커스텀 훅
│   │   │   ├── api/        # 기능 관련 API 함수
│   │   │   ├── pages/      # 기능 관련 페이지 컴포넌트
│   │   │   ├── types/      # 기능 관련 타입 정의
│   │   │   ├── constants/  # 기능 관련 상수
│   │   │   └── utils/      # 기능 관련 유틸 함수
│   │
│   ├── components/         # 전역 재사용 컴포넌트
│   ├── hooks/              # 전역 커스텀 훅
│   ├── utils/              # 전역 유틸 함수
│   ├── types/              # 전역 타입
│   ├── constants/          # 전역 상수
│   ├── store/              # 전역 상태
└   └── styles/             # 전역 스타일
```

# 2. 반응형 디자인 지원 전략

- 기본 레이아웃은 모바일 기준으로 설계한다.
- PC Web 환경에서도 모바일 너비(최대 430px)로 고정하여 표시한다.
- PC Web의 여백은 배경색 또는 이미지로 자연스럽게 채운다.
- 추가적인 디바이스별 분기 대응은 하지 않는다.

# 3. 코드 컨벤션

- 언어: Typescript
- 컴포넌트 작성 방식: 함수형 컴포넌트 사용
- 네이밍 규칙
    - ts 및 기타 파일/폴더: `camelCase`
    - 컴포넌트 파일(tsx)명: `PascalCase`
    - 컴포넌트/타입/인터페이스: `PascalCase`
    - 변수/함수: `camelCase`
    - 상수: `UPPER_CASE`
- import 순서
    1. 외부 라이브러리 (ex. react, next, zustand 등)
    2. 공용 모듈 (ex. `@/hooks`, `@/components`, `@/utils`)
    3. 로컬 파일
- Props는 별도 `Props` 타입으로 분리해서 선언

# 4. Formatting

- 코드 포매터: Prettier 사용
- Lint 툴: ESLint 사용
- Prettier 설정
    - 세미콜론: 항상 추가
    - 따옴표: 싱글 쿼트
    - 탭 너비: 2칸
    - 후행 쉼표 항상 추가
    - 한 줄은 최대 120자
    - JSX는 항상 닫는 태그 사용
    - 줄바꿈: LF
    
    ```tsx
    {
      "semi": true,
      "singleQuote": true,
      "tabWidth": 2,
      "trailingComma": "all",
      "printWidth": 120,
      "arrowParens": "always",
      "endOfLine": "lf"
    }
    ```
    
- 자동 포맷팅: Git Hooks(Husky)로 커밋 전 포맷팅 자동 적용

# 5. 브라우저 호환성

- Tailwind v4의 호환성을 따름
    - Chrome 111 (2023.03)
    - Safari 16.4 (2023.03)
    - Firefox 128 (2024.07)

# 6. Polyfill 전략

- 설정한 브라우저 호환성 기준은 글로벌 기준 약 91% 이상의 점유율을 보인다.
    - 카카오테크 부트캠프 사용자들은 IT 관련 직무 종사자로 구성되어 있으며, 최신 브라우저 사용 비율이 높을 것으로 예상된다.
- 이에 따라, 지원 대상 브라우저 이하 버전에 대한 별도 Polyfill 적용은 진행하지 않는다.

# 7. SEO

- SEO는 아래 페이지에 대해서만 고려. 그 외의 페이지는 정보 노출로 크롤링 금지
    - 랜딩 페이지: `/`
    - 홈 페이지: `/home`
- 필수 메타태그 설정
    
    ```tsx
    <title>페이지 제목</title>
    <meta name="description" content="페이지 설명" />
    <meta property="og:title" content="페이지 제목" />
    <meta property="og:description" content="페이지 설명" />
    <meta property="og:type" content="website" />
    <meta property="og:url" content="https://xxx.com/page" />
    <meta property="og:image" content="https://xxx.com/xxx.png" />
    ```
    
- robots.txt
    - 랜딩 페이지, 홈 페이지 제외 크롤링 금지
    
    ```tsx
    User-agent: *
    Disallow: /
    Allow: /$
    Allow: /home
    Sitemap: https://xxx.com/sitemap.xml
    ```
    

# 8. 테스트 방법

- Unit Test
    - Jest + React Testing Library 사용
    - 컴포넌트, 함수 단위로 테스트
- Storybook
    - 모든 UI 컴포넌트는 Storybook에 작성한다
    - Visual Test 및 UI 개발 독립성 확보
- 자동화
    - PR 생성 시 CI 파이프라인(Jest 테스트, Lint 검사) 자동 실행