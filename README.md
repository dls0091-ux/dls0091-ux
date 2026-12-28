# dls0091-ux

**AI-assisted development · Automated test verification · Transparent mock/local vs production separation**

---

## 한국어

### 소개

AI 보조 개발을 활용해 웹·백엔드·자동화·테스트 중심의 소프트웨어를 만듭니다.
만든 것의 동작은 실제로 실행되는 자동 테스트와 CI로 확인하고, 검증된 범위와
아직 검증되지 않은 범위를 문서에 그대로 구분해 적습니다.

### 작업 원칙

- **AI-assisted development** — AI 코딩 도구의 도움을 받아 작성하되, 코드와 테스트는
  직접 검토하고 재현 가능한 상태로 유지합니다.
- **Automated test verification** — 표준 라이브러리만으로 돌아가는 테스트와 CI를 두고,
  문서의 모든 주장을 실제 테스트 이름과 연결합니다.
- **Transparent mock/local vs production separation** — 로컬에서 검증한 범위(MOCK AI,
  SQLite, 표준 라이브러리)와 검증하지 않은 범위(실제 유료 API 연동, 클라우드 배포,
  대규모 부하)를 저장소 README에 명시적으로 나눠 적습니다.

### 프로젝트

| 프로젝트 | 상태 | 설명 |
|---|---|---|
| [`multi-tenant-ai-backend-starter`](https://github.com/dls0091-ux/multi-tenant-ai-backend-starter) | **공개 (MIT)** | 멀티테넌트 AI API 프록시 백엔드 스타터 — 팀 격리(RLS 모델), 토큰·비용 사전 예약 및 원자적 정산, 동시 로그인 잠금·계정 열거 방지, 서버 측 API 키, SSE 스트리밍, `unittest` 79개 자동 테스트, GitHub Actions CI, PostgreSQL RLS 참고 DDL |
| `referral-workflow-engine` | 예정 | 자동화 워크플로 엔진 (추가 예정) |

> `multi-tenant-ai-backend-starter`의 로컬 검증 범위(MOCK AI, SQLite, 표준 라이브러리)와 미검증 범위(실제 LLM 연동, 클라우드 배포, 실 PostgreSQL 실행, 대규모 부하)는 해당 저장소 README에 투명하게 명시되어 있습니다.

### 연락

이 계정의 저장소 Issues를 통해 연락 주세요.

---

## English

### About

I build web, backend, automation and testing-focused software with **AI-assisted
development**. Behaviour is backed by automated tests and CI, and each README
clearly separates what was verified locally from what was not.

### Working principles

- **AI-assisted development** — built with AI coding assistance; code and tests are
  reviewed and kept reproducible.
- **Automated test verification** — standard-library tests and CI; every claim in
  the docs maps to a named test.
- **Transparent mock/local vs production separation** — the README states what is
  verified locally (MOCK AI, SQLite, standard library) and what is not (real paid
  provider integration, cloud deployment, large-scale load).

### Projects

| Project | Status | Summary |
|---|---|---|
| [`multi-tenant-ai-backend-starter`](https://github.com/dls0091-ux/multi-tenant-ai-backend-starter) | **Public (MIT)** | Multi-tenant AI API proxy backend starter — team isolation (RLS model), token/cost pre-reservation and atomic settlement, atomic login lockout and account-enumeration defense, server-side API keys, SSE streaming, 79 `unittest` tests, GitHub Actions CI, PostgreSQL RLS reference DDL |
| `referral-workflow-engine` | Planned | Automation workflow engine (coming later) |

> Verified locally (MOCK AI, SQLite, Python standard library) vs. not yet verified (real LLM integration, cloud deployment, live PostgreSQL server, large-scale load) are explicitly separated in the repository README.

### Contact

Open a GitHub issue on this account's repositories.
