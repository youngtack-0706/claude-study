# 코드베이스 분석서 (legacy-v1)

- 작성일: 2026-12-15
- 분석 대상: 프로젝트 루트 전체 (파일 15개, 앱 코드 약 50줄)
- 분석 방법: **정적 분석(코드 읽기)만 수행**. 애플리케이션·테스트는 실행하지 않았다.
- 실행하지 않은 이유: 백엔드 Python 의존성 미설치(`import fastapi` 실패), `frontend/node_modules` 없음, `backend/.env` 없음. 의존성 설치는 환경 변경이므로 이번 분석 범위에서 제외했다.
- 확인된 실행 환경: Python 3.12.10, Node v24.14.0, npm 11.9.0, Git 2.53.0
- Git 상태: 저장소 아님 (`git status` → `fatal: not a git repository`). 브랜치 확인 불가.

### 표기 규칙

| 표기 | 의미 |
|---|---|
| **[코드]** | 소스·설정 파일에 그대로 적혀 있는 사실 |
| **[추론]** | 코드와 라이브러리 동작 지식으로 추론한 동작. 실행으로 확인하지 않음 |
| **[실행]** | 실제 실행해서 확인한 동작 (이번 분석에는 없음) |
| **확인 필요** | 판단 근거가 부족해 사용자·추가 실행으로 확인해야 하는 사항 |

---

## 1. 아키텍처

```
[Browser]
  frontend/index.html ──loads──▶ frontend/src.jsx (React 19, Vite dev server :5173)
        │  fetch() (http://localhost:8000 하드코딩)
        ▼
[Backend] backend/main.py (FastAPI, uvicorn :8000)
        │  CORS: http://localhost:5173 만 허용
        │  repo() ──Depends──▶ 각 엔드포인트
        ▼
[DB] Supabase PostgreSQL  public.todos (RLS 활성)
        ▲ supabase-py client, SUPABASE_SECRET_KEY(서버 전용) 사용
```

| 계층 | 구성 | 근거 |
|---|---|---|
| Frontend | React 19 함수 컴포넌트 1개(`App`), 상태 `items`·`title`. 라우팅·상태관리 라이브러리·빌드 설정 없음. Vite 6가 `index.html`의 `/src.jsx`를 직접 서빙 **[코드]** | `frontend/src.jsx`, `frontend/index.html`, `frontend/package.json` |
| Frontend 빌드 | `@vitejs/plugin-react`와 `vite.config.*`가 없다 **[코드]**. JSX는 Vite 내장 esbuild 변환으로 처리될 것으로 보이나 **[추론]**, 실행 확인 전이므로 **확인 필요** | `frontend/package.json` |
| Backend | FastAPI 앱 1개, 계층 분리 없음. 라우터·서비스·저장소 계층이 한 파일에 있음 **[코드]** | `backend/main.py` |
| DB 접근 | `repo()`가 `create_client(URL, SECRET_KEY).table("todos")`를 반환하고 `@lru_cache`로 프로세스당 1회 생성 **[코드]**. 호출마다 `.select()/.insert()` 등이 새 쿼리를 만들므로 공유해도 상태가 섞이지 않을 것 **[추론]** | `backend/main.py:12-14` |
| DB | `todos(id UUID PK default gen_random_uuid(), title TEXT NOT NULL, completed BOOLEAN NOT NULL DEFAULT FALSE, created_at TIMESTAMPTZ NOT NULL DEFAULT NOW())`, RLS 활성, 정책 없음 **[코드]**. secret key는 RLS를 우회하므로 백엔드는 정책 없이 접근 가능 **[추론: Supabase 키 동작]** | `supabase/schema.sql` |
| 인증·인가 | 없음 **[코드]** | `backend/main.py` |
| 설정 | `.env`의 `SUPABASE_URL`, `SUPABASE_SECRET_KEY`를 `load_dotenv()`로 로드 **[코드]** | `backend/main.py:9`, `backend/.env.example` |

## 2. 구현된 기능

| 기능 | Frontend | Backend | 상태 |
|---|---|---|---|
| 목록 조회 | 마운트 시 `load()` → GET **[코드]** | `GET /api/todos`, `created_at` 오름차순 **[코드]** | 구현 |
| 항목 추가 | 폼 submit → POST → 입력창 비움 → `load()` **[코드]** | `POST /api/todos`, `completed=False`로 insert **[코드]** | 구현 (빈 제목 검증 없음, §5 참조) |
| 완료 토글 | 체크박스 change → PATCH `{completed: !t.completed}` **[코드]**. 이후 `load()` 호출 없음 **[코드]** | `PATCH /api/todos/{key}` **[코드]** | 구현 (화면 갱신 여부 §5 참조) |
| 제목 수정 | UI 없음 **[코드]** | `PATCH`의 `title` 필드로 가능 **[코드]** | Backend만 구현 |
| 삭제 | 삭제 버튼 → DELETE → `load()` **[코드]** | `DELETE /api/todos/{key}`, 대상 없으면 404 **[코드]** | 구현 |
| 오류 표시·로딩 표시 | 없음 **[코드]** | — | 미구현 |

## 3. 데이터 흐름

### 3.1 조회 (공통 흐름)
1. `App` 마운트 → `useEffect` → `load()` **[코드]**
2. `fetch('http://localhost:8000/api/todos')` → Vite 출처(`localhost:5173`)에서 교차 출처 요청 → FastAPI CORS 미들웨어가 허용 **[코드]**
3. `get()` → `repo()`(캐시된 테이블 빌더) → `select('*').order('created_at').execute().data` → Supabase REST 호출 **[코드/추론]**
4. 행 배열(JSON) 반환 → `setItems(...)` → `items.map`으로 `id/title/completed` 렌더링 **[코드]**

### 3.2 추가
`input` 값 → `title` 상태 → submit → `POST {title}` → Pydantic `Create` 검증(문자열 여부만) → `insert({title, completed: False})` → DB가 `id/created_at` 생성 → 생성 행(`data[0]`) 201 응답 → Frontend는 응답 본문을 쓰지 않고 `setTitle('')` 후 `load()`로 전체 재조회 **[코드]**

### 3.3 토글
체크박스 → `PATCH /api/todos/{id} {completed: !t.completed}` → `Patch` 모델 → `model_dump(exclude_none=True)` → `update(values).eq('id', key)` → 갱신 행 응답 → Frontend는 응답을 쓰지 않고 상태도 바꾸지 않음 **[코드]**. 체크박스가 `checked={t.completed}`로 제어되므로 다음 `load()` 전까지 화면이 바뀌지 않을 것 **[추론]**

### 3.4 삭제
삭제 버튼 → `DELETE /api/todos/{id}` → `delete().eq('id', key)` → 삭제 행이 없으면 404, 있으면 `{"ok": true}` → Frontend는 응답 상태와 관계없이 `load()` **[코드]**

### 3.5 공통 특성
- Frontend는 어떤 요청에서도 `res.ok`나 상태코드를 확인하지 않는다 **[코드]**.
- Frontend는 서버 응답 본문 대신 전체 재조회(`load()`)로 화면을 맞춘다 (토글 제외) **[코드]**.

## 4. 의존 관계

| 모듈 | 호출·참조 대상 | 비고 |
|---|---|---|
| `frontend/index.html` | `/src.jsx` | 진입점 |
| `frontend/src.jsx` | `react`, `react-dom/client`, Backend HTTP API 4개 | API URL 4곳 하드코딩 |
| `backend/main.py` | `fastapi`, `fastapi.middleware.cors`, `pydantic`, `uuid`, `os`, `functools.lru_cache`, `dotenv`, `supabase` | 환경변수 2개 필수 |
| `backend/main.py` → DB | `public.todos` 컬럼 `id`, `title`, `completed`, `created_at` | 컬럼명이 코드에 문자열로 존재 |
| `backend/test_main.py` | `main.app`, `main.repo`, `fastapi.testclient`(→ `httpx`) | `repo`를 dependency override 키로 사용 |
| `supabase/schema.sql` | 없음 | Backend 코드와 컬럼명으로만 연결 |

**Frontend가 의존하는 API 응답 형태** **[코드]**: GET 응답이 배열이고 각 원소에 `id`, `title`, `completed`가 있어야 한다. POST·PATCH·DELETE의 응답 본문은 사용하지 않는다.

## 5. 결함 후보

수정하지 않고 기록만 한다. 상세 근거는 `docs/api-spec.md` 참조.

| ID | 위치 | 실제 동작 | 기대 동작과 근거 | 판정 |
|---|---|---|---|---|
| DC-01 | `backend/main.py:15-16, 23-25` | 공백·빈 문자열 제목이 저장되고 201 반환 **[추론]** | 422 **(근거: `test_main.py::test_blank_title`)** | 결함 후보 |
| DC-02 | `backend/main.py:30-31` | 존재하지 않는 id PATCH 시 200 `{"ok": true}` **[추론]** | 404 **(근거: `test_main.py::test_missing_update`, 같은 파일 DELETE의 404 처리와 일관성)** | 결함 후보 |
| DC-03 | `frontend/src.jsx:8` | 토글 후 `load()`나 상태 갱신이 없어 체크박스가 바뀌지 않음 **[추론]** | 토글 결과가 화면에 반영 — 명세 문서 없음. add/remove가 `load()`하는 코드 내부 일관성만 근거 | 결함 후보, 기대 동작 **확인 필요** |
| DC-04 | `frontend/src.jsx` 전체 | 요청 실패·4xx/5xx를 무시. GET이 오류 객체를 반환하면 `items.map`에서 런타임 오류 **[추론]** | 명세 없음 | **확인 필요** |
| DC-05 | `backend/main.py:28` vs Pydantic 422 | 같은 422라도 `detail`이 문자열(`"Empty patch"`)인 경우와 배열(검증 오류)인 경우가 섞임 **[추론]** | 명세 없음 | **확인 필요** |

## 6. 기술 부채

| 분류 | 내용 | 근거 |
|---|---|---|
| 입력 검증 부족 | `title`에 공백·길이 제한 없음 (`Create`, `Patch` 모두) | `backend/main.py:15-19` |
| 일관성 없는 not-found 처리 | DELETE는 404, PATCH는 200 | `backend/main.py:30-36` |
| 응답 모델 미선언 | `response_model`이 없어 Swagger에 응답 스키마가 나오지 않음 **[추론]** | `backend/main.py` |
| 예외 처리 없음 | Supabase 오류·환경변수 누락이 처리되지 않은 500으로 노출 **[추론]**. `create()`는 `data[0]`을 그대로 인덱싱 | `backend/main.py:14, 25` |
| 가독성 | 한 줄 함수, 빈 줄 없음, `get/create/update/delete`처럼 일반적인 함수명 | `backend/main.py` |
| 하드코딩 | API 주소 4회 반복, CORS 출처·포트 고정 | `frontend/src.jsx`, `backend/main.py:11` |
| Frontend 구조 | 컴포넌트 1개에 전부 압축, 오류·로딩 상태 없음, 중복된 `fetch` 패턴 | `frontend/src.jsx` |
| 테스트 부족 | 테스트 2개뿐 (POST 1, PATCH 1). GET·DELETE·정상 경로 테스트 없음. `FakeTable`에 `select/order/delete` 없음. Frontend·E2E 테스트 없음 | `backend/test_main.py` |
| 의존성 관리 | 버전 미고정, lockfile 없음. 설치 시점에 따라 동작이 바뀔 수 있음 (예: `model_dump`는 Pydantic v2 전용) | `requirements.txt`, `package.json` |
| 설정 파일 부재 | Vite 설정, pytest 설정, 린터, CI 없음 | 파일 목록 |
| 문서 부재 | API 명세·요구사항 문서 없음 (Swagger 자동 문서만 존재 **[추론]**) | 파일 목록 |
| 사소한 중복 | `.gitignore`에 `.env`, `!.env.example`이 두 번씩 있음 | `.gitignore` |

## 7. 유지보수 위험 (수정 시 영향 범위)

| 수정 대상 | 영향받는 곳 | 위험 |
|---|---|---|
| `Create` 검증 강화 (DC-01) | Frontend `add()` | Frontend가 422를 확인하지 않으므로 실패해도 입력창만 비워지고 사용자에게 알림이 없을 것 **[추론]**. 정상 제목 입력은 영향 없음 |
| PATCH not-found 처리 (DC-02) | Frontend `toggle()`, `test_missing_update` | Frontend는 응답을 안 보므로 화면 영향은 없을 것 **[추론]**. 정상 갱신 응답 형태는 유지해야 함 |
| `toggle()` 갱신 방식 (DC-03) | GET 호출 횟수, 체크박스 렌더링 | `load()` 추가 시 요청 1회 증가. 낙관적 갱신으로 바꾸면 실패 시 화면·DB 불일치 가능 |
| `repo()` 이름·시그니처 | `test_main.py`의 `dependency_overrides[repo]` | 이름을 바꾸거나 다른 의존성으로 감싸면 테스트가 실제 Supabase에 연결을 시도함 **[추론]** |
| `repo()`의 `lru_cache` | 환경변수 변경 반영, 테스트 격리 | 프로세스가 떠 있는 동안 클라이언트가 고정됨. 키 변경 시 재시작 필요 **[추론]** |
| GET 응답 필드 | Frontend 렌더링 | `id`, `title`, `completed` 이름·타입이 바뀌면 화면이 깨짐 |
| DB 컬럼명·제약 | Backend 쿼리 문자열, Frontend 렌더링 | 컬럼명이 코드에 문자열로 흩어져 있어 컴파일 단계 검증이 없음 |
| 포트·호스트·CORS | `src.jsx`의 하드코딩 URL, CORS 허용 출처 | 한쪽만 바꾸면 CORS 오류. `127.0.0.1`로 접속해도 차단됨 **[추론]** |
| 의존성 업그레이드 | Pydantic·supabase-py API | 버전 미고정이라 재설치만으로 동작이 달라질 수 있음 |
| `FakeTable` 수정 | 모든 백엔드 테스트 | 실제 supabase-py 체이닝과 다르게 만들면 테스트가 통과해도 실제 동작은 다를 수 있음 |

## 8. 추가 확인 필요 사항

1. 의존성 설치 후 `python -m pytest -v` 실행 결과. README는 2건 실패를 예상하며, 코드 분석상 DC-01·DC-02 때문일 것으로 추론한다.
2. `npm run dev`로 Frontend가 플러그인 없이 JSX를 처리하는지.
3. 테스트 Supabase 프로젝트로 서버를 띄워 DC-01~DC-03을 실제 재현.
4. DC-03~DC-05의 기대 동작(사용자·요구사항 결정 필요).
5. Git 저장소 초기화 여부와 시점 (현재 저장소 아님).
