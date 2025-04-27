# 배경

## 프로젝트 목표

카카오테크 부트캠프 운영에 필요한 정보를 통합 관리하기 위해, 노션과 디스코드 등 산재된 플랫폼의 데이터를 하나로 모으고, 일관된 관리 기능을 제공하는 어드민 시스템을 구축한다.

# 설계 및 기술 자료

## 주요 페이지 / 컴포넌트 구조

### 1. 페이지

- `/admin/notice/form`:   어드민 공지 작성 페이지
    - 주요 기능: 공지 작성
    - 렌더링 전략: `CSR`
    - 사용 컴포넌트
        - `NoticeForm` (공지 작성 폼)
        - `Button`, `PhotoPreview`, `FileItem`
    - 라우팅: `/admin/notice/write` → 사용자가 폼 제출 시 → `/notices/{id}`
    - 컴포넌트 배치

      <img src="https://github.com/user-attachments/assets/444062e2-5940-41eb-8b38-8cb5d18d3a9e" width="300" />

        
- `/admin/notification`: 어드민이 학생에게 알림 보내는 페이지
    - 주요 기능: 알림 전송, 알림 전송 리스트
    - 렌더링 전략: `CSR`
    - 사용컴포넌트
        - `NotificationForm` (알림 전송 Form)
        - `NotificationListItem` (알림 전송 내역 리스트 아이템)
    - 데이터 로딩 시점
        - 페이지 진입 시 `GET /notifications` API 호출
    - 컴포넌트 배치

        <img src="https://github.com/user-attachments/assets/2247bcda-bddc-4df6-b276-d68f160b8c2c" width="600" />

        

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
    - 컴포넌트 내부 상태
        
        ```tsx
        // 공지 작성 폼 상태
        const [title, setTitle] = useState('');
        const [content, setContent] = useState('');
        const [images, setImages] = useState<File[]>([]);
        const [files, setFiles] = useState<File[]>([]);
        
        // 메시지 전송 상태
        const [recipients, setRecipients] = useState<string[]>([]);
        const [message, setMessage] = useState('');
        ```
        
- Server Cache State
    - `GET /notifications`: 메시지 전송 내역 목록 조회
        - staleTime: 10분
        - gcTime: 10분
        - 메시지 전송 시 캐시 invalidate
    - `GET /notifications/users`: 메세지 전송을 위한 유저 검색
        - staleTime: 10분
        - gcTime: 10분
    - `GET /notificatios/{notificationId}`: 메시지 전송 내역 상세
        - staleTime: 5분
        - gcTime: 5분

## **API 연동**

- 호출할 백엔드 API 목록: (백엔드 테크 스펙 참조)
    - `GET /notifications`: 메시지 전송 내역 목록 조회
    - `POST /notifications`: 메시지 전송
    - `GET /notifications/users`: 메세지 전송을 위한 유저 검색
    - `GET /notificatios/{notificationId}`: 메시지 전송 내역 상세
- API 호출 처리
    - fetch API 사용
    - 인터셉터 등의 기능을 사용하기 위해 fetch의 래퍼 함수인 fetcher 사용
    - API 요청/응답 상태에 따른 로딩 인디케이터(Spinner, Skeleton UI) 표시
    - Tanstack Query를 활용하여 중복 호출 방지, 캐시 관리, 자동 재요청 등 처리

## 라우팅

- Next.js의 App Router 사용
- 인가 필요한 페이지 접근 제어(404)

## 폼 처리 및 유효성 검증

- 공지 작성 시 제목은 최대 26자, 내용은 2만자, 사진/파일은 각각 10개씩
    
    ```tsx
    function useNoticeValidation() {
      const openSnackbar = useSnackbarStore((state) => state.openSnackbar);
    
      const validateNoticeTitle = (title: string) => {
        if (title.length > 26) {
          openSnackbar('제목은 26자 이하로 작성해야 합니다.');
          return false;
        }
        return true;
      };
    
      const validateNoticeContent = (content: string) => {
        if (content.length > 20000) {
          openSnackbar('내용은 20,000자 이하로 작성해야 합니다.');
          return false;
        }
        return true;
      };
    
      const validateNoticeImages = (images: File[]) => {
        if (images.length > 10) {
          openSnackbar('사진은 최대 10개까지 첨부할 수 있습니다.');
          return false;
        }
        return true;
      };
    
      const validateNoticeFiles = (files: File[]) => {
        if (files.length > 10) {
          openSnackbar('파일은 최대 10개까지 첨부할 수 있습니다.');
          return false;
        }
        return true;
      };
    
      return {
        validateNoticeTitle,
        validateNoticeContent,
        validateNoticeImages,
        validateNoticeFiles,
      };
    }
    ```
    
- 메시지 전송 시 수신자는 중복일 수 없음, 메시지는 최대 500자
    
    ```tsx
    function useNotificationValidation() {
      const openSnackbar = useSnackbarStore((state) => state.openSnackbar);
    
      const validateRecipients = (recipients: string[]) => {
        const uniqueRecipients = new Set(recipients);
        if (uniqueRecipients.size !== recipients.length) {
          openSnackbar('수신자는 중복될 수 없습니다.');
          return false;
        }
        return true;
      };
    
      const validateNotificationContent = (message: string) => {
        if (message.length > 500) {
          openSnackbar('알림은 500자 이하로 작성해야 합니다.');
          return false;
        }
        return true;
      };
    
      return {
        validateRecipients,
        validateMessageContent,
      };
    }
    ```