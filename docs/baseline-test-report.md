# Baseline 테스트 보고서 (legacy-v1)

- 실행일: 2026-12-15 (KST). 1차 14:30경(테스트 DB 없음), 2차 15:07경(테스트 DB 연결 후)
- 목적: 소스를 바꾸기 전의 기준 상태를 기록한다. 소스·테스트 코드는 수정하지 않았다.
- 범위: Git 상태 확인, 실행 환경 확인, 기존 테스트 실행, 기존 CRUD 정상 시나리오 검증. 새 결함 탐색 테스트는 작성하지 않았다.

### 판정 기준

| 판정 | 의미 |
|---|---|
| PASS | 실행했고 기대 결과와 일치 |
| FAIL | 실행했고 기대 결과와 불일치 |
| BLOCKED | 환경 조건이 갖춰지지 않아 실행할 수 없음 |
| SKIP | 이번 범위에서 의도적으로 실행하지 않음 |

## 1. 요약

| 영역 | PASS | FAIL | BLOCKED | SKIP |
|---|---|---|---|---|
| 실행 환경 (E1~E8) | 8 | 0 | 0 | 0 |
| 기존 자동화 테스트 (pytest) | 0 | 2 | 0 | 0 |
| CRUD 정상 시나리오 — API (C1~C5) | 5 | 0 | 0 | 0 |
| CRUD 정상 시나리오 — 브라우저 (B1~B5) | 4 | 1 | 0 | 0 |

- **pytest 2건 실패**는 README의 "초기 Pytest 두 건의 실패는 의도된 상태"와 일치한다. 결함 후보 DC-01·DC-02(`docs/api-spec.md`)와 같은 증상이다.
- **API 수준 CRUD는 테스트 DB에서 모두 정상 동작했다.**
- **브라우저 완료 토글(B4)**: DB는 `completed: true`로 갱신됐지만 화면 체크박스는 체크되지 않은 상태로 남았다. 결함 후보 DC-03과 같은 증상이며, 기대 동작은 명세가 없어 **확인 필요**다. 추가 탐색은 하지 않았다.
- 검증 중 만든 데이터는 모두 삭제했고, 종료 시점 `todos`는 0건이다.

## 2. Git 기준 상태

| 항목 | 결과 | 명령 / 종료 코드 |
|---|---|---|
| 작업 트리 | `On branch main`, `nothing to commit, working tree clean` (보고서 작성 전) | `git status` / 0 |
| 현재 브랜치 | `main` (원격 `origin/main`과 같은 커밋) | `git branch -a` / 0 |
| 원격 | `origin` (GitHub) | `git remote -v` / 0 |
| HEAD 커밋 | `b01de756ec05c7fbc2d04547fe3f93977b987bff` (`b01de75`, 메시지 `baseline`, 2026-12-15 14:30:06 +0900) | `git log -1` / 0 |
| 기존 태그 | `v0.1-baseline` → `b01de75` | `git tag -l` / 0 |
| `day2-baseline` 태그 | **없음 — 생성 계획만 작성했고 사용자 승인 대기 중** (§7) | `git tag -l` / 0 |
| 추적 파일 | 15개 (소스, 테스트, `CLAUDE.md`, `docs/` 분석 문서 2개, `frontend/package-lock.json` 포함) | `git ls-files` / 0 |

실행 후 생긴 `.env`(루트), `backend/.venv/`, `backend/.pytest_cache/`, `backend/__pycache__/`, `frontend/dist/`, `.playwright-mcp/`는 모두 Git 제외 대상이다(`git check-ignore -v`, `git status --short --ignored`로 확인). 추적 파일 중 바뀐 것은 없고, 이 보고서만 추적되지 않은 새 파일이다.

## 3. 실행 환경

| # | 항목 | 판정 | 실제 결과 | 명령 / 종료 코드 |
|---|---|---|---|---|
| E1 | Python | PASS | 3.12.10 (README 요구 3.10+) | `python --version` / 0 |
| E2 | Node.js / npm | PASS | v24.14.0 / 11.9.0 (README 요구 20+) | `node --version`, `npm --version` / 0 |
| E3 | Backend 의존성 설치 | PASS | `backend/.venv` 가상환경에 설치. fastapi 0.168.1, pydantic 2.14.4, starlette 1.10.0, uvicorn 0.57.0, pytest 9.2.0, httpx 0.28.1, supabase 2.34.1, postgrest 2.34.1, python-dotenv 1.2.4 | `python -m venv .venv` / 0, `.venv/Scripts/python -m pip install -r requirements.txt` / 0 |
| E4 | Frontend 의존성 | PASS | `node_modules`가 이미 설치되어 있었음 (재설치하지 않음). vite 6.4.6 (`package-lock.json` 기준) | `npx vite --version` / 0 |
| E5 | Frontend 빌드 | PASS | 22개 모듈 변환, `dist/` 생성. 별도 플러그인·설정 없이 JSX 빌드 성공 | `npm run build` / 0 |
| E6 | Backend 서버 기동 | PASS | `Uvicorn running on http://127.0.0.1:8000`. `/docs` 200, OpenAPI 경로 `/api/todos [get, post]`, `/api/todos/{key} [patch, delete]` | `.venv/Scripts/python -m uvicorn main:app --port 8000` (백그라운드) |
| E7 | Frontend 서버 기동 | PASS | `VITE v6.4.6 ready`, `http://localhost:5173/` 200, `/src.jsx` 200 | `npm run dev -- --host localhost --port 5173 --strictPort` (백그라운드) |
| E8 | 테스트 DB 연결 | PASS (2차) | 사용자가 만든 실습용 Supabase 프로젝트(Free 플랜, West EU)에 연결. `todos` select 성공, 초기 0건. 운영 DB에는 접근하지 않음 | Python 읽기 전용 select / 결과 아래 참고 |

### E8 테스트 DB 준비 과정 (환경 오류 기록)

| 순서 | 현상 | 분류 | 조치 |
|---|---|---|---|
| 1 | 1차 실행 시 `.env` 없음 → `GET /api/todos` 500, `KeyError: 'SUPABASE_URL'` | 환경 오류 | 사용자가 `.env` 작성 |
| 2 | `SUPABASE_URL` 값이 두 번 이어 붙어 있음 | 환경 오류 | 사용자가 수정 |
| 3 | `PGRST205 Could not find the table 'public.todos'` | 환경 오류 (스키마 미적용) | 사용자가 SQL Editor에서 `supabase/schema.sql` 적용 |
| 4 | `42501 permission denied for table todos` (service_role) | 환경·스키마 문제 | 사용자가 권한을 추가함 (안내한 SQL: `GRANT SELECT, INSERT, UPDATE, DELETE ON public.todos TO service_role;`). **실제로 실행한 SQL은 확인 필요** |
| 5 | select 성공, 0건 | — | — |

- `.env`는 README·CLAUDE.md 기준 위치인 `backend/.env`가 아니라 **프로젝트 루트 `.env`**에 있다. Backend는 이 파일을 읽어 정상 동작했다(C1~C5 결과로 확인). python-dotenv가 상위 폴더까지 찾아 읽은 것으로 추론한다.
- 4번 관련: 현재 Supabase에서는 `supabase/schema.sql`만 적용하면 secret key로 테이블에 접근할 수 없었다. `schema.sql`에 GRANT가 없기 때문이다. 명세(스키마) 보완 여부는 **사용자 결정 필요**하며, 파일은 수정하지 않았다.
- 참고: CORS preflight(`OPTIONS /api/todos`, Origin `http://localhost:5173`) → 200, `access-control-allow-origin: http://localhost:5173`.
- 참고: pytest 경고 `StarletteDeprecationWarning: Using httpx with starlette.testclient is deprecated; install httpx2 instead`. 버전 미고정 의존성으로 생긴 경고이며 테스트 결과에는 영향이 없다.

## 4. 기존 자동화 테스트

명령: `cd backend && .venv/Scripts/python -m pytest -v` → **종료 코드 1** (`2 failed, 1 warning in 1.15s`, 1차 실행. 이후 소스 변경 없음)

| 테스트 | 판정 | 실제 결과 | 기대값 (테스트 코드) |
|---|---|---|---|
| `test_main.py::test_blank_title` | **FAIL** | `assert 201 == 422` — 공백 제목 POST가 201 반환 | 422 |
| `test_main.py::test_missing_update` | **FAIL** | `assert 200 == 404` — 존재하지 않는 id PATCH가 200 반환 | 404 |

- 두 테스트 모두 `FakeTable` Test Double을 쓰며 실제 DB에 접근하지 않는다.
- 실패는 기록만 했다. 테스트 코드와 기대값은 수정하지 않았다.

## 5. CRUD 정상 시나리오 — API

테스트 DB 연결 후 `curl`로 순서대로 실행했다. 정상 입력만 사용했다(결함 탐색 입력 없음). 자동화 테스트는 새로 작성하지 않았다.

| # | 시나리오 | 판정 | 요청 | 실제 결과 |
|---|---|---|---|---|
| C1 | 목록 조회 (초기) | PASS | `GET /api/todos` | 200, `[]` |
| C2 | 정상 제목 추가 | PASS | `POST /api/todos {"title":"baseline-check-150756"}` | 201, `{id, title, completed:false, created_at}` 반환. 직후 GET에 1건 표시 |
| C3 | 완료 처리 | PASS | `PATCH /api/todos/{id} {"completed":true}` | 200, `completed:true`인 행 반환 |
| C4 | 제목 수정 | PASS | `PATCH /api/todos/{id} {"title":"baseline-check-150756-edited"}` | 200, 수정된 제목 반환. 직후 GET에 `completed:true`와 수정된 제목 반영 |
| C5 | 삭제 | PASS | `DELETE /api/todos/{id}` | 200, `{"ok":true}`. 직후 GET `[]` |

Backend 로그에서 모든 요청이 기대한 상태코드(200/201)로 처리된 것을 확인했다.

## 6. CRUD 정상 시나리오 — 브라우저

도구: Playwright MCP (Chromium), `http://localhost:5173/`

| # | 시나리오 | 판정 | 실제 결과 |
|---|---|---|---|
| B1 | 초기 화면 렌더링 | PASS | 제목 "Legacy ToDo", 입력창, "추가" 버튼 표시 |
| B2 | 목록 표시 | PASS | 빈 목록 정상 표시. 1차 실행의 CORS·`Failed to fetch` 오류는 다시 나타나지 않음 (1차 원인은 E8의 `.env` 없음으로 판단) |
| B3 | 항목 추가 | PASS | "baseline-ui-check" 입력 후 Enter → 목록에 체크박스·제목·"삭제" 버튼과 함께 표시. 입력창 비워짐 |
| B4 | 완료 토글 | **FAIL (기대 동작 확인 필요)** | 체크박스 클릭 → API 조회 결과 DB는 `completed:true`. **화면 체크박스는 체크되지 않은 상태로 남음**. Backend 로그상 PATCH 뒤에 GET 요청이 없음 |
| B5 | 항목 삭제 | PASS | "삭제" 클릭 → 목록에서 사라짐. Backend 로그 DELETE 200 → GET 200 |

- B4는 결함 후보 DC-03(`docs/codebase-analysis.md` §5)과 같은 증상이다. "토글 결과가 화면에 반영되어야 한다"는 기대 동작은 명세 문서가 없어 확인이 필요하다. 원인 분석과 추가 탐색은 STEP 03에서 수행한다.
- 브라우저 콘솔 오류는 `favicon.ico` 404 1건뿐이다(파일 없음, 기능 영향 없음).

### 데이터 정리

- API 검증 항목(`a804b5ec-…`)과 브라우저 검증 항목(`097b16d6-…`)은 각각 C5·B5에서 삭제했다.
- 종료 시점 `GET /api/todos` → `[]` (0건).

### 실행 중 문제

- 1차 실행 뒤 작업 종료 명령으로 Vite 셸은 멈췄지만, node 프로세스(PID 12248, 14:33 시작)가 남아 5173 포트를 계속 점유했다. 2차에서 새 Vite 기동이 `Port 5173 is already in use`(종료 코드 1)로 실패했다. 같은 코드를 서빙하는 기존 프로세스로 브라우저 검증을 진행한 뒤 PID로 종료했다. 종료 후 8000·5173 포트에 LISTEN 중인 프로세스는 없다.

## 7. Git 기준 커밋·태그 계획 (승인 대기)

현재 상태: 원본 소스 전체와 CLAUDE.md, 분석 문서가 커밋 `b01de75`에 이미 들어 있고 원격에도 푸시되어 있다. README는 "초기 커밋과 태그는 한 번만 생성"하라고 한다.

| 단계 | 내용 | 명령 | 승인 |
|---|---|---|---|
| 1 | 기존 커밋을 기준 커밋으로 사용. 새 커밋을 만들지 않음 | — | 필요 |
| 2 | `b01de75`에 annotated 태그 생성 | `git tag -a day2-baseline b01de75 -m "DAY 02 baseline: 수정 전 기준 상태"` | 필요 |
| 3 | 태그를 원격에 푸시 | `git push origin day2-baseline` | 필요 (별도) |
| 4 | 이 보고서를 기준 커밋 이후의 문서 커밋으로 추가 | 메시지·내용을 먼저 제시한 뒤 실행 | 필요 (별도) |

- 기존 `v0.1-baseline` 태그는 유지한다 (삭제·이동하지 않음).
- 승인 후 실행 결과(태그 해시, 종료 코드)를 이 절에 추가한다.

| 항목 | 값 |
|---|---|
| 기준 커밋 해시 | `b01de756ec05c7fbc2d04547fe3f93977b987bff` |
| 기준 태그 | `day2-baseline` — **미생성 (승인 대기)**. 기존 태그 `v0.1-baseline`은 같은 커밋을 가리킨다 |

## 8. 후속 확인 필요 사항

1. §7 Git 태그 계획 승인.
2. B4(토글 후 화면 미반영)의 기대 동작 확인. 원인 분석은 STEP 03에서 수행.
3. `supabase/schema.sql`에 `service_role` GRANT를 추가할지(명세 변경이므로 승인 필요). 실제로 실행한 권한 SQL 확인.
4. `.env` 위치를 문서 기준인 `backend/.env`로 옮길지.
