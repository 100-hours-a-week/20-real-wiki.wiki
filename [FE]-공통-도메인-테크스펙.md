# **배경**

## 프로젝트 목표

사이드바, 헤더, 모달 등 전역에서 재사용되는 공통 UI 컴포넌트를 표준화한다.
각 페이지 별 렌더링 방식을 구성하고 캐싱과 전역 상태 관리를 통해 프론트엔드 성능을 개선한다.

# 설계 및 기술 자료

## 주요 페이지/ 컴포넌트 구조

### 1. 페이지

- `공통 사항`
    - 사용 컴포넌트
        - `Header`: 헤더(랜딩, 로그인, 관리자 승인대기 페이지를 제외한 모든 페이지에 적용)
        - `NotificationDropdown`: 알림 목록 Popover
        - `Sidebar`: 사이드바(랜딩, 로그인, 관리자 승인대기 페이지를 제외한 모든 페이지에 적용)
        - `Snackbar`: 글로벌 스낵바
        - `Modal`: 글로벌 모달
    - 세부 동작
- `/`: 랜딩 페이지
    - 렌더링 전략: `SSG` - 거의 변경되지 않음
    - 사용 컴포넌트
        - `ChatItem` (상대의 채팅 아이템)
        - `MyChatItem` (내 채팅 아이템)
        - `Button`
    - 라우팅
        - `/` → (서비스 사용하러 가기 클릭 시) → `/home`
- `/home`: 홈 페이지
    - 렌더링 전략: `SSR`
    - 사용 컴포넌트
        - `HomeChatBot` (홈 - 챗봇 섹션)
        - `HomeBoxItem` (홈 - 오늘의 퀴즈/위키 박스 아이템)
        - `HomeSectionHeader` (홈 - 각 섹션의 헤더. 제목과 더보기 버튼)
        - `Carousel` (홈 - 뉴스 캐러솔)
        - `HomeNoticeList` (홈 - 공지 리스트)
    - 라우팅
        - `/home` → 로그인이 안된 상태에서 모든 상호 작용 시 → `/login`
        - `/home` → 로그인은 됐지만, 관리자 승인 대기상태에서 모든 상호 작용 시 → `/login/pending-approval`
        - `/home` → 챗봇 질문 버튼 클릭 시→ `/chatbot`
        - `/home` → 오늘의 퀴즈 클릭 시 → `/quiz`
        - `/home` → 위키 클릭 시 → `/wiki/main`
        - `/home` → 뉴스 더보기 클릭 시 → `/news`
        - `/home` → 최신 뉴스 각 아이템 클릭 시 → `/news/{id}`
        - `/home` → 공지사항 더보기 클릭 시 → `/notices`
        - `/home` → 공지사항 각 아이템 클릭 시 → `/notices/{id}`
    - 데이터 로딩 시점
        - 페이지 진입 시
            - `GET /news` API 호출
            - 로그인/관리자 승인이 되어있다면
                - `GET /notices` API 호출
                - `GET /users/notices/unread`, `GET /users/notifications/unread` API 호출(해당 API는 MVP단계에선 API 호출로, 추후 고도화 시 소켓 통신 적용)
    - 컴포넌트 배치
        
      <img src="https://github.com/user-attachments/assets/76fc176d-c41e-4313-850c-de0ab7975c98" width="300" />

        
- `/login`: 로그인 페이지
    - 렌더링 전략: `SSG`
    - 사용 컴포넌트
        - `KakaoLoginButton` (카카오 로그인 버튼)
    - 라우팅
        - `/login` → 로그인 성공 시 → `/home`
        - `/login` → 로그인 성공 했지만, 관리자 승인 대기 상태의 경우 → `/login/pending-approval`
- `/login/pending-approval`: 회원가입 완료 후 관리자 승인 대기 페이지
    - 렌더링 전략: `SSG`
    - 라우팅
        - `/login/pending-approval` → 다른 계정으로 로그인 클릭 시 → `/login`

### 2. 주요 컴포넌트

- `Header`: 헤더 컴포넌트
    - 개요
        - 랜딩, 로그인, 관리자 승인대기 페이지를 제외한 모든 페이지 상단에 보여짐
        - 사이드바 버튼, 서비스 명+로고, 알림 버튼 포함
    - 내부 상태 & 이벤트
        - 좌측 메뉴 버튼 클릭 시 사이드바 열기 - `useSidebarStore`
        - 제목(서비스 명) 클릭 시 `/home`으로 라우팅 (MVP단계에선 `/chatbot`으로)
        - 안 읽은 알림이 존재하는 경우 우측 알림 버튼에 배지가 보여짐
        - 우측 알림 버튼 클릭 시 알림 드롭다운 보여짐 - `useNotificationStore`
- `NotificationDropdown` : 알림 드롭다운 컴포넌트
    - 개요
        - 헤더에서 알림 버튼 클릭 시 해당 버튼 좌측하단에 보여질 드롭다운 컴포넌트
    - 내부 상태 & 이벤트
        - 공지 버튼 클릭 시 `useNotificationStore`에서 안 읽은 공지 리스트를 가져옴
        - 알림 버튼 클릭 시 `useNotificationStore`에서 안 읽은 알림 리스트를 가져옴
        - 모두 읽음 처리 버튼 클릭 시 `GET users/notifications/read` API 호출
        - 공지 아이템 클릭 시 `/notices/{id}`로 라우팅
        - 알림 아이템 클릭 시 `/notifications/{id}`로 라우팅
- `Sidebar`: 사이드바 컴포넌트
    - 개요
        - 화면 좌측에 띄울 사이드바 컴포넌트
    - 내부 상태 & 이벤트
        - 어드민 여부에 따라 어드민 메뉴를 보여줌 - `useUserStore`
        - 각 아이템 클릭 시 해당 페이지로 라우팅
- `Snackbar`: 글로벌 스낵바
    - 개요
        - 전역적으로 띄울 스낵바 컴포넌트
    - 내부 상태 & 이벤트
        - `useSnackbarStore`에 따라 open/close
        - 3초간 띄워지고, 사라짐
- `Modal`: 글로벌 모달
    - 개요
        - 전역적으로 띄울 모달 컴포넌트
    - 내부 상태 & 이벤트
        - `useModalStore`에 따라 open/close
- `Carousel` : 캐러솔 컴포넌트
    - 개요
        - 홈 화면에서 최신 뉴스를 캐러솔 형태로 보여주는 컴포넌트
    - Props & Interface
        
        ```tsx
        interface CarouselItem {
          id: number
          imageUrl: string
          title: string
          onClick: (id: number) => void
        }
        
        interface CarouselProps {
          items: CarouselItem[]
          autoPlay?: boolean
          interval?: number
          showDots?: boolean
          showArrows?: boolean
          className?: string
        }
        ```
        
    - 내부 상태 & 이벤트
        - `currentIndex`
            - 현재 보여주고 있는 슬라이드의 위치를 나타냄
        - `autoPlayTimer`
            - `autoPlay`가 true일 때, `interval` 간격으로 슬라이드를 자동 전환하기 위한 타이머
        - `onClick`
            - 각 아이템 클릭 시 호출. 부모에게 콜백하여 해당 요소 상세로 라우팅
        - `handleNext`/`handlePrev`
            - 다음/이전 슬라이드로 이동
    - 사용 예시
        
        ```tsx
        <Carousel
          items={carouselItems}
          autoPlay
          interval={4000}
          showDots
          showArrows
          className="rounded-xl shadow-md"
        />
        ```
        
- `HomeNoticeList` : 홈 공지 리스트 컴포넌트
    - 개요
        - 홈 화면에서 공지사항 리스트를 보여주는 컴포넌트
    - Props & Interface
        
        ```tsx
        export interface NoticeItem {
          id: number
          title: string
          onClick: (id: number) => void
        }
        
        export interface HomeNoticeListProps {
          notices: NoticeItem[]
          className?: string
        }
        
        ```
        
    - 내부 상태 & 이벤트
        - 각 아이템 클릭 시 onClick(id) 호출하여 부모에게 콜백하여 해당 요소 상세로 라우팅
    - 사용 예시
        
        ```tsx
        <HomeNoticeList notices={notices} />
        ```
        

## 상태 관리 전략

- Global State(Zustand Stores)
    - `useSidebarStore` - 사이드바 열림 여부
        
        ```tsx
        interface SidebarStore {
        	isOpen: boolean
        	closeSidebar: () => void
        	openSidebar: () => void
        }
        ```
        
    - `useNotificationStore` - 드롭다운 열림 여부
        
        ```tsx
        interface NotificationStore {
          isOpen: boolean
          openDropdown: () => void
          closeDropdown: () => void
        }
        ```
        
    - `useUserStore` - 로그인 여부, 닉네임, 권한 등
        
        ```tsx
        interface UserStore {
        	isLogin: boolean
        	setIsLogin: (isLogin: boolean) => void
        	nickname: string
        	setNickname: (nickname: string) => void
        	role?: 'PENDING' | 'USER' | 'ADMIN'
        	setRole: (role: 'PENDING' | 'USER' | 'ADMIN') => void
        }
        ```
        
    - `useSnackbarStore` - 스낵바 보임 여부
        
        ```tsx
        interface SnackbarItem {
        	message: string
        	type: 'success' | 'error' | 'info'
        }
        
        interface SnackbarStore {
        	currentSnackbar: SnackbarItem | null
        	showSnackbar: (snackbar: SnackbarItem) => void
        	clearSnackbar: () => void
        }
        
        ```
        
    - `useModalStore` - 모달 보임 여부
        
        ```tsx
        type ModalType = 'CONFIRM' | 'ALERT' | null
        
        interface ModalProps {
          title: string
          description?: string
          confirmText?: string
          cancelText?: string
          onConfirm?: () => void
          onCancel?: () => void
        }
        
        interface ModalStore {
          isOpen: boolean
          modalType: ModalType
          modalProps: ModalProps
          openModal: (type: ModalType, props: ModalProps) => void
          closeModal: () => void
        }
        ```
        
- Server Cache State (Tanstack Query)
    - 안 읽은 공지/알림 목록 `GET /users/notices/unread`, `GET /users/notifications/unread`
        - staleTime: 0
        - gcTime: 1분
        - refetchInterval: 1분
    - 최신 뉴스 목록 조회  `GET /news`
        - staleTime: 10분
        - gcTime: 10분
    - 최신 공지 목록 조회 `GET /notices`
        - staleTime: 30초
        - gcTime: 5분

## **API 연동**

- 호출할 백엔드 API 목록
    - `GET /users/notices/unread`: 안 읽은 공지 목록 조회
    - `GET /users/notifications/unread` : 안 읽은 알림 목록 조회
    - `POST /users/notices/read`: 안 읽은 공지 모두 읽음 처리
    - `GET /users/notifications/read` : 안 읽은 알림 모두 읽음 처리
    - `GET /news` : 최신 뉴스 목록 조회
    - `GET /notices` : 최신 공지 목록 조회
    - `GET /oauth/{provider}` : 로그인
    - `POST /users/logouy`: 로그아웃
    - `DELETE /users`: 회원 탈퇴
- API 호출 처리
    - fetch API 사용
    - 인터셉터 등의 기능을 사용하기 위해 fetch의 래퍼 함수인 fetcher 사용
    - API 요청/응답 상태에 따른 로딩 인디케이터(Spinner, Skeleton UI) 표시
    - Tanstack Query를 활용하여 중복 호출 방지, 캐시 관리, 자동 재요청 등 처리

## 라우팅

- Next.js의 App Router 사용
- 인가 필요한 페이지 접근 제어(404)