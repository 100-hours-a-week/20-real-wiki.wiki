# 배경

## 프로젝트 목표

- 사용자에게 카카오테크 부트캠프와 관련된 궁금한 정보를 질문할 수 있는 인터페이스를 제공하고, 생성형 AI를 통해 정확하고 빠른 답변을 실시간으로 전달한다.

# 설계 및 기술 자료

## 주요 페이지 / 컴포넌트 구조

### 1. 페이지

- `/chatbot`: 챗봇 페이지
    - 주요 기능: 챗봇과 대화하는 화면
    - 렌더링 전략: `CSR` - 유저 인터랙션 위주
    - 사용 컴포넌트
        - `ChatItem` (상대의 채팅 아이템)
        - `MyChatItem` (내 채팅 아이템)
        - `Input` (커스텀한 input 컴포넌트)
    - 데이터 로딩 시점
        - 채팅을 보내 `POST /chatbots` API 호출
    - 컴포넌트 배치
        
      <img src="https://github.com/user-attachments/assets/6e04d71c-f25e-41bf-9a8b-20139f740556" width="300" />

        

### 2. 주요 컴포넌트

- `ChatItem`
    - 역할: 상대의 채팅 아이템 렌더링
    - Props & Interface
        
        ```tsx
        interface ChatItemProps {
        	id: string;
        	content: string;
        	isLoading: boolean;
        }
        ```
        
        - `id` (required): 채팅의 식별자(DB에 채팅을 저장하지 않으므로 Timestamp 사용)
        - `content` **(required)**:  상대방의 채팅 응답 내용
        - `isLoading` (required): API 응답을 기다리는 상태인지
    - 사용 예시
        
        ```tsx
        <div>
          {chats.map((chat) => (
            <ChatItem
        	    key={chat.id}
        	    content={chat.content}
        	    isLoading={chat.isLoading}
            />
          ))}
        </div>
        ```
        
    - 에러 처리 / 엣지 케이스
        - AI를 통한 content 생성이므로 isLoading 인 동안 로딩 애니메이션을 보여줌
    - Storybook
        - Default: 일반적인 케이스
        - Long Content: 긴 내용을 가진 경우
        - Loading: 로딩 중

## 상태 관리 전략

- Local State
    - 컴포넌트 내부 상태
        
        ```tsx
        type Chat = MyChat | OtherChat;
        
        const [chats, setChats] = useState<Chat[]>([]);
        ```
        

## **API 연동**

- 호출할 백엔드 API 목록
    - `POST /chatbots`: AI에게 질의 요청
- API 호출 처리
    - fetch API 사용
    - 인터셉터 등의 기능을 사용하기 위해 fetch의 래퍼 함수인 fetcher 사용
    - API 요청/응답 상태에 따른 로딩 인디케이터(Spinner, Skeleton UI) 표시
    - Tanstack Query를 활용하여 중복 호출 방지, 캐시 관리, 자동 재요청 등 처리

## 폼 처리 및 유효성 검증

- 질문 작성 시 500자 초과 시 입력 제한 및 스낵바 띄움
    
    ```tsx
    const MAX_CHAT_LENGTH = 500;
    
    const [message, setMessage] = useState('');
    const openSnackbar = useSnackbarStore((state) => state.openSnackbar);
    
    const handleChange = (e: React.ChangeEvent<HTMLTextAreaElement>) => {
      const value = e.target.value;
      if (value.length > MAX_CHAT_LENGTH) {
        openSnackbar(`${MAX_CHAT_LENGTH}자까지 입력할 수 있습니다.`);
        setMessage(value.slice(0, MAX_CHAT_LENGTH));
      } else {
        setMessage(value);
      }
    };
    ```