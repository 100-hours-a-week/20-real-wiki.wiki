## 주요 페이지 / 컴포넌트 구조

### 1. 페이지

- `/admin/notice/form`:   어드민 공지 작성 페이지
    - 주요 기능: 공지 작성
    - 사용 컴포넌트
        - `NoticeForm` (공지 작성 폼)
        - `Button`, `PhotoPreview`, `FileItem` 등
    - 라우팅: `/admin/notice/write` → 사용자가 폼 제출 시 → `/notices/{id}`
- `/admin/notification`: 어드민이 학생에게 알림 보내는 페이지
    - 주요 기능: 알림 전송, 알림 전송 리스트
    - 사용컴포넌트
        - `NotificationForm`, `Dropdown`, `NotificationListItem`, `NotificationModal` 등
    - 데이터 로딩 시점
        - 페이지 진입 시 `GET /notifications` API 호출

### 2. 주요 컴포넌트

- `NoticeForm`
    - 역할: 공지 작성 폼
    - Props & Interface
        
        ```tsx
        interface NoticeListItemProps {
        	onSubmit: (notice: Notice) => void;
        }
        ```
        
        - `onSubmit` (required): 공지 작성 폼 제출 시 부모에게 알리는 콜백
    - 내부 상태 & 이벤트
        - 폼 제출 시 `onSubmit(notice)` 호출
    - 사용 예시
        
        ```tsx
        function NoticeFormPage() {
          const handleSubmit = (notice: Notice) => {
          };
        
          return (
            <div>
              <NoticeForm 
        	      onSubmit={handleSubmit}
              />
            </div>
          );
        };
        ```
        
    - 에러 처리 / 엣지 케이스
        - 제목 26자 초과 시 스낵바 띄움
        - 공지사항 내용 2만자 초과 시 스낵바 띄움
        - 사진 10장 초과 후 사진 버튼 클릭 시 업로드 모달을 띄우지 않고 스낵바를 띄움
        - 파일 10개 초과 후 파일 버튼 클릭 시 업로드 모달을 띄우지 않고 스낵바를 띄움
- `NotificationForm`
    - 역할: 유저에게 보내는 알림 작성 폼
    - Props & interface
        
        ```tsx
        interface NotificationForm {
        	onSubmit: (notification: Notification) => void;
        }
        ```
        
        - `onSubmit` (required): 알림 작성 폼 제출 시 부모에게 알리는 콜백
    - 내부 상태 & 이벤트
        - 받는 사람 입력 후 검색하면 `GET /notifications/users` 호출
        - 폼 제출 시 `onSubmit(notification)` 호출
    - 사용 예시
        
        ```tsx
        function NotificationFormPage() {
          const handleSubmit = (notification: Notification) => {
          };
        
          return (
            <div>
              <NotificationForm 
        	      onSubmit={handleSubmit}
              />
            </div>
          );
        };
        ```
        
    - 에러 처리 / 엣지 케이스
        - 수신자 없는 경우 전송 버튼 비활성화
        - 이미 추가된 수신자를 추가하려는 경우 추가 방지 및 스낵바 띄움
        - 내용이 없으면 전송 버튼 비활성화
        - 내용이 500자 초괴 시 입력 제한 및 스낵바 띄움

## 상태 관리 전략

- Global State (Zustand Stores)
    - 전역 상태(사이드바 펼침 여부, 글로벌 모달 열림 여부, 스낵바 등)
- Local State
    - 컴포넌트 내부 상태(작성 중인 폼 상태)
- Server Cache State
    - API 응답 데이터 캐싱(전송한 알림 리스트 등)

## **API 연동**

- 호출할 백엔드 API 목록: (백엔드 테크 스펙 참조)
    - GET /notifications: 메시지 전송 내역 목록 조회
    - POST /notifications: 메시지 전송
    - GET /notifications/users: 메세지 전송을 위한 유저 검색
    - GET /notificatios/{notificationId}: 메시지 전송 내역 상세
- API 호출 처리
    - fetch API 사용
    - 인터셉터 등의 기능을 사용하기 위해 fetch의 래퍼 함수인 fetcher 사용
    - API 요청/응답 상태에 따른 로딩 인디케이터(Spinner, Skeleton UI) 표시
    - React Query를 활용하여 중복 호출 방지, 캐시 관리, 자동 재요청 등 처리

## 라우팅

- Next.js의 File-based Routing 사용
- 인가 필요한 페이지 접근 제어(404)

## 폼 처리 및 유효성 검증

- 공지 작성 시 제목은 최대 26자, 내용은 2만자, 사진/파일은 각각 10개씩
- 메시지 전송 시 수신자는 중복일 수 없음, 메시지는 최대 500자