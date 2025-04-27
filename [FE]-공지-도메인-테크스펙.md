# 배경

## 프로젝트 목표

사용자에게 카카오테크 부트캠프와 관련된 중요한 소식들을 취합하여 전달하기 위해,
페이지네이션 기반의 공지 목록을 구현하고, 정적/동적 렌더링 전략을 적절히 분리하여 초기 로딩 속도를 개선한다.

# 설계 및 기술 자료

## 주요 페이지 / 컴포넌트 구조

### 1. 페이지

- `/notices`: 공지 리스트 페이지
    - 주요 기능: 공지 목록
    - 사용 컴포넌트
        - `NoticeListItem` (공지 리스트 아이템)
        - `LoadingIndicator` (무한 스크롤 시 사용)
    - 데이터 로딩 시점
        - 페이지 진입 시 `GET /notices` API 호출
        - 게시글을 스크롤하여 페이지네이션. `GET /notices` API 호출
    - 라우팅: `/notices` → 사용자가 공지 아이템 클릭 시 → `/notices/{id}`
    - 컴포넌트 배치
        
      <img src="https://github.com/user-attachments/assets/837e5373-8397-4168-b840-be0f95d0a2f3" width="300" />

        
- `/notices/{id}`: 공지 상세 페이지
    - 주요 기능: 공지 상세
    - 사용컴포넌트
        - `PostDetail` (게시글 상세)
        - `PostHeader` (게시글 상세 중 제목과 같은 정보와 요약)
        - `MarkdownViewer` (게시글 본문 - 마크다운)
        - `PostCommentList` (게시글 댓글 리스트)
        - `PostCommentItem` (게시글 댓글 아이템)
        - `Carousel`, `LoadingIndicator`, `Button`, `IconButton`, `Input`
    - 데이터 로딩 시점
        - 페이지 진입 시 `GET /notices/{id}`, `GET /notices/{id}/comments` API 호출
        - 댓글을 스크롤하여 페이지네이션. `GET /notices/{id}/comments` API 호출
    - 컴포넌트 배치
        
      <img src="https://github.com/user-attachments/assets/8df7a381-9a38-4895-ad45-c120e1e2c3fe" width="300" />
        

### 2. 주요 컴포넌트

- `NoticeListItem`
    - 역할: 공지 리스트 아이템 렌더링
    - 렌더링 전략
        - 무한 스크롤을 사용하기 위해 CSR 사용
    - Props & Interface
        
        ```tsx
        interface NoticeListItemProps {
        	id: number;
        	title: string;
        	author: string;
        	platform: 'DISCORD' | 'NOTION';
        	userRead: boolean;
        	onClick: (id: number) => void;
        }
        ```
        
        - `id` **(required)**:  공지 식별자
        - `title` **(required)**:  공지 제목
        - `author` **(required)**: 공지 작성자 이름
        - `platform` (required): 공지의 출처 플랫폼
        - `userRead` **(required)**: 유저의 공지 조회 여부
        - `onClick` **(required)**: 아이템 클릭 시 부모에게 알리는 콜백. 공지 상세로 라우팅
    - 내부 상태 & 이벤트
        - 아이템 클릭 시 `onTap(id)` 호출
    - 사용 예시
        
        ```tsx
        function NoticeList({ notices }: NoticeListItemProps) {
          const router = useRouter();
        
          const handleClick = (id: number) => {
            router.push(`/notice/${id}`);
          };
        
          return (
            <div>
              {notices.map((post) => (
                <NoticeListItem
                  key={post.id}
                  id={post.id}
                  title={post.title}
                  author={post.author}
                  platform={post.platform}
                  userRead={post.userRead}
                  onClick={handleClick}
                />
              ))}
            </div>
          );
        };
        ```
        
    - 에러 처리 / 엣지 케이스
        - `platform` 값이 없거나, 정의된 항목 중 없는 경우 보여주지 않음
        - author 값이 없는 경우, helper.ryan(헬퍼라이언) 으로 통일
    - Storybook
        - Default: 일반적인 케이스
        - Long Title: 긴 제목을 가진 경우
- `PostDetail`
    - 역할: 공지 상세내용 렌더링
    - 렌더링 전략
        - 게시글 본문의 경우 변경이 잘 일어나지 않아 SSG로 렌더링
    - Props & interface
        
        ```tsx
        interface PostDetailProps {
          id: number;
          title: string;
          author: string;
          summary?: string;
          content: string;
          userRead: boolean;
          createdAt: string;
        }
        ```
        
        - `id` **(required)**:  공지 식별자
        - `title` **(required)**: 공지 제목
        - `author` **(required)**: 공지 작성자
        - `summary` (optional): 공지 요약
        - `content` **(required)**: 공지 내용
        - `userRead` **(required)**: 유저의 공지 조회 여부
        - `createdAt` **(required)**: 공지 생성일
    - 내부 상태 & 이벤트
        - 좋아요 버튼 클릭 시 좋아요 토글 후 POST /notices/{id}/likes API 호출
    - 사용 예시
        
        ```tsx
        <PostDetail
          id={1}
          title="5시 30분 워크스페이스 구두 안내"
          author="void.yeon(연시왼)/강사"
          summary="summary"
          content="content"
          userRead={true}
          createdAt="2025.4.3"
        />
        ```
        
    - 에러 처리 / 엣지 케이스
        - summary가 없을 경우 요약 부분을 보여주지 않음
        - createdAt이 유효한 날짜 포맷이 아닌 경우 포맷 없이 출력
        - 좋아요 버튼 토클 API 호출 시 response가 오는 동안 버튼 클릭 방지
        - 좋아요 버튼 토클 API 호출 실패 시 버튼 토글 롤백
    - Storybook
        - Default: 일반적인 케이스
        - No Summary: 요약 부분이 없는 경우
- `PostCommentItem`
    - **역할**: 게시글 상세 화면에서 댓글 아이템을 렌더링
    - 렌더링 전략
        - 무한 스크롤을 사용하기 위해 CSR 사용
    - Props & Interface
        
        ```tsx
        interface PostCommentItemProps {
          userProfileUrl: string;
          author: string;
          content: string;
          createdAt: string;
          onDelete?: () => void;
        }
        
        ```
        
        - `userProfileUrl` **(required)**: 댓글 작성자의 프로필 이미지 URL
        - `author` **(required)**: 댓글 작성자 닉네임 또는 이름
        - `content` **(required)**: 댓글 본문 내용
        - `createdAt` **(required)**: 댓글 작성 일자
        - `onDelete` (**optional**): 댓글 삭제 버튼 클릭 시 호출되는 콜백 함수
    - 내부 상태 & 이벤트
        - 본인 게시글의 경우 삭제 버튼이 보이며 삭제 버튼 클릭 시 `DELETE /notice/{id}/comments/{id}` API 호출
    - 에러 처리 / 엣지 케이스
        - userProfileUrl에서 이미지를 못 불러오는 경우 대체 이미지 사용
        - onDelete가 없는 경우 삭제 버튼 숨김
    - Storybook
        - Default: 일반적인 케이스
        - With Delete: 본인 댓글이 아니라 삭제 버튼이 없는 경우
        - Long Content: 댓글 내용이 긴 경우

## 상태 관리 전략

- Storage State(Zustand Persist)
    - 유저의 공지 조회 여부
        
        ```tsx
        interface ReadNoticeStore {
          readNoticeIds: Set<number>; // 읽은 공지 id를 저장
          markAsRead: (id: number) => void;
          hasRead: (id: number) => boolean;
          clearReadNotices: () => void;
        }
        ```
        
- Local State
    - 컴포넌트 내부 상태
        
        ```tsx
        // 좋아요 토글 상태
        const [isLiked, setIsLiked] = useState(false);
        
        // 공지 리스트 페이지네이션 상태
        const [noticesPagination, setNoticesPagination] = useState<{
          nextCursor: number | null;
          hasNext: boolean;
        }>({
          nextCursor: null,
          hasNext: true,
        });
        
        // 댓글 리스트 페이지네이션 상태
        const [commentPagination, setCommentPagination] = useState<{
          nextCursor: number | null;
          hasNext: boolean;
        }>({
          nextCursor: null,
          hasNext: true,
        });
        ```
        
- Server Cache State
    - 최신 공지 목록 조회 `GET /notices`
        - staleTime: 30초
        - gcTime: 5분
    - 공지 상세 조회 `GET /notices/{newsId}`
        - staleTime: 5분
        - gcTime: 5분
    - 공지 댓글 목록 `GET /notices/{newsId}/comments`
        - staleTime: 10초
        - gcTime: 5분
- 호출할 백엔드 API 목록: (백엔드 테크 스펙 참조)
    - `GET /notices`: 공지 최신순 목록 조회
    - `GET /notices/{noticeId}`: 공지 상세 조회
    - `GET /notices/{noticeId}/comments`: 공지 댓글 리스트 조회
    - `DELETE /notices/{noticeId}/comments/{commentId}`: 공지 댓글 삭제
    - `PUT /notices/{noticeId}/likes`: 공지 좋아요 토글
- API 호출 처리
    - fetch API 사용
    - 인터셉터 등의 기능을 사용하기 위해 fetch의 래퍼 함수인 fetcher 사용
    - API 요청/응답 상태에 따른 로딩 인디케이터(Spinner, Skeleton UI) 표시
    - Tanstack Query를 활용하여 중복 호출 방지, 캐시 관리, 자동 재요청 등 처리

## 라우팅

- Next.js의 App Router 사용
- 인가 필요한 페이지 접근 제어(404)

## 폼 처리 및 유효성 검증

- 댓글 작성 시 500자 초과시 입력 제한
    
    ```tsx
    const MAX_COMMENT_LENGTH = 500;
    
    const [comment, setComment] = useState('');
    
    const handleChange = (e) => {
      const value = e.target.value;
      if (value.length <= MAX_COMMENT_LENGTH) {
        setComment(value);
      }
    };
    ```