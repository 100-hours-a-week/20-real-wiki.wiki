# AI

## 흐름1 (content-type 명시, 요청 두번)

1. [BE] AI서버에 위키를 전달
2. [AI] 위키를 바탕으로 뉴스와 이미지를 생성
3. [AI] 파일의 content-type과 파일명을 스프링 서버로 전달
4. [BE] Presigned Url을 생성하여 AI에게 전달
5. [AI] Presigned Url로 이미지 업로드
6. [AI] 생성한 뉴스 헤드라인 요약 등을 스프링 서버로 전달
7. [BE] 뉴스 내용과 이미지 주소에 CloudFront주소로 빌드한 url을 DB에 저장

## 흐름2 (요청 한 번)

1. [BE] AI서버에 위키와 presigned url를 전달
2. [AI] 위키를 바탕으로 뉴스와 이미지를 생성
3. [AI] Presigned Url로 이미지 업로드
4. [AI] 업로드한 이미지의 주소와 뉴스를 스프링 서버로 전달
5. [BE] 뉴스 내용과 이미지 주소에 CloudFront주소로 빌드한 url을 DB에 저장