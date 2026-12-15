# 결함 분석 보고서 (legacy-v1)

- 작성일: 2026-12-15 (KST)
  - 1차 탐색 15:45~15:49 (UTC 06:45~06:49)
  - 검토·보완 검증 16:00~16:01 (UTC 07:00~07:01). 결과는 §6 참조
- 기준 커밋: `b01de756ec05c7fbc2d04547fe3f93977b987bff`. 추적 파일 변경 없음. 추적되지 않은 파일은 `docs/baseline-test-report.md`와 이 보고서뿐이다.
- 입력 자료: `docs/codebase-analysis.md`, `docs/api-spec.md`, `docs/baseline-test-report.md`, 소스코드
- 환경
  - Backend `uvicorn :8000`, Frontend Vite `localhost:5173`
  - **테스트 Supabase 프로젝트**만 사용 (운영 DB 미사용)
  - 브라우저: Playwright MCP (Chromium)
- 소스코드와 기존 테스트 코드는 수정하지 않았다. 저장소에 새 테스트 파일도 추가하지 않았다. 탐색 스크립트는 세션 임시 폴더에서만 실행했다. 응답 모킹은 브라우저 안의 요청 가로채기(`page.route`)로만 했다.
- 탐색 중 만든 데이터 16건(1차 13건, 보완 3건)은 모두 삭제했다. 종료 시점 `todos`는 0건이다.

### 분류 기준

| 분류 | 의미 |
|---|---|
| **확인된 결함** | 실행으로 재현했고, 기대 동작의 근거(기존 테스트, 코드 자체의 의도, UI·API·DB 상태 일관성)가 있음 |
| **미확인 잠재 결함** | 실행으로 동작은 확인했지만, 명세가 없어 결함인지 사용자 확인이 필요함. 또는 실제 서버에서는 재현되지 않고 모킹으로만 확인함 |
| **환경 오류** | 애플리케이션 코드가 아닌 실행 환경·설정·도구 문제 |

표기
- **[실행]** 실제 실행으로 확인
- **[모킹]** 브라우저에서 서버 응답을 가로채 만든 조건에서 확인
- **[추론]** 실행하지 않은 판단

### 심각도·우선순위 기준

| 심각도 | 기준 |
|---|---|
| High | 핵심 기능이 사용자 관점에서 잘못 동작하거나 데이터·화면 상태가 어긋남 |
| Medium | 잘못된 데이터가 저장되거나 오류를 감지할 수 없음 |
| Low | 사용성·일관성 문제, 기능 영향이 제한적 |

| 우선순위 | 기준 |
|---|---|
| P1 | 다음 수정 범위에 포함 |
| P2 | 기대 동작 확정 후 수정 |
| P3 | 개선 과제로 관리 |

## 1. 요약표

### 1.1 확인된 결함

| ID | 영역 | 내용 | 위치 | 심각도 | 우선순위 | 기대 동작 근거 |
|---|---|---|---|---|---|---|
| B01 | API + UI | 공백·빈 문자열·유니코드 공백 제목이 그대로 생성됨 (201) | `backend/main.py:15-16, 23-24`, `frontend/src.jsx:7` | Medium | P1 | `test_blank_title` (422 기대) |
| B02 | API | 존재하지 않는 id에 PATCH하면 404가 아닌 200 `{"ok":true}` | `backend/main.py:29-30` | Medium | P1 | `test_missing_update` (404 기대), 같은 파일 DELETE의 404 처리 |
| B03 | UI | 완료 토글 후 화면이 갱신되지 않아 UI와 DB 상태가 어긋나고, 다시 클릭해도 반대 값으로 바뀌지 않음 | `frontend/src.jsx:8` | High | P1 | 코드의 의도(`!t.completed` 반전), add·remove의 `load()` 패턴, UI·DB 상태 일관성 |

### 1.2 미확인 잠재 결함

| ID | 영역 | 내용 | 위치 | 심각도(잠정) | 우선순위 | 확인 필요 사항 |
|---|---|---|---|---|---|---|
| B04 | API | PATCH로 제목을 공백·빈 문자열로 바꿀 수 있음 [실행] | `backend/main.py:17-18` | Medium | P2 | B01 규칙을 PATCH에도 적용할지 |
| B05 | UI | 요청 실패·오류 응답을 처리하지 않음 [실행·모킹]. 서버 장애 시 빈 목록만 보이고, 추가 실패(네트워크 오류, 422)를 알리지 않음 | `frontend/src.jsx:5, 7-9` | Medium | P2 | 오류 표시 요구사항 |
| B06 | API | 처리되지 않은 예외(500) 응답에 CORS 헤더가 없어 브라우저에는 CORS 오류로만 보임 [실행] | `backend/main.py:11, 14, 21-34` | Low | P3 | 500 응답 형식·오류 처리 방침 |
| B07 | UI | 추가 버튼을 더블클릭하면 같은 항목이 2건 생성됨 [실행] | `frontend/src.jsx:7, 10` | Low | P3 | 중복 제출 방지 필요 여부 |
| B08 | API + UI | 제목 길이 제한이 없음. 10,000자 제목이 저장되고 화면 가로 폭이 79,624px로 늘어남 [실행] | `backend/main.py:16, 18`, `frontend/src.jsx:10` | Low | P3 | 최대 길이, 줄바꿈 방침 |
| B09 | API | 422 응답의 `detail` 형식이 섞여 있음 (배열/문자열) [실행] | `backend/main.py:28` | Low | P3 | 오류 응답 형식 통일 여부 |
| B10 | API | 제목 앞뒤 공백을 그대로 저장함 [실행] | `backend/main.py:16, 24` | Low | P3 | trim 여부 |
| B11 | API | `completed`에 `"yes"`, `0` 등을 boolean으로 자동 변환해 받아들임 [실행] | `backend/main.py:19` | Low | P3 | 엄격한 boolean 검증 필요 여부 |
| B12 | UI | GET이 배열이 아닌 JSON(예: 오류 객체)을 반환하면 앱 전체가 사라짐(`items.map is not a function`) [모킹] | `frontend/src.jsx:5, 10` | Medium | P2 | 현재 실제 서버의 GET 500은 텍스트라 재현되지 않음. JSON 오류 응답을 도입하면 발생 조건이 생김 |

### 1.3 환경 오류

| ID | 내용 | 분류 근거 | 처리 |
|---|---|---|---|
| ENV01 | `.env` 없음 → `KeyError: 'SUPABASE_URL'`, GET 500 | 설정 누락 | 사용자 설정으로 해소 (Baseline 1차) |
| ENV02 | `SUPABASE_URL` 값 중복 입력 | 설정 오류 | 사용자 수정으로 해소 |
| ENV03 | `PGRST205` 테이블 없음 | 스키마 미적용 | `schema.sql` 적용으로 해소 |
| ENV04 | `42501 permission denied for table todos` | `schema.sql`에 `service_role` GRANT 없음 | 사용자가 권한 추가해 해소. **`schema.sql` 보완 여부 결정 필요** |
| ENV05 | `127.0.0.1` 출처에서 요청하면 CORS 차단 (`access-control-allow-origin` 없음) | README가 혼용 금지를 명시한 사용 조건 | 결함 아님 |
| ENV06 | 작업 종료 후에도 Vite node 프로세스가 남아 5173 포트 점유 | 도구(백그라운드 작업 종료) 문제 | PID로 종료 (Baseline 2차, 1차 탐색, 보완 검증에서 모두 발생) |
| ENV07 | 탐색 스크립트가 cp949 콘솔에서 이모지 출력 중 중단 | 로컬 도구 문제. 앱 데이터는 정상(UI에 `bugscan-한글✅` 정상 표시) | UTF-8 출력으로 재실행 |
| ENV08 | pytest 경고 `StarletteDeprecationWarning` (httpx) | 버전 미고정 의존성 | 테스트 결과 영향 없음 |

### 1.4 결함 아님으로 확인된 항목 [실행]

| 시나리오 | 결과 |
|---|---|
| POST `title` 누락 / `null` / 숫자 / 잘못된 JSON / 배열 body | 모두 422 |
| POST form-encoded(`title=x`) / `Content-Type: text/plain` | 422 |
| POST에 `completed: true`를 함께 보냄 | 무시되고 `completed:false`로 저장 |
| PATCH에 `id`, `created_at`을 함께 보냄 | 무시됨. DB의 id·created_at 변경 없음 |
| PATCH·DELETE 잘못된 UUID | 422 |
| PATCH 대문자 UUID | 정상 처리 (200) |
| PATCH 빈 body / `{"completed": null}` | 422 `Empty patch` |
| DELETE 없는 id / 두 번 삭제 | 404 |
| UI에서 이미 삭제된 항목의 "삭제" 클릭 | DELETE 404 → `load()`로 목록 갱신, 화면에서 행 사라짐 (4 → 3건). 화면과 DB 일치 |
| PUT `/api/todos/{id}`, GET `/api/todos/{id}` | 405 (정의되지 않은 메서드) |
| GET `/api/todos/` (끝에 슬래시) | 307 → `/api/todos` |
| 허용되지 않은 출처(`http://evil.example`)의 preflight | 400 |
| `<img src=x onerror=alert(1)>` 제목 | 텍스트로 표시. `img` 요소 0개 (React 이스케이프) |
| 한글·이모지 제목 | 저장·표시 정상 |
| GET 정렬 | `created_at` 오름차순. API 건수 = DB 건수 (10 = 10) |
| 422·404 응답의 CORS 헤더 | `access-control-allow-origin: http://localhost:5173` 있음 |

## 2. 확인된 결함 상세

### B01. 공백·빈 문자열 제목이 생성됨

| 항목 | 내용 |
|---|---|
| 분류 / 심각도 / 우선순위 | 확인된 결함 / Medium / P1 |
| 위치 | `backend/main.py:15-16` (`Create.title: str`에 제약 없음), `backend/main.py:23-24` (검증 없이 insert), `frontend/src.jsx:7` (클라이언트 검증 없음) |
| 기대 결과 | 공백만 있는 제목 POST → **422** (근거: `test_main.py::test_blank_title`) |
| 실제 결과 | **201**. DB에 `'   '`, `''`, `'\t\n'`, `'　'`, `'​'`가 그대로 저장 |

**재현 방법 및 증거** [실행]

| 증거 | 요청 / 조작 | 결과 |
|---|---|---|
| pytest | `.venv/Scripts/python -m pytest -v` (Baseline, 보완 검증 때 재실행) | `test_blank_title FAILED — assert 201 == 422`, 종료 코드 1 (두 번 모두 같음) |
| P02 | `POST /api/todos {"title":"   "}` | 201, DB `title='   '` |
| P03 | `POST /api/todos {"title":""}` | 201, DB `title=''` |
| P04 | `POST /api/todos {"title":"\t\n"}` | 201, DB `title='\t\n'` |
| S01 | `POST {"title":"　"}` (전각 공백) | 201 |
| S02 | `POST {"title":"​"}` (폭 없는 공백) | 201 |
| UI-1 | 입력창에 공백 3칸 입력 후 Enter | 목록 10 → 11건. 새 행에는 체크박스와 "삭제" 버튼만 표시. DB에 `795e2daa-… title='   '` 저장 (정리 단계 조회로 확인) |
| UI-2 | 빈 입력창에서 Enter | 목록 11 → 12건. DB에 `4de4b847-… title=''` 저장 |

**근본 원인**: `Create` 모델은 `str` 타입만 검사하고, 공백 여부나 최소 길이는 검사하지 않는다. DB 제약은 `NOT NULL`뿐이라 빈 문자열을 막지 못한다. Frontend도 제출 전에 값을 확인하지 않는다.

**영향 범위**
- 제목이 보이지 않는 빈 행이 화면에 쌓인다.
- 수정할 때 함께 영향받는 곳: Backend 검증(`Create`), Frontend `add()`의 422 처리(B05), `test_blank_title`.
- 정상 제목 생성은 영향이 없어야 한다.

**수정 시 참고** [실행]
- Python `str.strip()`은 `'\t\n'`과 `'　'`을 빈 문자열로 만든다.
- `'​'`는 제거하지 않는다.
- 공백 판정 범위(B10 trim 여부 포함)를 수정 계획에서 정해야 한다.

### B02. 존재하지 않는 id에 PATCH하면 200 응답

| 항목 | 내용 |
|---|---|
| 분류 / 심각도 / 우선순위 | 확인된 결함 / Medium / P1 |
| 위치 | `backend/main.py:29-30` — `if not rows: return {'ok': True}` |
| 기대 결과 | **404** (근거: `test_main.py::test_missing_update`, 같은 파일 DELETE `main.py:35`의 `HTTPException(404)`) |
| 실제 결과 | **200 `{"ok": true}`**. 갱신된 행이 없는데도 성공으로 응답 |

**재현 방법 및 증거** [실행]

| 증거 | 요청 / 조작 | 결과 |
|---|---|---|
| pytest | `.venv/Scripts/python -m pytest -v` (Baseline, 보완 검증 때 재실행) | `test_missing_update FAILED — assert 200 == 404` (두 번 모두 같음) |
| U01 | `PATCH /api/todos/00000000-0000-4000-8000-000000000001 {"completed":true}` | 200 `{"ok":true}`. DB에 해당 id 없음(`[]`) |
| 비교 D01 | `DELETE` 같은 id | 404 `{"detail":"Not Found"}` |
| UI-stale | 화면에 목록을 띄운 뒤 API로 `bugscan-pad` 삭제 → 화면에서 그 행의 체크박스 클릭 | 네트워크 #46 `PATCH → 200`, 응답 `{"ok":true}`. 화면에는 삭제된 행이 그대로 남음 (12 → 12건) |
| 비교 R3 | 같은 조건에서 "삭제" 버튼 클릭 | DELETE 404, 이후 `load()`로 행이 사라짐 (4 → 3건) |

**근본 원인**: 갱신 결과가 비었을 때(대상 없음) 오류 대신 성공 객체를 반환한다. 응답 형태도 정상 갱신(Todo 객체)과 다르다.

**영향 범위**
- 클라이언트는 갱신 실패를 알 수 없다. 다른 탭이나 다른 사용자가 이미 삭제한 항목을 수정해도 성공으로 보인다(UI-stale).
- 수정할 때 유지해야 할 것: PATCH 정상 응답(수정된 Todo 반환).
- 함께 영향받는 곳: `test_missing_update`, Frontend `toggle()`.
- Frontend `toggle()`은 현재 응답 상태를 확인하지 않는다(코드). 그래서 404로 바꿔도 화면 동작은 그대로일 것이다 [추론].

### B03. 완료 토글 후 UI와 DB 상태 불일치

| 항목 | 내용 |
|---|---|
| 분류 / 심각도 / 우선순위 | 확인된 결함 / High / P1 |
| 위치 | `frontend/src.jsx:8` — `toggle()`이 PATCH만 보내고 `load()`나 상태 갱신을 하지 않음 |
| 기대 결과 | 클릭하면 체크 상태가 반전되어 화면에 보이고, 다시 클릭하면 원래대로 돌아간다. 화면과 DB 값이 같다 |
| 실제 결과 | DB는 바뀌지만 화면 체크박스는 그대로다. 다시 클릭하면 같은 값을 또 보내 반전되지 않는다 |
| 기대 동작 근거 | 명세 문서는 없다. ① 코드 자체가 `completed: !t.completed`로 반전을 의도함 ② `add()`·`remove()`는 요청 후 `load()`로 화면을 맞춤 ③ UI·API·DB 상태 일관성 |

**재현 방법 및 증거** [실행]

1차 탐색 (항목 `bugscan-extra`)

| 단계 | 화면 체크 | DB `completed` | 전송 본문 |
|---|---|---|---|
| 시작 | false | false | — |
| 클릭 1 | **false** | true | `{"completed":true}` (네트워크 #14) |
| 클릭 2 | **false** | **true** | `{"completed":true}` (네트워크 #16, 반전되지 않음) |
| 새로고침 | true | true | — |
| 클릭 3 (해제 시도) | **true** | false | 1차에서는 캡처하지 않음 → 보완 R2에서 확인 |

보완 R2 (항목 `bugscan-dbl`)

| 단계 | 화면 체크 | DB `completed` | 전송 본문 |
|---|---|---|---|
| 클릭 | — | — | `{"completed":true}`, 200 |
| 새로고침 후 해제 클릭 | **true → true** (변화 없음) | false | `{"completed":false}`, 200 |

- Baseline 보고서 B4에서도 같은 현상을 확인했다(DB `true`, 화면 미체크). Backend 로그상 PATCH 뒤에 GET이 없다.
- 1차 네트워크 목록의 GET #13·#15·#17은 검증 스크립트가 DB 값을 읽으려고 보낸 요청이다. React 상태(`items`)를 바꾸지 않으므로 화면 결과에는 영향이 없다.

**근본 원인**
- 체크박스는 `checked={t.completed}`로 상태에 묶인 제어 컴포넌트다.
- 그런데 요청 후 `items` 상태를 바꾸지 않아 화면이 이전 값을 유지한다.
- 다음 클릭도 오래된 `t.completed`로 반전 값을 계산한다. 그래서 클릭 2에서 `true`를 다시 보냈다.

**영향 범위**
- 사용자에게는 완료 처리가 안 된 것으로 보인다. 여러 번 눌러도 상태를 되돌릴 수 없고, 새로고침해야 실제 상태가 보인다.
- 수정 방식에 따른 영향 [추론]:
  - `load()`를 다시 부르는 방식이면 GET 요청이 1회 늘어난다.
  - 화면 상태를 먼저 바꾸는 방식이면 요청 실패 시 롤백 처리(B05)가 필요하다.
- Backend PATCH는 영향받지 않는다.

## 3. 미확인 잠재 결함 상세

### B04. PATCH로 제목을 공백·빈 문자열로 변경 가능

- 위치: `backend/main.py:17-18` (`Patch.title: str | None`에 제약 없음)
- 증거 [실행]
  - U05 `PATCH {"title":"   "}` → 200, DB `'   '`
  - U06 `PATCH {"title":""}` → 200, DB `''`
- 기대 동작: 근거가 POST(`test_blank_title`)에만 있다. PATCH에도 같은 규칙을 적용할지 **확인 필요**
- 원인·영향: B01과 같은 원인(검증 없음)이다. 현재 UI에는 제목 수정 기능이 없어 API를 직접 호출할 때만 발생한다

### B05. Frontend 오류 처리 없음

- 위치: `frontend/src.jsx` 네 함수 모두 `res.ok` 확인, `try/catch`, 오류 표시가 없다.
  - `:5` `load`, `:7` `add`, `:8` `toggle`, `:9` `remove`
  - 콘솔 스택의 `src.jsx:6`, `src.jsx:13`은 Vite가 변환한 코드의 줄 번호다. 원본에서는 각각 5행 `load`, 7행 `add`에 해당한다.

**증거**

| 조건 | 조작 | 결과 |
|---|---|---|
| Backend 중지 [실행] | 페이지 로드 | 목록 0건, 제목과 "추가" 버튼만 표시. 빈 목록과 구분되지 않음. 콘솔 `TypeError: Failed to fetch` (처리되지 않은 Promise 오류) |
| Backend 중지 [실행] | `bugscan-offline` 추가 | 목록 변화 없음, 입력값 유지, 안내 없음. 콘솔 `TypeError: Failed to fetch` |
| POST 응답 422 [모킹] M1 | `bugscan-mock422` 추가 | **입력창이 비워지고**(`""`) 목록 변화 없음(2 → 2건), 화면에 안내 없음. 사용자는 입력값을 잃고 실패를 알 수 없음 |
| GET 응답 500 텍스트 [모킹] M3 | 페이지 로드 | 목록 0건, 안내 없음. 콘솔 `Unexpected token 'I', "Internal S"... is not valid JSON` |

- 실제 서버의 GET 500은 텍스트로 응답하므로 M3와 같은 조건이다(B06 증거).
- 기대 동작: 오류 표시 요구사항이 없어 **확인 필요**
- B01을 수정해 422가 반환되면 M1과 같은 동작(입력 손실, 안내 없음)이 실제로 나타난다.

### B06. 500 응답에 CORS 헤더 없음

- 위치: `backend/main.py:11` (CORS 미들웨어), 예외 처리가 없는 `main.py:14, 21-34`
- 증거 [실행]
  - 잘못된 DB URL로 띄운 임시 인스턴스(:8001)에 `Origin: http://localhost:5173`으로 GET
  - 결과: `500`, `content-type: text/plain`, **`access-control-allow-origin` 없음**
  - 로그: `httpx.ConnectError: getaddrinfo failed`
  - 같은 조건에서 422·404 응답에는 헤더가 있음
- 영향: 브라우저는 실제 원인(DB 연결 실패 등) 대신 CORS 오류만 표시한다(Baseline 1차 실행에서 관찰). 원인 파악이 어렵다.
- 원인 [추론]: 처리되지 않은 예외는 Starlette의 가장 바깥 오류 미들웨어가 응답하므로 CORS 미들웨어를 거치지 않는다.
- 기대 동작: 오류 처리 방침이 없어 **확인 필요**
- 이 문제를 JSON 오류 응답으로 바꾸면 B12의 발생 조건이 생긴다.

### B07. 중복 제출로 같은 항목 2건 생성

- 위치: `frontend/src.jsx:7, 10` — 요청 중 버튼 비활성화나 중복 방지가 없음
- 증거 [실행]

| 시도 | 조작 | 결과 |
|---|---|---|
| 1차 | 스크립트로 같은 틱에 버튼 `click()` 2회 | 같은 제목 2건 생성 |
| 보완 R1 | Playwright `dblclick()` (실제 마우스 더블클릭 이벤트) | POST 2회 전송(둘 다 201), DB `bugscan-dbl` 2건. 새로고침 후 화면에도 2건 표시 |

  - R1 직후 화면 건수 측정은 텍스트 정확 일치 조건이 잘못되어(행 텍스트에 "삭제"가 포함됨) 0으로 나왔다. 증거로 쓰지 않는다.
- 기대 동작: 중복 방지 요구사항이 없어 **확인 필요**

### B08. 제목 길이 제한 없음 / 긴 제목 화면 깨짐

- 위치: `backend/main.py:16, 18`, `frontend/src.jsx:10` (줄바꿈 스타일 없음)
- 증거 [실행]
  - P10: 10,000자 제목 → 201 저장
  - 화면 `document.documentElement.scrollWidth = 79,624px` (뷰포트 929px)
- 기대 동작: 최대 길이·표시 방식 **확인 필요**

### B09. 422 오류 응답 형식 불일치

- 위치: `backend/main.py:28` — `HTTPException(422, 'Empty patch')`
- 증거 [실행]: Pydantic 검증 422의 `detail`은 `list`, 빈 patch 422의 `detail`은 `str`
- 기대 동작: 오류 형식 규약이 없어 **확인 필요**

### B10. 제목 앞뒤 공백 미처리

- 증거 [실행]: P09 `"  bugscan-pad  "` → DB에 그대로 저장
- 기대 동작: trim 여부 **확인 필요**. B01 수정 방식(trim 후 검사 등)과 함께 정하는 것이 좋다

### B11. `completed` 값 자동 변환

- 위치: `backend/main.py:19` (Pydantic v2 lax 모드)
- 증거 [실행]
  - U08 `{"completed":"yes"}` → 200, DB `true`
  - U09 `{"completed":0}` → 200, DB `false`
  - U10 `"maybe"` → 422
- 기대 동작: 엄격 검증 필요 여부 **확인 필요**. Frontend는 항상 boolean을 보내므로 UI 영향은 없다(코드)

### B12. GET이 배열이 아닌 JSON을 반환하면 앱 전체가 사라짐

- 위치: `frontend/src.jsx:5` (응답을 검사 없이 `setItems`), `:10` (`items.map`)
- 증거 [모킹] M2
  - GET 응답을 `500`, `{"detail":"mock 500"}`(JSON)으로 가로챔
  - 결과: `#root` 내용 길이 0, `main` 요소 0개로 제목과 입력창까지 모두 사라짐
  - 페이지 오류 `items.map is not a function`
- 실제 재현 여부
  - 현재 실제 서버에서는 재현되지 않았다. 실제 GET 500 응답은 텍스트이기 때문이다(B06 증거).
  - FastAPI의 `HTTPException`이나 JSON 오류 처리기를 GET에 적용하면 이 조건이 실제로 생길 수 있다 [추론].
- 기대 동작: **확인 필요**. B05·B06 수정 시 함께 검토해야 한다

## 4. 수정 우선순위 제안

| 순서 | 대상 | 이유 |
|---|---|---|
| 1 | B03 | 핵심 기능(완료 처리)이 사용자 관점에서 동작하지 않음. UI·DB 불일치 |
| 2 | B01 | 기존 테스트가 기대 동작을 명시함. 잘못된 데이터가 누적됨 |
| 3 | B02 | 기존 테스트가 기대 동작을 명시함. API 계약 일관성 |
| 4 | B04, B05, B12 | 결정이 나면 B01·B03 수정과 같은 범위에서 처리 가능. B01 수정 시 B05(M1)가 실제 동작이 됨 |
| 5 | B06~B11 | 사용자 결정 후 개선 과제로 관리. B06을 JSON 오류로 바꿀 때는 B12를 함께 확인 |

수정 계획은 별도로 제시하고 승인받은 뒤 진행한다(CLAUDE.md 개발 규칙).

## 5. 탐색 실행 기록

| 항목 | 내용 |
|---|---|
| API 탐색 | 세션 임시 폴더의 `api_probe.py`를 `backend/.venv` Python으로 실행. 1차는 P11 이후 출력 인코딩 문제로 중단(ENV07). 2차에서 P12부터 다시 실행해 종료 코드 0 |
| DB 직접 확인 | 각 API 응답 뒤에 Supabase 클라이언트로 같은 id를 조회해 비교 |
| 500 재현 | 임시 인스턴스 `SUPABASE_URL=https://invalid-host.invalid` (:8001). 실제 `.env`와 테스트 DB는 건드리지 않음. 확인 후 종료 |
| 브라우저 | Playwright MCP. 목록 렌더링, 공백·빈 값 추가, 토글 3회, 새로고침, Backend 중지 상태, stale 토글, 중복 제출 |
| 데이터 정리 | 06:45 이후 생성되고 제목이 `bugscan-`이거나 공백인 13건 삭제 → `remaining: 0`. 다른 데이터는 없었음 |
| 프로세스 정리 | uvicorn·Vite 종료. 남은 Vite node(PID 48728)는 PID로 종료. 8000·8001·5173 포트 LISTEN 없음 확인 |

## 6. 검토 및 보완 검증 (16:00~16:01)

### 6.1 항목 간 일치 여부 검토

| 결함 | 재현 절차 ↔ 증거 | 기대 ↔ 근거 | 실제 결과 ↔ 원인 | 검토 결과 |
|---|---|---|---|---|
| B01 | 일치 | 일치 (`test_blank_title`) | 일치 | UI로 추가한 행의 DB 저장 증거가 빠져 있어 보완함. 유니코드 공백 S01·S02 추가 |
| B02 | 일치 | 일치 (`test_missing_update`, DELETE 404) | 일치 | 수정 후 화면 영향 문장에 근거가 없어 [추론]으로 표시. stale 삭제 비교(R3) 추가 |
| B03 | 클릭 3의 전송 본문 누락 | 일치 (명세 없음 명시) | 일치 | R2로 해제 방향 본문 `{"completed":false}` 확인. 검증 스크립트의 GET이 결과에 영향이 없음을 명시. 수정 영향 문장은 [추론]으로 표시 |
| B05 | 콘솔 줄 번호가 원본과 다름 | 명세 없음 | — | 변환 코드 줄 번호임을 명시. "422 시 알림 없음"은 추론이었으므로 모킹 M1로 확인해 대체 |
| B06 | 일치 | 명세 없음 | 원인은 [추론]으로 표시되어 있음 | 변경 없음. B12와의 연관 추가 |
| B07 | 같은 틱 스크립트 클릭만 실행, 실제 사용자 동작은 추론 | 명세 없음 | 일치 | 실제 더블클릭 R1로 확인. 측정 오류(화면 건수 0)를 기록하고 증거에서 제외 |
| B04, B08~B11 | 일치 | 명세 없음 | 일치 | 변경 없음 |

### 6.2 기존 테스트가 검증하지 않는 영역의 탐색 여부

기존 테스트는 `test_blank_title`(POST 공백)과 `test_missing_update`(PATCH 없는 id) 2건뿐이다. `FakeTable`에는 `select`, `order`, `delete`가 없다.

| 영역 | 기존 테스트 | 이번 탐색 |
|---|---|---|
| GET 목록·정렬·건수 | 없음 | G01 (API = DB, 오름차순) |
| POST 정상·비정상 입력 | 공백 1건 | P01~P14, S01~S04 |
| PATCH 정상·비정상·경계값 | 없는 id 1건 | U01~U12 |
| DELETE 정상·없는 id·중복 | 없음 | D01~D04 |
| HTTP 메서드·경로 변형 | 없음 | S05~S07 |
| CORS (허용·비허용 출처, 오류 응답) | 없음 | G02, S08, B06 |
| UI 렌더링·XSS·긴 텍스트 | 없음 | 1차 브라우저 탐색, B08 |
| UI 추가·토글·삭제와 DB 일치 | 없음 | B01 UI, B03, R2, R3 |
| 동시성(다른 곳에서 삭제, 중복 제출) | 없음 | UI-stale, R3, B07 R1 |
| 서버 장애·오류 응답 시 UI | 없음 | Backend 중지, 모킹 M1~M3 |

**이번에도 확인하지 않은 영역** (결과를 추측하지 않음)
- 목록이 많을 때의 성능
- 여러 요청이 동시에 같은 행을 수정할 때의 최종 값
- Supabase 쪽 장애가 POST·PATCH·DELETE 중에 발생하는 경우
- 모바일 화면 크기
- 키보드 접근성
- 프로덕션 빌드(`dist/`)에서의 동작

### 6.3 보완 검증 실행 기록

| 항목 | 명령 / 조작 | 종료 코드·결과 |
|---|---|---|
| pytest 재실행 | `.venv/Scripts/python -m pytest -v` | 종료 코드 1, `2 failed` (Baseline과 동일) |
| API S01~S08 | `curl` (위 §1.4, B01 참조) | S01·S02 201, S03·S04 422, S05·S07 405, S06 307, S08 400 |
| Python strip 확인 | `'　'.strip()`, `'​'.strip()` | `''`, `'​'` (B01 수정 시 참고) |
| 브라우저 M1~M3 | `page.route`로 응답 가로채기 (소스 변경 없음) | B05, B12 참조 |
| 브라우저 R1~R3 | 실제 더블클릭, 새로고침 후 해제, stale 삭제 | B07, B03, §1.4 참조 |
| 데이터 정리 | 07:00 이후 생성되고 `bugscan-`이거나 공백인 3건 삭제 | `remaining: 0` |
| 프로세스 정리 | uvicorn·Vite 종료. 남은 Vite node(PID 25144)는 PID로 종료 | 8000·5173 LISTEN 없음 |
| Git | `git status --short` | 추적 파일 변경 없음 |
