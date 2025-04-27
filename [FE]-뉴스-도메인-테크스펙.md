# **배경**

## 프로젝트 목표

사용자에게 카카오테크 부트캠프와 관련된 최신 소식들을 재미있게 전달하기 위해,
페이지네이션 기반의 뉴스 목록을 구현하고, 정적/동적 렌더링 전략을 적절히 분리하여 초기 로딩 속도를 개선한다.

# 설계 및 기술 자료

## 주요 페이지 / 컴포넌트 구조

### 1. 페이지

- `/news`: 뉴스 리스트 페이지
    - 주요 기능: 인기 뉴스와 최신 뉴스 목록
    - 사용 컴포넌트
        - `HotNewsItem` (인기 뉴스 아이템)
        - `NewsListItem` (뉴스 리스트의 아이템)
        - `LoadingIndicator` (무한 스크롤 시 사용)
    - 데이터 로딩 시점
        - 페이지 진입 시 `GET /news`, `GET /news/popular` API 호출
        - 게시글을 스크롤하여 페이지네이션. `GET /news` API 호출
    - 라우팅: `/news` → 사용자가 뉴스 아이템 클릭 시 → `/news/{id}`
    - 컴포넌트 배치
        
      <img src="https://github.com/user-attachments/assets/428403f4-21f2-4963-80a1-9d4be111206d" width="300" />

        
- `/news/{id}`: 뉴스 상세 페이지
    - 주요 기능: 뉴스 상세
    - 사용컴포넌트
        - `PostDetail` (게시글 상세)
        - `PostHeader` (게시글 상세 중 제목과 같은 정보와 요약)
        - `MarkdownViewer` (게시글 본문 - 마크다운)
        - `PostCommentList` (게시글 댓글 리스트)
        - `PostCommentItem` (게시글 댓글 아이템)
        - `Carousel`, `LoadingIndicator`, `Button`, `IconButton`, `Input`
    - 데이터 로딩 시점
        - 페이지 진입 시 `GET /news/{id}`, `GET /news/{id}/comments` API 호출
        - 댓글을 스크롤하여 페이지네이션. `GET /news/{id}/comments` API 호출
    - 컴포넌트 배치
        
      <img src="https://github.com/user-attachments/assets/30805d74-9948-4e05-9a07-fcd4dc173c8f" width="300" />
 

### 2. 주요 컴포넌트

- `HotNewsItem`
    - 역할: 뉴스 리스트 중 인기 뉴스 아이템 렌더링
    - 렌더링 전략
        - ISR: 인기 뉴스의 경우 매일 00시에 업데이트 되므로 해당 시점에만 렌더링을 해두고 캐싱함
    - **Props & Interface**
        
        ```tsx
        interface HotNewsItemProps{
        	id: number;
        	title: string;
        	imageUrl: string;
        	userRead: boolean;
        	onTap: (id: number) => void;
        }
        ```
        
        - `id` **(required)**:  뉴스 식별자
        - `title` **(required)**: 뉴스 제목
        - `imageUrl` **(required)**: 뉴스 이미지 URL
        - `userRead` **(required)**: 유저의 뉴스 조회 여부
        - `onClick` **(required)**: 아이템 클릭 시 부모에게 알리는 콜백
    - **내부 상태 & 이벤트**
        - 아이템 클릭 시 `onTap(id)` 호출
    - **사용 예시**
        
        ```tsx
        function NewsList({ news }: NewsListProps) {
          const router = useRouter();
        
          const handleClick = (id: number) => {
            router.push(`/news/${id}`);
          };
        
          return (
            <div>
              {news.map((post) => (
                <HotNewsItem
                  key={post.id}
                  id={post.id}
                  title={post.title}
                  imageUrl={post.imageUrl}
                  userRead={post.userRead}
                  onClick={handleClick}
                />
              ))}
            </div>
          );
        };
        ```
        
    - **에러 처리 / 엣지 케이스**
        - `ImageUrl`에서 이미지를 불러올 수 없는 경우 대체이미지 사용
    - **Storybook**
        - Default: 일반적인 케이스
        - Long Title: 긴 제목을 가진 경우
        - Read: 유저가 해당 뉴스를 읽었던 경우
        - No Image: 이미지가 없는 경우
- `NewsListItem`
    - 역할: 뉴스 리스트 중 최신 뉴스 아이템 렌더링
    - 렌더링 전략
        - 무한 스크롤을 사용하기 위해 CSR 사용
    - Props & Interface
        
        ```tsx
        interface NewsListItemProps {
        	id: number;
        	title: string;
        	imageUrl: string;
        	commentCount: number;
        	userRead: boolean;
        	onClick: (id: number) => void;
        }
        ```
        
        - `id` **(required)**:  뉴스 식별자
        - `title` **(required)**: 뉴스 제목
        - `imageUrl` **(required)**: 뉴스 이미지 URL
        - `commentCount` (required): 댓글 수
        - `userRead` **(required)**: 유저의 뉴스 조회 여부
        - `onClick` **(required)**: 아이템 클릭 시 부모에게 알리는 콜백. 뉴스 상세로 라우팅
    - 내부 상태 & 이벤트
        - 아이템 클릭 시 `onTap(id)` 호출
    - 사용 예시
        
        ```tsx
        function NewsList({ news }: NewsListProps) {
          const router = useRouter();
        
          const handleClick = (id: number) => {
            router.push(`/news/${id}`);
          };
        
          return (
            <div>
              {news.map((post) => (
                <NewsListItem
                  key={post.id}
                  id={post.id}
                  title={post.title}
                  imageUrl={post.imageUrl}
                  commentCount={post.commentCount}
                  userRead={post.userRead}
                  onClick={handleClick}
                />
              ))}
            </div>
          );
        };
        ```
        
    - 에러 처리 / 엣지 케이스
        - `commentCount`가 0이라면 댓글 수를 보여주지 않음
    - Storybook
        - Default: 일반적인 케이스
        - Long Title: 긴 제목을 가진 경우
        - Zero Comment: commentCount가 0인 경우
- `PostDetail`
    - 역할: 뉴스 상세내용 렌더링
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
        
        - `id` **(required)**:  뉴스 식별자
        - `title` **(required)**: 뉴스 제목
        - `author` **(required)**: 뉴스 작성자
        - `summary` (optional): 뉴스 요약
        - `content` **(required)**: 뉴스 내용
        - `userRead` **(required)**: 유저의 뉴스 조회 여부
        - `createdAt` **(required)**: 뉴스 생성일
    - 내부 상태 & 이벤트
        - 좋아요 버튼 클릭 시 좋아요 토글 후 POST /news/{id}/likes API 호출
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
        - 본인 댓글의 경우 삭제 버튼이 보이며 삭제 버튼 클릭 시 `DELETE /news/{id}/comments/{id}` API 호출
    - 에러 처리 / 엣지 케이스
        - userProfileUrl에서 이미지를 못 불러오는 경우 대체 이미지 사용
        - onDelete가 없는 경우 삭제 버튼 숨김
    - Storybook
        - Default: 일반적인 케이스
        - With Delete: 본인 댓글이 아니라 삭제 버튼이 없는 경우
        - Long Content: 댓글 내용이 긴 경우

## 상태 관리 전략

- Storage State(Zustand Persist)
    - 유저의 뉴스 조회 여부
        
        ```tsx
        interface ReadNewsStore {
          readNewsIds: Set<number>; // 읽은 뉴스 id를 저장
          markAsRead: (id: number) => void;
          hasRead: (id: number) => boolean;
          clearReadNews: () => void;
        }
        ```
        
- Local State
    - 컴포넌트 내부 상태
        
        ```tsx
        // 좋아요 토글 상태
        const [isLiked, setIsLiked] = useState(false);
        
        // 뉴스 리스트 페이지네이션 상태
        const [newsPagination, setNewsPagination] = useState<{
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
    - 인기 뉴스 목록 조회 `GET /news?sort=latest`
        - staleTime: 10분
        - gcTime: 10분
    - 최신 뉴스 목록 조회 `GET /news?sort=popular`
        - staleTime: 30초
        - gcTime: 5분
    - 뉴스 상세 조회 `GET /news/{newsId}`
        - staleTime: 5분
        - gcTime: 5분
    - 뉴스 댓글 목록 `GET /news/{newsId}/comments`
        - staleTime: 10초
        - gcTime: 5분

## **API 연동**

- 호출할 백엔드 API 목록: (백엔드 테크 스펙 참조)
    - `GET /news`: 뉴스 최신순 목록 조회
    - `GET /news/popular`: 인기 뉴스 조회
    - `GET /news/{newsId}`: 뉴스 상세 조회
    - `GET /news/{newsId}/comments`: 뉴스 댓글 리스트 조회
    - `DELETE /news/{newsId}/comments/{commentId}`: 뉴스 댓글 삭제
    - `PUT /news/{newsId}/likes`: 뉴스 좋아요 토글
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