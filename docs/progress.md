# DAY 02 진행 상태

- 최종 갱신: 2026-12-15 16:20경 (KST)
- 현재 모듈: 01 (STEP 01~03) — 작업 완료, 사용자 결정 대기
- 현재 STEP: 03 재현 및 원인 분석 — 보고서 작성·검토 완료. 다음은 STEP 04 수정 계획
- 병행 미완료: STEP 02의 `day2-baseline` 태그 (승인 대기)
- 승인 상태: 승인 대기 3건 (§6)

| 모듈 | STEP 범위 | 상태 | 승인 | 증거 경로 |
|---|---|---|---|---|
| 00 | 00 | 완료 | 명시적 승인 기록 없음 | `CLAUDE.md` |
| 01 | 01~03 | 진행 중 (STEP 02 태그 미완료) | 대기 | `docs/codebase-analysis.md`, `docs/api-spec.md`, `docs/baseline-test-report.md`, `docs/bug-report.md` |
| 02 | 04~10 | 미시작 | 미요청 | — |
| 03 | 11~13 | 미시작 | 미요청 | — |
| 04 | 14~16 | 미시작 | 미요청 | — |
| 05 | 17~19 | 미시작 | 미요청 | — |
| 06 | 20~22 | 미시작 | 미요청 | — |
| 07 | 23~24 | 미시작 | 미요청 | — |
| 08 | 25~27 | 미시작 | 미요청 | — |
| 09 | 28 | 미시작 | 미요청 | — |

현재 브랜치: `docs/day2-analysis` (문서 커밋 브랜치, `main` = `b01de75`). 상세는 §5.

다음 작업: §7

실행하지 않은 결과를 PASS로 기록하지 않는다. 이 파일은 프로젝트 docs/progress.md에 배치한다.

## STEP별 실행 기록

| STEP | 상태 | 승인 | 명령/종료 코드 | 증거 경로 | 다음 작업 |
|---|---|---|---|---|---|
| 00 | 완료 | 명시적 승인 기록 없음 (사용자 검토 후 다음 단계 진행) | `/init` 후 수정 (명령 실행 없음) | `CLAUDE.md` | — |
| 01 | 완료 | 미요청 | 정적 분석 (실행 없음) | `docs/codebase-analysis.md`, `docs/api-spec.md` | — |
| 02 | 진행 중 | **태그 승인 대기** | `pytest -v` / 1 (2 failed), `npm run build` / 0, 서버 기동, API·브라우저 CRUD | `docs/baseline-test-report.md` | `day2-baseline` 태그 생성·푸시 (승인 후) |
| 03 | 완료 (결정 대기) | 미요청 | API 탐색 스크립트 / 0, 브라우저 탐색, `pytest -v` 재실행 / 1 | `docs/bug-report.md` | 잠재 결함 기대 동작 결정 |
| 04 | 미시작 | 미요청 | — | — | B03·B01·B02 수정 계획 작성 |
| 05 | 미시작 | 미요청 | — | — | — |
| 06 | 미시작 | 미요청 | — | — | — |
| 07 | 미시작 | 미요청 | — | — | — |
| 08 | 미시작 | 미요청 | — | — | — |
| 09 | 미시작 | 미요청 | — | — | — |
| 10 | 미시작 | 미요청 | — | — | — |
| 11 | 미시작 | 미요청 | — | — | — |
| 12 | 미시작 | 미요청 | — | — | — |
| 13 | 미시작 | 미요청 | — | — | — |
| 14 | 미시작 | 미요청 | — | — | — |
| 15 | 미시작 | 미요청 | — | — | — |
| 16 | 미시작 | 미요청 | — | — | — |
| 17 | 미시작 | 미요청 | — | — | — |
| 18 | 미시작 | 미요청 | — | — | — |
| 19 | 미시작 | 미요청 | — | — | — |
| 20 | 미시작 | 미요청 | — | — | — |
| 21 | 미시작 | 미요청 | — | — | — |
| 22 | 미시작 | 미요청 | — | — | — |
| 23 | 미시작 | 미요청 | — | — | — |
| 24 | 미시작 | 미요청 | — | — | — |
| 25 | 미시작 | 미요청 | — | — | — |
| 26 | 미시작 | 미요청 | — | — | — |
| 27 | 미시작 | 미요청 | — | — | — |
| 28 | 미시작 | 미요청 | — | — | — |

## 주요 완료 조건

| STEP | 완료 조건 |
|---|---|
| 00 | 직접 생성한 CLAUDE.md 검토·승인 |
| 23 | Command·Skill·9종 템플릿 및 실행 증거 |
| 24 | 승인 명세 동기화, CHANGELOG·PR 초안, Gate 6 |
| 27 | 최신 문서·PR, CI 및 승인된 병합, Final Gate |

---

## 1. 현재 작업 및 진행 상태

- 지금까지 한 일: 프로젝트 분석(STEP 01), Baseline 확보(STEP 02), 결함 탐색·원인 분석(STEP 03), 결함 보고서 검토·보완
- 아직 하지 않은 일
  - 소스코드와 기존 테스트 코드 수정 (전혀 하지 않음)
  - 수정 계획 작성
  - Git 태그 생성, `main` 반영, 원격 푸시

## 2. 완료된 작업과 산출물

| 작업 | 산출물 | 비고 |
|---|---|---|
| CLAUDE.md 작성·보완 | `CLAUDE.md` | 프로젝트 정보, 개발·테스트·문서·Git·보안 규칙, 디렉터리 구조. 커밋 `b01de75`에 포함 |
| 코드베이스 분석 | `docs/codebase-analysis.md` | 정적 분석만 함. 내용은 [코드]/[추론]으로 구분. 커밋 `b01de75`에 포함 |
| API 분석 | `docs/api-spec.md` | API 4개의 실제 동작, 기대 동작, 근거. 커밋 `b01de75`에 포함 |
| Baseline 테스트 | `docs/baseline-test-report.md` | 커밋 `9198e27` (`docs/day2-analysis`) |
| 결함 탐색·검토 | `docs/bug-report.md` | 커밋 `9198e27` (`docs/day2-analysis`) |
| 진행 기록 | `docs/progress.md` (이 파일) | 초기 템플릿을 실제 진행 내용으로 갱신. 커밋 `9198e27`, Git 상태 갱신은 그다음 커밋 |

참고: 분석 문서(`codebase-analysis.md`, `api-spec.md`)는 테스트 DB 연결 전에 쓴 정적 분석이다. 이후 실행으로 확인된 내용은 `bug-report.md`가 최신이다.

## 3. 실제 테스트 및 검증 결과

| 검증 | 명령 / 방법 | 결과 |
|---|---|---|
| 기존 pytest | `cd backend && .venv/Scripts/python -m pytest -v` | 종료 코드 1, `2 failed` — `test_blank_title`(201≠422), `test_missing_update`(200≠404). 두 번 실행했고 결과 동일. README가 말하는 의도된 초기 실패와 일치 |
| Frontend 빌드 | `cd frontend && npm run build` | 종료 코드 0 |
| 서버 기동 | uvicorn :8000, Vite :5173 | 정상. `/docs` 200 |
| API CRUD 정상 시나리오 | curl (테스트 DB) | 조회·추가·완료·제목수정·삭제 5건 PASS |
| 브라우저 CRUD | Playwright MCP | 렌더링·목록·추가·삭제 PASS, **완료 토글 FAIL** (B03) |
| 결함 탐색 | API 경계값·비정상 입력, 브라우저, 서버 중지, 응답 모킹 | `docs/bug-report.md` 참조 |

**실행 환경**
- Python 3.12.10, Node v24.14.0
- Backend 의존성은 `backend/.venv` 가상환경에 설치했다. README의 `python -m ...` 대신 `.venv/Scripts/python -m ...`으로 실행해야 한다.
- 테스트 DB는 사용자가 만든 Supabase 실습 프로젝트다.
  - `todos` 테이블을 만들었고, `service_role` 권한은 사용자가 추가했다.
  - 테스트 데이터는 매번 정리했다. 마지막 확인 시점 `todos`는 0건이다.

## 4. 발견된 버그와 미해결 문제

상세는 `docs/bug-report.md`에 있다.

| 구분 | ID | 요약 | 상태 |
|---|---|---|---|
| 확인된 결함 | B03 | 완료 토글 후 화면이 갱신되지 않음. UI·DB 불일치, 다시 눌러도 반전되지 않음 (High, P1) | 미수정 |
| 확인된 결함 | B01 | 공백·빈 문자열 제목이 201로 생성됨 (Medium, P1) | 미수정 |
| 확인된 결함 | B02 | 없는 id에 PATCH하면 200 `{"ok":true}` (Medium, P1) | 미수정 |
| 잠재 결함 | B04~B12 | PATCH 공백 제목, Frontend 오류 처리 없음, 500 응답에 CORS 헤더 없음, 중복 제출, 길이 제한 없음, 422 형식 불일치, trim 없음, boolean 자동 변환, GET 비배열 응답 시 앱 사라짐(모킹) | 기대 동작 결정 대기 |
| 환경 | ENV04 | `supabase/schema.sql`에 `service_role` GRANT가 없어 스키마만 적용하면 접근 불가 | 보완 여부 결정 대기 |
| 환경 | — | `.env`가 문서 기준(`backend/.env`)이 아니라 프로젝트 루트에 있음. 동작에는 문제없음 | 이동 여부 결정 대기 |
| 환경 | ENV06 | 백그라운드 작업을 종료해도 Vite node 프로세스가 남는 문제가 3회 발생 | 서버 종료 후 5173 포트를 확인해 남은 PID를 종료해야 함 |
| 확인 필요 | — | 사용자가 실제로 실행한 권한 SQL이 안내한 GRANT와 같은지 | 미확인 |

## 5. 현재 Git 상태 (2026-12-15 16:20경 확인)

| 항목 | 값 |
|---|---|
| 작업 브랜치 | `docs/day2-analysis` — 사용자 요청으로 문서를 커밋할 때 `main`에서 분기 (원격에 푸시하지 않음) |
| 문서 커밋 | `9198e27` docs: add baseline test report, bug report and progress. 그 위에 이 파일의 Git 상태를 갱신한 커밋 1개가 더 있다 (`git log --oneline -n 3`으로 확인) |
| `main` | `b01de756ec05c7fbc2d04547fe3f93977b987bff` (`baseline`, 2026-12-15 14:30:06 +0900). 문서 커밋은 아직 `main`에 반영되지 않음 |
| 원격 | `origin` (GitHub). `origin/main` = `b01de75`. 로컬 `main`에는 upstream 추적이 설정되어 있지 않음(`git branch -vv`) |
| 태그 | `v0.1-baseline` → `b01de75`. **`day2-baseline` 없음** |
| Git 제외 대상 (생성됨) | 루트 `.env`, `backend/.venv/`, `backend/.pytest_cache/`, `backend/__pycache__/`, `frontend/dist/`, `.playwright-mcp/` |

## 6. 승인 대기 사항

| # | 내용 | 관련 문서 |
|---|---|---|
| 1 | `b01de75`에 `day2-baseline` annotated 태그를 만들고 `origin`에 푸시 | `docs/baseline-test-report.md` §7 |
| 2 | `docs/day2-analysis` 브랜치를 `main`에 반영할지, 원격에 푸시할지 | — |
| 3 | `supabase/schema.sql`에 `service_role` GRANT 추가 (명세 변경) | `docs/bug-report.md` ENV04 |

완료된 승인: 문서 3개 커밋 (사용자 요청, `9198e27`)

사용자 결정이 필요한 사항 (`docs/bug-report.md` §1.2, §4)
- B04: 공백 제목 규칙을 PATCH에도 적용할지
- B10: 앞뒤 공백 trim 여부와 공백 판정 범위 (U+200B 포함 여부)
- B05: Frontend 오류 표시 여부
- B06~B12: 각 항목을 결함으로 볼지
- `.env`를 `backend/.env`로 옮길지

## 7. 다음 수행할 작업

1. 위 §6의 승인과 결정을 받는다.
2. STEP 04: 확인된 결함 B03·B01·B02의 수정 계획을 작성해 사용자 승인을 요청한다. 계획에는 원인, 영향 범위, 변경 범위를 넣는다.

## 8. 새 Session 시작 시 확인 사항

- `git status`, `git log --oneline -n 3`, `git tag -l`로 §5와 같은 상태인지 확인한다.
- 실행 환경
  - Backend: `cd backend && .venv/Scripts/python -m uvicorn main:app --port 8000`
  - Frontend: `cd frontend && npm run dev -- --host localhost --port 5173 --strictPort`
  - 테스트: `cd backend && .venv/Scripts/python -m pytest -v`
- 서버를 내린 뒤 5173·8000 포트에 남은 프로세스가 있는지 확인한다(ENV06).
- 테스트 DB에 데이터를 만들었다면 작업 후 정리한다. 마지막 확인 시점은 0건이다.
