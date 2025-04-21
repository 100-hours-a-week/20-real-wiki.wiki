## 개요
- **레포지토리:** [100-hours-a-week/20-real-fe](https://github.com/100-hours-a-week/20-real-fe)
- **CI 도구:** GitHub Actions
- **트리거:** Pull Request (main, develop 브랜치)
- **파이프라인 구성:** Lint → Unit Test → Integration Test → Build → Artifact 저장 → Coverage Report 저장 → Discord 알림

---
## CI 설정 파일 (`.github/workflows/ci.yml`)
```yaml
name: Frontend CI Pipeline

on:
  pull_request:
    branches: [main, develop]

jobs:
  frontend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Setup Node
        uses: actions/setup-node@v3
        with:
          node-version: 18

      - name: Install dependencies
        run: npm ci

      - name: Lint (Prettier)
        run: npm run format:check

      - name: Unit Test (Jest)
        run: npm run test:unit -- --coverage

      - name: Integration Test (Jest or Cypress)
        if: github.ref == 'refs/heads/main' || github.ref == 'refs/heads/develop'
        run: npm run test:integration

      - name: Build (main only)
        if: github.ref == 'refs/heads/main'
        run: npm run build

      - name: Upload Artifact (main only)
        if: github.ref == 'refs/heads/main'
        uses: actions/upload-artifact@v3
        with:
          name: frontend-build
          path: build/

      - name: Upload Coverage Report
        if: steps.unit_test.outcome == 'success'
        uses: actions/upload-artifact@v3
        with:
          name: frontend-coverage
          path: coverage/lcov-report/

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
| Lint | Prettier로 코드 스타일 검사 | 오류 발생 시 실패 | - |
| Unit Test | Jest로 단위 테스트 수행 | 테스트 실패 시 실패 | `coverage/` (HTML 커버리지 리포트 포함) |
| Integration Test | 통합 시나리오 검증 (Jest or Cypress) | 실패 시 실패 | - |
| Build | `npm run build`를 통한 정적 번들링 | 실패 시 중단 | `build/` |
| Artifact 저장 | 빌드 결과물 저장 | 빌드 성공 시 저장 | GitHub Artifacts: `frontend-build` |
| Coverage 저장 | Jest 커버리지 리포트 저장 | 단위 테스트 성공시 저장 | GitHub Artifacts: `frontend-coverage` |
| Discord 알림 | CI 결과를 Discord로 전송 | 항상 실행 | - |

---
## Secrets 설정
|이름 | 용도 |
|------|------|
| DISCORD_WEBHOOK | 실패 알림을 Discord로 전송하기 위한 Webhook URL |

---

## 실행 결과 확인 방법
- GitHub의 **Actions 탭**에서 워크플로우 실행 이력을 확인할 수 있음
- 실패한 경우에는 ❌ 아이콘이 표시되며, 해당 Step에서 로그 확인 가능

---

## 산출물 (Artifact) 다운로드 방법
- main 브랜치에서 CI 실행 후 성공 시 다음 경로의 결과물이 GitHub Artifacts로 업로드됨:
  - `build/` → `frontend-build`
  - `coverage/lcov-report/` → `frontend-coverage`
- GitHub Actions 실행 상세 페이지 하단의 Artifacts 섹션에서 `.zip` 파일로 다운로드 가능

---

## 테스트 커버리지 (Jest)
- 명령어: `jest.config.js`에서 coverage 설정이 활성화된 상태에서 `npm run test:unit -- --coverage` 실행 시, Jest가 자동으로 `coverage/` 디렉토리 생성
- 결과 위치: Artifacts 섹션의 frontend-coverage
