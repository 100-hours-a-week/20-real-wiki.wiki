# 춘이네 비서실 Backend Wiki

### [서비스 바로가기](여기에_서비스_URL_삽입)
[Backend Repository](https://github.com/100-hours-a-week/20-real-be)

<br />

## 목차
> - [개발 일정](#개발-일정)
> - [컨벤션 룰](#컨벤션-룰)
> - [트러블 슈팅](#트러블-슈팅)
> - [ERD](#ERD)
> - [API](#API)
> - [배포 환경 및 CI/CD 파이프라인](#배포-환경-및-CI/CD-파이프라인)
> - [코드 품질 관리 도구](#코드-품질-관리-도구)
> - [기술 문서 링크](#기술-문서-링크)

<br />

## 개발 일정
| 기간 | 주요 작업 |
|------|-------------|
| 03/31 - 04/11 | 기획 |
| 04/14 - 04/17 | ERD, 클래스 다이어그램 설계 |
| 04/18 - 04/22 | API 설계 |
| 04/23 - 04/25 | 테크스펙 작성 및 기술검토 |
| 04/29 - 05/01 | OAuth 소셜 로그인(Kakao) 구현 |
| 05/02 | 챗봇 관련 기능 구현 |
| 05/05 - 05/09 | 게시글(뉴스, 공지) 관련 기능 구현 |
| 05/08 | 헤드라인, 요약 API 연동 |
| 05/12 | 로그아웃 기능 추가 및 XSS 필터링 기능 추가 |
| 05/13 - 05/14 | 토큰 만료 기능 추가 |
| 05/15 - 05/16 | 도메인 테크 스펙 추가 |
| 05/17 - 05/23 | 레디스 도입 |
| 05/24 | 동시편집 기술 검토 |
| 05/25 - 05/28 | 위키 기능 구현 |
| 05/29 - 05/31 | 위키 API 연동 |
| 05/31 - 06/01 | 챗봇 SSE 스트림 구현 |
| 06/02 - 06/04 | 챗봇 SSE 스트림 연동 |
| 06/05 | 배포 |
| 06/10 | 사용자 관련 공지 기능 추가 및 presigned 추가 |
| 06/11 - 06/18 | 테스트코드 작성 |
| 06/19 - 06/20 | 리팩토링 |
| 06/23 | 위키 웹소켓 고도화 관련 기술 검토 |
| 06/24 - 06/25 | 웹소켓 고도화 |
| 06/26 - 06/27 | 웹소켓 피드백 반영 및 운영 |
| 06/28 - 06/30 | SSE 기술 검토 |
| 07/01 - 07/04 | SSE를 이용한 알람 기능 구현 |
| 07/07 - 07/10 | 문서화 작업 |
| 07/09 - 07/11 | 위키 알림 기능 구현 |
| 07/14 - 07/22 | 마무리 및 발표준비 |
| 07/23 - 07/25 | 부하테스트 |
| 07/29 - 07/30 | 최종 발표 준비 |
| 07/31 - 08/01 | 발표 |

<br />

## 컨벤션 룰

### 1. CheckStyle 설정
> 예시 <br>

항목 | 규칙
-- | --
클래스명 | PascalCase
변수명 및 메서드명 | camelCase
상수명 | UPPER_SNAKE_CASE
패키지명 | lowercase
탭 사용 | 공백 4개
줄 바꿈 | 제어문, 컨트롤러 파라미터, 메서드 별 줄바꿈
최대 라인 길이 | 120
제어문 블록 {} | 같은 줄 시작


### 2. 커밋 메시지 컨벤션
> 예시 
<br>

**커밋 메시지는 type: message 형식을 따르며, 아래의 규칙을 따릅니다.**

**제목 규칙**

- 제목은 lower-case로 작성합니다.
- 제목 끝에 마침표(.)를 사용하지 않습니다.
- 제목은 최소 5자 이상이어야 합니다.
- 전체 헤더는 72자를 초과하지 않아야 합니다.

타입 | 설명
-- | --
build | 빌드 시스템 또는 외부 종속성 관련 수정
chore | 자잘한 작업, 코드 수정 외 기타 작업
content | 컨텐츠(게시글, 데이터) 관련 수정
docs | 문서(README, Wiki 등) 수정
feat | 새로운 기능 추가
fix | 버그 수정
refactor | 코드 리팩토링 (기능 추가나 수정 없이 구조 개선)
style | 코드 포맷팅, 세미콜론 추가 등 코드 변경이 없는 스타일 변경
test | 테스트 코드 추가 또는 수정
deploy | 배포 관련 설정 변경 및 배포 작업
hotfix | main 브랜치에 수정해야할 작업

#### 커밋 메시지 형식
<pre><code>type: 제목

본문 (선택 사항)

</code></pre>

예시
<pre><code>feat: 기능 요약

기능에 대한 간단한 설명 추가

</code></pre>

### 3. 추가 규칙
<ul>
<li>PR 제목은 커밋 메시지와 동일한 형식을 유지합니다.</li>
<li>main 브랜치는 코드 리뷰를 거친 후 병합을 수행합니다.</li>
</ul>
<p>이 컨벤션을 준수하여 팀의 코드 품질을 유지하는데 도와주길 바랍니다.</p>
<!-- notionvc: template-id-placeholder -->

<br />

## 트러블 슈팅
- [1. 테이블 매핑이 비정상적으로 매핑되는 이슈](https://github.com/100-hours-a-week/20-real-be/issues/85)
- [2. Redis Json 직렬화 오류](https://github.com/100-hours-a-week/20-real-be/issues/100)
- [3. RedisTemplate의 타입 불일치](https://github.com/100-hours-a-week/20-real-be/issues/107)
- [4. 동시성, 무결성이 깨지는 오류](https://github.com/100-hours-a-week/20-real-be/issues/123)
- [5. SSE가 Security Filter를 통과하지 않는 오류](https://github.com/100-hours-a-week/20-real-be/issues/148)
- [6. 토큰 리프레시 오류](https://github.com/100-hours-a-week/20-real-be/issues/204)
- [7. 비동기 스레드에 Authentication 전파](https://github.com/100-hours-a-week/20-real-be/issues/247)

<br />

## ERD
> ERD 이미지 또는 링크 삽입  

<img alt="Image" src="https://private-user-images.githubusercontent.com/65213245/463959316-75bde96b-e28b-46e9-9328-2a0ad48100aa.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NTIwMjkzMTMsIm5iZiI6MTc1MjAyOTAxMywicGF0aCI6Ii82NTIxMzI0NS80NjM5NTkzMTYtNzViZGU5NmItZTI4Yi00NmU5LTkzMjgtMmEwYWQ0ODEwMGFhLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTA3MDklMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUwNzA5VDAyNDMzM1omWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTYwYTc4NGExZjNlMjRjMGExMTc4MmFhZjU2NjFiZmJjN2JkODY3MDcyNGZkYTJhYjA1MDQwNWU1ZDY4OWM1ZWMmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.ix6NTuGcZXnD8lcJGsjVcuzLvqr5RTJubKFsV2mu4GI" />

<br />

## API
1. [프론트엔드-백엔드 API 명세서](https://zany-minnow-e0d.notion.site/API-1dbdcbf1ba4c80e6a1b2eb09bfd706f3?source=copy_link)
2. [백엔드-AI서버 API 명세서](https://zany-minnow-e0d.notion.site/01-AI-API-1d5dcbf1ba4c80c4998ce667b88f06c6?source=copy_link)

<br />

## 배포 환경 및 CI/CD 파이프라인
> 관련 구성 및 파이프라인 설명 작성

<br />

## 기술 문서 링크
[1. 프로젝트 기술 검토](https://github.com/100-hours-a-week/20-real-wiki/wiki/BE-프로젝트-기술검토)  
[2. JWT 전달방식과 쿠키 보안](https://github.com/100-hours-a-week/20-real-wiki/wiki/BE-JWT-전달방식과-쿠키-보안)  
[3. Redis Key 관리와 전략](https://github.com/100-hours-a-week/20-real-wiki/wiki/BE-Redis-적용)  
[4. 동시편집 기술](https://github.com/100-hours-a-week/20-real-wiki/wiki/BE-동시편집-기술)  
[5. Presigned 흐름](https://github.com/100-hours-a-week/20-real-wiki/wiki/BE-Presigned-흐름)