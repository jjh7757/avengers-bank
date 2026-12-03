> **보관된 저장소(2026-12-03).** 이 뼈대는 은행 AI 에이전트 프로젝트 <https://github.com/jjh7757/langgraph_mini> 의 `bank/` 로 이어졌습니다(계좌 · 이체 · 카드 · 청구서 · 다른 은행 이체 구현). 설계 문서는 그쪽 `bank/docs/initial-design-avengers-bank/` 에도 있습니다.

# AvengersBank

은행 서비스 백엔드: FastAPI + SQLAlchemy(async) + PostgreSQL + Alembic

## 문서

| 문서 | 내용 |
|---|---|
| [docs/ERD.md](docs/ERD.md) | ER 다이어그램 (Mermaid), 코드에서 지킬 규칙 · 원본: [AvengersBankDiagram.drawio](docs/AvengersBankDiagram.drawio) |
| [docs/API_ENDPOINTS.md](docs/API_ENDPOINTS.md) | API 엔드포인트 목록, 요청·응답 형식, 구현 상태 |
| [docs/PROJECT_STRUCTURE.md](docs/PROJECT_STRUCTURE.md) | 폴더 구조, 계층(router → service → repository) 설명, 역할 분담 |

## 시작하기

[uv](https://docs.astral.sh/uv/)와 PostgreSQL이 필요합니다.

```bash
uv sync
cp .env.example .env
```

`.env`에 `DATABASE_URL`과 `JWT_SECRET_KEY`(32자 이상)를 채웁니다.

```bash
uv run alembic revision --autogenerate -m "create initial tables"
uv run alembic upgrade head
uv run fastapi dev
```

API 문서: http://127.0.0.1:8000/docs

## 테스트

```bash
uv run pytest
```

테스트는 SQLite로 돌아가서 PostgreSQL 없이도 실행됩니다.

## 현재 상태

| 도메인 | 상태 |
|---|---|
| users | ✅ 회원가입, 로그인, 내 정보 조회 |
| products, accounts, transfers, cards | 📝 모델(테이블)만 완성. router·service·repository는 TODO 주석 |
