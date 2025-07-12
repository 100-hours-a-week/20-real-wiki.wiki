# Redis key

|  | key | value | 비고 |
| --- | --- | --- | --- |
| 뉴스 총 조회수 | news:totalView:{newsId} | String |  |
| 뉴스 오늘 조회수 | news:todayView:{newsId} | String |  |
| 뉴스 좋아요 수 | news:like:{newsId} | String |  |
| 뉴스 댓글 수 | news:comment:{newsId} | String |  |
| 뉴스 좋아요 상태 | news:like:user:{userId} | Set | 사용자의 로그인 기록에 맞게 TTL 설정 |
| 뉴스 좋아요 취소 기록 | news:like:cancel:user:{userId} | Set | 사용자의 로그인 기록에 맞게 TTL 설정 |
| 공지 총 조회수 | notice:totalView:{noticeId} | String |  |
| 공지 좋아요 수 | notice:like:{noticeId} | String |  |
| 공지 댓글 수 | notice:comment:{noticeId} | String |  |
| 공지 좋아요 상태 | notice:like:user:{userId} | Set | 사용자의 로그인 기록에 맞게 TTL 설정 |
| 공지 좋아요 취소 기록 | notice:like:cancel:user:{userId} | Set | 사용자의 로그인 기록에 맞게 TTL 설정 |
| 공지 읽은 상태 | notice:read:user:{userId} | Set | TTL 14일 |
| 리프레시 토큰 | refresh:{hash} | String | TTL 14일 |
| 위키 제목 정렬 | wikis:sorted:title | ZSet | 영구 저장 |
| 위키 수정 날짜 정렬 | wikis:sorted:latest | ZSet | 영구 저장 |
| 위키 내용 | wiki:{wikiId} | Hash | db로 flush할 때 삭제 |

# 게시글의 좋아요 상태를 어떻게 저장할 것인가

1. key = {domain}:like:user:{userId}, value = {noticeId}의 Set으로 관리
    - 좋아요를 누르면 set에 추가, 좋아요를 취소하면 set에서 삭제
    
    → 오로지 Set으로만 관리하면 배치처리로 DB flush할 때 좋아요 취소한 내역을 반영할 수 없음.
    
    - 좋아요를 취소한 내역을 `domain:like:cancel:user:{userId}` 로 list나 stream으로 저장
    
    → 좋아요 - 좋아요 취소 - 좋아요 순서로 작업이 이루어지면 cancel_log에는 취소했다는 기록이 남아서 DB flush했을 때 좋아요를 안한 상태가 되어있을 수 있음
    
    1. 배치 처리할 때 `cancel` 에 있는 userId:noticeId가 news:like:user:{userId} 안에 없는지 다시 확인하고 isActivated를 수정하기
    2. `cancel` 를 Set으로 관리해서 좋아요를 취소한 내역을 관리
    - 좋아요 취소 내역을 Set `notice:like:cancel:user:{userId}` 로 관리
    
    → 가장 효율적이라고 생각
    
2. key = domain:{domainId}:user:{userId}:like, value = true/false 로 관리
    - DB Sync할 때는 편하지만, key가 너무 많아지는 문제가 발생함.
    
    → 비 효율적
    

## 결론

### Key-Value 형식

| 항목 | Key 예시 | Type | Value |
| --- | --- | --- | --- |
| 좋아요 상태 | `news:like:user:{userId}` | `Set` | 좋아요한 게시글 ID |
| 좋아요 취소 로그 | `news:like:cancel:user:{userId}` | `Set` | 좋아요 취소한 게시글 ID (배치 동기화용) |

### 배치 처리

1. user table에서 최근 로그인한 유저 (3시간 1분 이내) id를 가져옴
2. id를 가지고 redis의 Set `news:like:user:{userId}` 의 noticeId를 모두 가져옴
3. 가져온 userId와 noticeId로 like 테이블을 생성하거나, isActivated의 상태를 변경함

# 사용자의 읽은 공지 목록 TTL 설정

1. 14일 설정
2. 로그인할 때(리프레시할 때) ttl을 다시 14일로 설정.
    1. 로그인할 때(리프레시할 때) 레디스에 사용자-공지 읽은 목록이 없다면 업로드

지금은 어플리케이션을 실행하면 레디스에 없는 모든 사용자-공지 읽은 목록을 레디스에 업로드함. 이걸 최근 14일 이내에 로그인한 유저만 업로드 하도록 변경

1. 사용자가 읽은 공지 id를 레디스에 저장.
2. 로그인할 때마다 ttl 연장
3. 로그인할 때 레디스에 `notice:read:user`키가 있는지 확인 후 없으면 db에서 업로드(cache miss)

# count 값, 좋아요 상태들 TTL

- Redis는 카운터를 주로 INCR/DECR로 조작하고, 이 값은 누적형이기 때문에 TTL을 짧게 설정하면 값 유실위험 있음.
- 그렇기 때문에 TTL을 따로 설정하지 않음.

# 현재 사용중인 레디스 캐싱 목록

- 게시글의 좋아요수, 조회수, 댓글 수
- refresh
- 사용자의 게시글에 대한 좋아요 상태
- 사용자가 읽은 공지 목록
- 위키 제목 정렬 ZSet