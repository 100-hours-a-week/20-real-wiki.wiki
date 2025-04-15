# ERD

| 테이블명 | 컬럼 목록(PK/FK, 데이터 타입, 제약조건) | 기능적 역할 | 설명 |
|----------|------------------------------------------|--------------|------|
| 사용자 | id(PK, BIGINT, NOTNULL), email(VARCHAR(255), UNIQUE, NOTNULL), role(VARCHAR(10), NOTNULL), nickname(VARCHAR(50), NOTNULL), deleted(BOOLEAN, NOTNULL), profile_url(TEXT, NOTNULL) | 사용자 정보 관리 | - 사용자의 정보를 저장하는 테이블입니다. <br> - 사용자 고유의 id를 PK로 갖습니다. <br> - 카테부 관련자를 식별하기 위한 용도로 이메일을 저장합니다. 그렇기 때문에 이메일이 중복되어서는 안됩니다. <br> - RFC 표준상 이메일 전체 길이는 최대 320자까지 가능하지만 일반적으론 255자를 넘기지 않기 때문에 길이제한을 255로 설정하였습니다. <br> - 역할은 사용자가 카테부 운영진인지, 교육생인지, 외부인인지를 나타냅니다. <br> - 닉네임은 '영문이름(한글이름)/과정'의 포맷으로 저장되어야 하기 때문에 길이 제한을 50으로 설정하였습니다. <br> - 한 사용자는 여러 댓글을 가질 수 있어서 notice_comment 테이블과 연결됩니다. <br> - 한 사용자는 여러 공지에 대한 좋아요를 가질 수 있어서 notice_like와 연결됩니다. <br> - 사용자가 읽지 않은 공지를 알려주기 위해 글을 읽었는지에 대한 테이블인 user_notice_read과 연결됩니다. <br> - deleted 필드를 이용하여 soft delete를 구현하도록 하였습니다. |
| 공지 좋아요 | id(PK, BIGINT, NOTNULL), user_id(FK, BIGINT, NOTNULL), notice_id(FK, BIGINT, NOTNULL) | 공지글 좋아요 처리 | 어떤 사용자가 어떤 공지를 좋아요 했는지 저장 |
| 공지 파일 | id(PK, BIGINT, NOTNULL), post_id(FK, BIGINT, NOTNULL), file_url(TEXT, NOTNULL), type(VARCHAR(10), NOTNULL), name(VARCHAR(255), NOTNULL), file_index(INT, NOTNULL) | 공지 관련 파일 정보 | 공지글에 첨부된 파일 메타 정보 저장 |
| 소셜 로그인 | id(PK, BIGINT, NOTNULL), user_id(FK, BIGINT, NOTNULL), provider(VARCHAR(20), NOTNULL), access_token(TEXT, NOTNULL), refresh_token(TEXT, NOTNULL) | OAuth 정보 관리 | 소셜 로그인 사용자 연동 정보 저장 |
| 위키 | id(PK, BIGINT, NOTNULL), title(VARCHAR(26), NOTNULL), content(TEXT, NOTNULL), created_at(DATETIME, NOTNULL), updated_at(DATETIME, NOTNULL), deleted(BOOLEAN, NOTNULL) | 위키 문서 관리 | 커뮤니티 위키 문서 저장 |
| 게시글 | id(PK, BIGINT, NOTNULL), title(VARCHAR(26), NOTNULL), content(TEXT, NOTNULL), tag(VARCHAR(20), NOTNULL), total_view_count(BIGINT, NOTNULL), like_count(INT, NOTNULL), created_at(DATETIME, NOTNULL), updated_at(DATETIME, NOTNULL), deleted(BOOLEAN, NOTNULL), original_url(TEXT, NOTNULL), author(VARCHAR(50), NOTNULL), summation(VARCHAR(255), NULL) | 공지/게시물 관리 | 주요 공지사항과 게시글 저장 |
| 공지 댓글 | id(PK, BIGINT, NOTNULL), user_id(FK, BIGINT, NOTNULL), notice_id(FK, BIGINT, NOTNULL), content(TEXT, NOTNULL), created_at(DATETIME, NOTNULL) | 공지에 대한 댓글 관리 | 사용자 댓글 정보 저장 |
| 공지 읽음 여부 | id(PK, BIGINT, NOTNULL), user_id(FK, BIGINT, NOTNULL), notice_id(FK, BIGINT, NOTNULL) | 사용자 읽음 체크 | 누가 어떤 공지를 읽었는지 확인용 |
| 뉴스 | id(PK, BIGINT, NOTNULL), title(VARCHAR(26), NOTNULL), content(TEXT, NOTNULL), tag(VARCHAR(20), NOTNULL), total_view_count(BIGINT, NOTNULL), today_view_count(INT, NOTNULL), like_count(INT, NOTNULL), created_at(DATETIME, NOTNULL), updated_at(DATETIME, NOTNULL), deleted(BOOLEAN, NOTNULL) | 뉴스 관리 | 공지와 별개로 운영되는 뉴스 게시물 |
| 뉴스 댓글 | id(PK, BIGINT, NOTNULL), user_id(FK, BIGINT, NOTNULL), news_id(FK, BIGINT, NOTNULL), content(TEXT, NOTNULL), created_at(DATETIME, NOTNULL) | 뉴스에 대한 댓글 관리 | 사용자 뉴스 댓글 저장 |
| 뉴스 좋아요 | id(PK, BIGINT, NOTNULL), user_id(FK, BIGINT, NOTNULL), news_id(FK, BIGINT, NOTNULL) | 뉴스 좋아요 처리 | 뉴스 좋아요 기능 구현 |
| 위키 파일 | id(PK, BIGINT, NOTNULL), wiki_id(FK, BIGINT, NOTNULL), file_url(TEXT, NOTNULL), type(VARCHAR(10), NOTNULL), name(VARCHAR(255), NOTNULL), file_index(INT, NOTNULL) | 위키 첨부파일 관리 | 위키 문서에 첨부된 파일 정보 저장 |
| 뉴스 파일 | id(PK, BIGINT, NOTNULL), news_id(FK, BIGINT, NOTNULL), file_url(TEXT, NOTNULL), type(VARCHAR(10), NOTNULL), name(VARCHAR(255), NOTNULL), file_index(INT, NOTNULL) | 뉴스 첨부파일 관리 | 뉴스 게시물에 첨부된 파일 정보 저장 |
