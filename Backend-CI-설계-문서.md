## 개요
- **레포지토리:** [100-hours-a-week/20-real-be](https://github.com/100-hours-a-week/20-real-be)
- **CI 도구:** GitHub Actions
- **트리거:** Pull Request (main, develop 브랜치)
- **파이프라인 구성:** Lint → Unit Test → Integration Test → Build → JAR 산출물 저장 → Discord 알림
 
---

## CI 설정 파일 (`.github/workflows/ci.yml`)
```yaml
name: Backend CI Pipeline

on:
  pull_request:
    branches: [main, develop]

jobs:
  backend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Setup Java
        uses: actions/setup-java@v3
        with:
          java-version: '17'
          distribution: 'temurin'

      - name: Lint (Prettier)
        run: prettier --check "src/**/*.java"

      - name: Unit Test (JUnit)
        run: ./gradlew test

      - name: Integration Test (Spring)
        if: github.ref == 'refs/heads/main' || github.ref == 'refs/heads/develop'
        run: ./gradlew integrationTest

      - name: Build (main only)
        if: github.ref == 'refs/heads/main'
        run: ./gradlew build

      - name: Upload JAR (main only)
        if: github.ref == 'refs/heads/main'
        uses: actions/upload-artifact@v3
        with:
          name: backend-jar
          path: build/libs/*.jar

      - name: Discord Notify
        if: always()
        env:
          DISCORD_WEBHOOK: ${{ secrets.DISCORD_WEBHOOK }}
        run: |
          STATUS=${{ job.status }}
          RUN_URL="https://github.com/${{ github.repository }}/actions/runs/${{ github.run_id }}"

          MESSAGE="🔔 CI 결과: **${STATUS}**\n📦 Repo: \`${{ github.repository }}\`\n🔁 Branch: \`${{ github.ref_name }}\`"

          if [ "$STATUS" != "success" ]; then
            MESSAGE="${MESSAGE}\n❌ [실패 로그 보러 가기](${RUN_URL})"
          fi

          curl -H "Content-Type: application/json" \
               -X POST \
               -d "{\"content\": \"${MESSAGE}\"}" \
               $DISCORD_WEBHOOK
```

---

## 파이프라인 단계 요약
| 단계 | 역할 | 성공/실패 기준 | 산출물 위치 |
|------|------|----------------|--------------|
| Lint | Prettier로 자바 스타일 검사 | 규칙 위반 시 실패 | - |
| Unit Test | JUnit + Mockito 기반 단위 테스트 | 테스트 실패 시 실패 | `build/test-results/` |
| Integration Test | Spring 기반 통합 테스트 | 실패 시 실패 | - |
| Build | Gradle 빌드 및 jar 생성 | 빌드 실패 시 실패 | `build/libs/*.jar` |
| Artifact 저장 | 빌드된 JAR 저장 | 빌드 성공 시 저장 | GitHub Artifacts: `backend-jar` |

---

## Secrets 설정
| 이름 | 용도 | 등록 위치 |
|------|------|------------|
| `DISCORD_WEBHOOK` | Discord 알림 전송용 Webhook URL | GitHub Repository → Settings → Secrets → Actions |

---

## 실행 결과 확인 방법
- GitHub의 **Actions 탭**에서 워크플로우 실행 이력을 확인할 수 있음
- 각 Job, Step 단위로 실행 로그 확인 가능
- 실패한 경우에는 ❌ 아이콘이 표시되며, 해당 Step에서 로그 확인 가능

---

## JAR 파일 다운로드 방법
- `main` 브랜치에서 CI 성공 시, `build/libs/` 경로에 `.jar` 파일이 생성됨
- GitHub Actions 실행 내역의 하단 **Artifacts 섹션**에서 다운로드 가능

---

## 테스트 커버리지 (JUnit 기준)
- `./gradlew test` 명령어로 실행되는 JUnit 테스트는 `build/reports/tests/test/index.html` 에 커버리지 리포트 생성 가능
- 브라우저에서 열어 시각적으로 테스트 결과 확인 가능

> `jacocoTestReport` 추가 시 커버리지 측정 가능: `./gradlew jacocoTestReport`
