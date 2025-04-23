
![ktb final-(new)Docker 아키텍처 drawio](https://github.com/user-attachments/assets/f11d3a4f-59cd-43cb-a84d-fc3a20fc5b01)


<br>

## 🐳 Docker 기술 구성 명세서 (프레임워크별)

---

## 1. Next.js

> 💡 **베이스 이미지**: `node:18-alpine`  
> 💡 **컨테이너 수**: 2개 (Prod SSR 서버용, Dev SSR 서버용)  
> 💡 **역할**: SSR 페이지 렌더링 및 정적 파일 제공  
> 💡 **Host Port**: 3000  
> 💡 **Container Port**: 3000  
> 💡 **환경변수 예시**: `NODE_ENV=production`, `EXPOSE=3000` 등

### 📦 Dockerfile

```dockerfile
FROM node:18-alpine

WORKDIR /app
COPY package*.json ./

# 의존성 설치
RUN npm install

# 코드 복사
COPY . .

# 빌드
RUN npm run build

# 포트 개방
EXPOSE 3000

# 애플리케이션 실행
CMD ["npm", "start"]
```

---

## 2. Spring Boot

> 💡 **베이스 이미지**: `openjdk:17`, `gradle:8.5-jdk17-alpine`  
> 💡 **컨테이너 수**: 2개 (Prod API 서버용, Dev API 서버용)  
> 💡 **역할**: 사용자 인증, 데이터 처리 등 비즈니스 로직 수행  
> 💡 **Host Port**: 8080  
> 💡 **Container Port**: 8080  
> 💡 **환경변수 예시**: `SPRING_PROFILES_ACTIVE=prod`, `DB_HOST=root` 등

### 📦 Dockerfile

```dockerfile
# 🔹 1단계: 빌드 스테이지
FROM gradle:8.5-jdk17-alpine AS build

WORKDIR /app

# 종속성 캐싱을 위해 먼저 복사
COPY build.gradle.kts settings.gradle.kts ./
COPY gradle ./gradle
RUN gradle build --no-daemon || return 0

# 전체 소스 복사 후 빌드
COPY . .
RUN gradle clean build --no-daemon

# 🔹 2단계: 런타임 이미지
FROM eclipse-temurin:17-jdk-alpine

WORKDIR /app
COPY --from=build /app/build/libs/*.jar app.jar

EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

---

## 3. FastAPI

> 💡 **베이스 이미지**: `python:3.13-slim`  
> 💡 **컨테이너 수**: 1개 (AI 처리용)  
> 💡 **역할**: 모델 추론 및 AI API 제공  
> 💡 **Host Port**: 8000  
> 💡 **Container Port**: 8000  
> 💡 **환경변수 예시**: `MODEL_PATH=/app/model`, `ENV=prod` 등

### 📦 Dockerfile

```dockerfile
FROM python:3.13-slim

WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .
EXPOSE 8000
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

## 4. 로컬 테스트 용도 Docker-Compose 

> Next.js, Spring Boot, FastAPI. MySQL을 포함하며, 각 서비스는 동일한 브릿지 네트워크에서 통신 가능하다.

```yaml
# docker-compose.yml
version: "3.8"

services:
  nextjs:
    build:
      context: ./frontend
      dockerfile: Dockerfile
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=development
      - PORT=3000
    depends_on:
      - spring
      - fastapi

  spring:
    build:
      context: ./backend
      dockerfile: Dockerfile
    ports:
      - "8080:8080"
    environment:
      - SPRING_PROFILES_ACTIVE=local
      - DB_HOST=db
      - DB_PORT=3306
      - DB_USERNAME=root
      - DB_PASSWORD=secret
    depends_on:
      - db

  fastapi:
    build:
      context: ./ai
      dockerfile: Dockerfile
    ports:
      - "8000:8000"
    environment:
      - ENV=local
      - MODEL_PATH=/app/model

  db:
    image: mysql:8.0
    container_name: mysql
    restart: always
    ports:
      - "3306:3306"
    environment:
      - MYSQL_ROOT_PASSWORD=secret
      - MYSQL_DATABASE=appdb
    volumes:
      - db_data:/var/lib/mysql

volumes:
  db_data:
```

### 📁 프로젝트 디렉토리 구조 예시
```vbnet
project-root/
├── docker-compose.yml
├── frontend/
│   └── Dockerfile (Next.js SSR)
├── backend/
│   └── Dockerfile (Spring Boot)
├── ai/
│   └── Dockerfile (FastAPI)
```

### ✅ 실행 환경 설정 (MAC 기준)
> 1. Docker Desktop 설치
> 2. Docker Compose 설치
> ```bash
> sudo rm /usr/local/bin/docker-compose
> sudo ln -s /Applications/Docker.app/Contents/Resources/cli-plugins/docker-compose /usr/local/bin/docker-compose
> docker-compose --version
> ```

### ✅ Docker-Compose 명령어
```bash
# 실행
docker-compose up -d 
# 중지
docker-compose down
# 컨테이너 상태 확인
docker-compose ps
# 로그 확인
docker-compose logs
```