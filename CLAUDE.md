# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 프로젝트 개요

기존 ToDo 시스템(legacy-v1)을 분석·수정하는 Brownfield 실습 프로젝트다. 의도된 결함이 포함되어 있으며 운영 배포를 금지한다.

| 구분 | 내용 | 근거 |
|---|---|---|
| Backend | Python 3.10+, FastAPI, Supabase Python client, python-dotenv, uvicorn | `README.md`, `backend/requirements.txt` |
| 테스트 | pytest, httpx(FastAPI `TestClient`) | `backend/requirements.txt`, `backend/test_main.py` |
| Frontend | Node.js 20+, React 19, Vite 6 (Vite 설정 파일 없음) | `README.md`, `frontend/package.json` |
| DB | Supabase(PostgreSQL) `public.todos`, RLS 활성 | `supabase/schema.sql` |

의존성 버전은 고정되어 있지 않다 (`requirements.txt`는 버전 미지정, `package.json`은 `^` 범위). 린터·포매터 설정은 없다.

## 디렉터리 구조

```
.
├── CLAUDE.md               Claude Code 작업 지침 (이 파일)
├── README.md               실습 안내, 준비·실행 방법, 실습 규칙
├── .gitignore              .env·가상환경·캐시·빌드·Playwright 결과물 제외 (.env.example은 포함)
├── backend/
│   ├── main.py             FastAPI 앱 전체: CORS, repo() DB 주입, 요청 모델, CRUD 엔드포인트 4개
│   ├── test_main.py        pytest 테스트, FakeTable로 Supabase 대체
│   ├── requirements.txt    Python 의존성 (버전 미지정)
│   └── .env.example        SUPABASE_URL, SUPABASE_SECRET_KEY 빈 템플릿 (.env는 직접 생성)
├── frontend/
│   ├── index.html          진입 HTML, /src.jsx를 모듈로 로드
│   ├── src.jsx             React 앱 전체: 목록 조회·추가·완료 토글·삭제 UI와 fetch 호출
│   └── package.json        dev(vite)·build(vite build) 스크립트, React·Vite 의존성
├── supabase/
│   └── schema.sql          public.todos 테이블 생성 + RLS 활성화
└── docs/
    └── progress.md         모듈·STEP별 진행 상태와 실행 기록
```

- 앱 코드는 `backend/main.py`와 `frontend/src.jsx` 두 파일에 모두 들어 있다. 계층·모듈 분리가 없으므로 수정 영향 범위는 해당 파일 전체와 이를 호출하는 반대편(Backend ↔ Frontend)까지 확인한다.
- Vite 설정 파일, lockfile, 테스트 설정 파일(pytest.ini 등), CI 설정, Playwright 테스트는 없다.
- 실행 후 생기는 `backend/.env`, `.venv/`, `__pycache__/`, `.pytest_cache/`, `frontend/node_modules/`, `dist/`는 `.gitignore` 대상이다.

## 실행 및 테스트

환경 설정 (프로젝트 루트):
```bash
cp backend/.env.example backend/.env                 # Windows PowerShell: Copy-Item backend/.env.example backend/.env
```
`SUPABASE_URL`, `SUPABASE_SECRET_KEY`(서버 전용 키)를 별도 테스트 Supabase 프로젝트 값으로 설정한다.

Backend (`backend/`에서 실행):
```bash
python -m pip install -r requirements.txt
python -m pytest -v
python -m pytest test_main.py::<테스트명> -v           # 단일 테스트
python -m uvicorn main:app --reload --port 8000
```

Frontend (`frontend/`에서 실행):
```bash
npm install
npm run dev -- --host localhost --port 5173 --strictPort
npm run build
```

- 앱 http://localhost:5173, API http://localhost:8000/api/todos, Swagger http://localhost:8000/docs
- `localhost`와 `127.0.0.1`을 혼용하지 않는다. CORS는 `http://localhost:5173`만 허용한다 (`backend/main.py`).

## 아키텍처

- **Backend** — `backend/main.py` 단일 FastAPI 앱. `repo()`가 `lru_cache`로 Supabase `todos` 테이블 쿼리 빌더를 생성하고, 각 엔드포인트가 `Depends(repo)`로 주입받는다.
- **API 계약** — `GET /api/todos`(created_at 순 목록), `POST /api/todos`(201, body `{title}`), `PATCH /api/todos/{key}`(body `{title?, completed?}`, 빈 body는 422), `DELETE /api/todos/{key}`(`{"ok": true}`, 대상 없으면 404). `key`는 UUID이며 형식이 틀리면 FastAPI가 422를 반환한다.
- **테스트 격리** — `backend/test_main.py`는 `app.dependency_overrides[repo] = FakeTable`로 Supabase를 대체한다. `FakeTable`은 엔드포인트가 쓰는 쿼리 체인(`insert/update/eq` → `execute().data`)을 흉내 내며, 다른 엔드포인트를 테스트하려면 해당 메서드(`select/order/delete` 등)를 추가해야 한다.
- **Frontend** — `frontend/src.jsx` 단일 React 컴포넌트. `index.html`이 `/src.jsx`를 직접 로드하고, API 주소 `http://localhost:8000`이 하드코딩되어 있다.

## 개발 규칙

- 기존 정상 기능과 위 API 계약을 보존한다.
- 코드 수정 전에 원인과 영향 범위(Backend·Frontend·테스트·DB)를 분석한다.
- 수정 계획을 제시하고 사용자 승인 후 수정한다.
- 필요한 최소 범위만 변경한다. 리팩토링 시 외부 동작을 유지한다.
- 요청하지 않은 기능은 구현하지 않는다.

## 테스트 규칙

- 코드 수정 전에 결함을 재현하는 실패 테스트를 확보하고, 수정 후 재테스트와 회귀 테스트를 수행한다.
- 기존 테스트를 임의로 삭제하거나 기대값을 변경하지 않는다.
- 단위 테스트와 DB 의존성을 격리하는 테스트는 실제 DB 대신 Test Double(`dependency_overrides`)을 사용한다.
- 실제 DB 연동 검증은 별도 테스트 Supabase 프로젝트에서만 수행한다 (보안 규칙의 DB 항목 참고).
- 환경 오류(의존성 설치 실패, `.env` 누락, 포트 충돌 등)와 애플리케이션 결함을 구분한다. 환경 오류는 결함 재현으로 간주하지 않는다.
- 실행하지 않은 테스트·검사를 PASS로 기록하지 않는다. 결과에는 실행 명령과 종료 코드를 남긴다.

## 문서 관리 규칙

- 분석 및 테스트 결과는 `docs/`에 기록한다.
- 코드 변경 시 관련 명세(README, API 계약, `supabase/schema.sql`)의 변경 필요성을 확인한다.
- 요구사항 및 명세 변경은 사용자 승인 후 수행한다.
- 실제 확인한 정보와 검증 결과만 기록한다.

## Git 규칙

- 작업 전 Git 상태와 현재 브랜치를 확인한다. 저장소가 없으면 임의로 `git init` 하지 않고 사용자에게 보고한다.
- 기존 사용자의 변경사항(소스, `.env` 포함)을 임의로 덮어쓰지 않는다.
- Git Commit, Push, PR Merge 및 배포는 사용자 승인 후 수행한다. Commit 전 변경 내용, 테스트 결과, 커밋 메시지를 제시한다.
- 파일 삭제, 강제 Push, Git 이력 재작성은 사용자 승인 후 수행한다.

## 보안 규칙

**비밀정보**
- API Key와 환경변수의 실제 값을 출력·기록·커밋하지 않는다. `.env` 확인이 필요하면 값이 아니라 키 존재 여부만 확인한다.
- `SUPABASE_SECRET_KEY`는 RLS를 우회하는 서버 전용 키다. `backend/.env`에만 두고, Frontend 코드·`VITE_` 환경변수·브라우저로 전달하지 않는다.
- `.gitignore`의 `.env`, `.env.*` 제외 규칙을 유지한다. `backend/.env.example`에는 실제 값을 넣지 않는다.
- 소스·테스트·`docs/`·커밋 메시지에 키, URL 등 실제 접속 정보를 하드코딩하지 않는다.

**DB**
- 운영 DB에는 접근하지 않는다. DB 작업은 별도 테스트 Supabase 프로젝트에서만 수행한다.
- DB 데이터 삭제와 DB 구조 변경(`supabase/schema.sql` 적용 포함)은 사용자 승인 후 수행한다.
- 기존 테이블을 삭제하지 않는다. `todos`의 RLS를 해제하지 않으며, RLS 정책 추가·변경은 사용자 승인 후 수행한다.

**API 노출 범위**
- API에는 인증이 없다. uvicorn을 기본 바인딩(127.0.0.1)으로 실행하고, `--host 0.0.0.0` 등 외부 노출 설정은 사용자 승인 후 사용한다.
- CORS 허용 출처(`http://localhost:5173`)를 `*` 등으로 넓히지 않는다. 변경이 필요하면 사용자 승인 후 수행한다.

**의존성**
- 의존성 추가·제거·버전 변경은 사용자 승인 후 수행한다 (`requirements.txt`, `package.json`).
