## 주요 페이지 / 컴포넌트 구조

### 1. 페이지

- `/chatbot`: 챗봇 페이지
    - 주요 기능: 챗봇과 대화하는 화면
    - 사용 컴포넌트
        - `ChatItem` (상대의 채팅 아이템)
        - `MyChatItem` (내 채팅 아이템)
        - `Input` (커스텀한 input 컴포넌트)
    - 데이터 로딩 시점
        - 채팅을 보내 `POST /chatbots` API 호출

### 2. 주요 컴포넌트

- `ChatItem`
    - 역할: 상대의 채팅 아이템 렌더링
    - 렌더링 전략
        - 초기 데이터 로드 후 인터랙션이 많고 데이터 추가가 잦아 CSR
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
    - 컴포넌트 내부 상태(채팅 정보)

## **API 연동**

- 호출할 백엔드 API 목록: (백엔드 테크 스펙 참조)
    - POST /chatbots: AI에게 질의 요청
- API 호출 처리
    - fetch API 사용
    - 인터셉터 등의 기능을 사용하기 위해 fetch의 래퍼 함수인 fetcher 사용
    - API 요청/응답 상태에 따른 로딩 인디케이터(Spinner, Skeleton UI) 표시
    - React Query를 활용하여 중복 호출 방지, 캐시 관리, 자동 재요청 등 처리

## 폼 처리 및 유효성 검증

- 질문 작성 시 500자 초과 시 입력 제한 및 스낵바 띄움