# SkyWith

LLM 에이전트가 틀려도 사고가 나지 않게 만드는 백엔드 개발자입니다.

LLM을 서비스에 붙이면서 같은 문제를 여러 번 만났습니다. 모델은 날짜를 바꾸고, 없는 약속을 하고, 같은 입력에 다른 답을 냅니다. 그래서 돈이나 법이 걸린 판단은 일반 코드로 정하고, 모델 출력은 검사를 통과해야만 내보내고, 위험한 행동 앞에서는 사람 승인을 받는 구조를 만들어 왔습니다. 정말 나아졌는지는 조건을 바꿔 돌려 보고 숫자로 확인합니다.

인덕대학교 컴퓨터소프트웨어학과(2027년 졸업 예정)에 다니고 있고, 고려대학교 지능정보 아카데미 8기를 수료하는 중입니다.

[블로그](https://hskywith.tistory.com)

## Projects

### [agent-harness](https://github.com/SkyWith628/agent-harness)

LLM 기능마다 다시 짜던 "검증, 재시도, 사람 승인, 안전한 대체 결과" 흐름을 하나로 묶은 LangGraph 템플릿입니다. 2026.11 · 개인

- Persona_ize의 첨삭과 직구곰의 CS 응대를 같은 하네스로 돌리고, 검증기와 대체 결과만 바꿔 끼웁니다. 다음 단계는 모델이 아니라 상태만 보는 함수가 정합니다.
- 골든셋 30건을 조건마다 3번씩 돌려, 재생성 1회로 쓸 수 있는 결과가 첨삭 51% → 77%, CS 38% → 64%가 되는 것과 검증기를 끄면 잘못된 답이 47%, 24% 나가는 것을 확인했습니다(합성 데이터).
- 같은 스레드를 다시 실행하면 답변이 두 번 발송되는 버그를 리뷰에서 찾아 회귀 테스트로 막았습니다. pytest 185개.

`Python` `LangGraph` `SQLite`

### [Persona_ize](https://github.com/SkyWith628/persona-ize)

받는 사람에 맞게 메시지 말투를 바꾸되 날짜·약속·의도는 바꾸지 않는 AI 첨삭 서비스입니다. 2026.11 ~ 진행 중 · 4인 팀장, 개발 전담

- 다시 쓴 문장이 원문의 날짜, 숫자, 약속을 지켰는지 규칙으로 검사합니다. 실패하면 한 번 다시 쓰고, 그래도 안 되면 원문을 돌려줍니다.
- 맥락을 얼마나 넣어야 하는지 4가지 조건으로 192회 비교했습니다. 대화 그래프(Neo4j)는 토큰을 1.62배 쓰는데 나아진 사례가 적어서 기본값에서 뺐습니다.
- 백엔드 pytest 1,650개, Docker Compose와 Caddy로 배포, 아이폰 앱(SwiftUI)은 CI에서 빌드합니다.

`FastAPI` `LangGraph` `Claude` `PostgreSQL + pgvector` `Neo4j` `SwiftUI`

### [skywith-marketplace](https://github.com/SkyWith628/skywith-marketplace)

Claude Code에게 글로 부탁하던 규칙 중 어기면 사고가 되는 것들을 훅으로 옮긴 개인 플러그인입니다. 2026.11 · 개인

- force push, `reset --hard`, 공개 레포 푸시, 비밀 파일 읽기는 실행 전에 묻습니다. 레포 공개 여부를 확인하지 못하면 공개로 간주합니다.
- 턴이 끝나기 직전에 프로젝트의 검사 명령을 돌리고, 실패하면 종료를 보류합니다.
- 서브에이전트 위임 기준은 5개월치 세션 기록에서 호출 42건을 집계해 정했습니다. 테스트 26개.

`Node.js` `Claude Code Hooks`

### [직구곰](https://github.com/SkyWith628/jikgugom)

해외 상품을 국내 쇼핑몰에 올려 파는 구매대행 자동화입니다. 2026.04 ~ 06 · 개인

- 인증 필터, 마진 계산, 발주는 일반 코드로 짜고, LLM은 시장성 평가, 상세페이지 작성, CS 응대에만 썼습니다.
- 주문이 들어오면 현재 원가로 이익을 다시 계산해서 적자나 품절이면 발주하지 않고 승인 큐로 보냅니다. 같은 주문은 DB 제약으로 한 번만 발주됩니다.
- pytest 311개. API 키 없이도 mock 모드로 전체 흐름이 돕니다.

`Python` `FastAPI` `SQLAlchemy` `Gemini` `Next.js`

### [CodeSage](https://github.com/SkyWith628/codesage)

PR이 열리면 바뀐 코드만 골라 리뷰 코멘트를 다는 GitHub App 봇입니다. 2026.02 ~ 04 · 개인

- Webhook은 서명만 확인하고 바로 응답하고, LLM 리뷰는 Redis 큐 뒤의 Worker가 처리합니다. 리뷰가 길어져도 GitHub 쪽 타임아웃에 걸리지 않습니다.
- 새 커밋이 올라오면 바뀐 부분만 다시 리뷰해서 같은 지적이 반복되지 않습니다. pytest 55개.

`FastAPI` `Redis` `PostgreSQL` `Gemini` `Docker`

### [AI Radar](https://github.com/SkyWith628/ai-radar)

GitHub, 논문, 커뮤니티에서 새로 뜬 AI 소식을 모아 한국어로 요약하는 개인 대시보드입니다. 2026.11 ~ 진행 중 · 개인

- 수집한 외부 글은 데이터로만 다루고, LLM 출력은 JSON 스키마를 통과해야 저장합니다. 본문 추출에는 SSRF 검사를 넣었습니다.
- '주목' 기준을 고정 점수로 잡았다가 첫 150건에서 한 건도 안 걸려서, 최근 7일 분포의 상위 15%로 바꿨습니다.
- pytest 169개, 수집기 8개(소스 6종).

`FastAPI` `PostgreSQL + pgvector` `Docker`

## Other Projects

| 프로젝트 | 기간 | 내용 |
| --- | --- | --- |
| [CHECKMATE](https://github.com/SkyWith628/checkmate) | 2026.03 ~ 05 | 주얼리 쇼핑몰을 Next.js와 Supabase로 다시 만들고, 주문 금액·재고 판단을 DB 함수와 RLS 정책 53개로 옮겼습니다. 2인 팀, React 과정 최종 프로젝트 우수상 |
| [경쟁사 모니터링 Agent](https://github.com/SkyWith628/competitor-monitoring-agent) | 2026.11 | SPA 4개 브랜드의 변화를 모아 주간 리포트를 보내는 에이전트. 4인 팀에서 PM과 플랫폼을 맡아 단계별 데이터 형식, 폴더 소유권, 브랜치 보호를 정했습니다. pytest 348개 |
| [OBLIGE](https://github.com/SkyWith628/oblige) | 2026.05 ~ 06 | 공병 사진을 YOLOv8로 인식해 포인트로 돌려주는 ESG 쇼핑몰. 글로컬 프로젝트 팀에서 개발 단독 담당 |
| [케어노트AI](https://github.com/SkyWith628/carenote-ai) | 2026.09 ~ 10 | 요양보호사의 음성 기록을 방문요양 기록지 초안으로 바꾸는 서비스 기획. 지능정보 SW 아이디어 경진대회 우수상 |
| [Snip](https://github.com/SkyWith628/url-shortener) | 2026.11 | URL 단축 서비스. 컨테이너 3개를 ECS Fargate에 배포하고, 동시 생성 20건에서 중복 0을 확인했습니다 |
| [toss-llm-trader](https://github.com/SkyWith628/toss-llm-trader) | 2026.08 ~ 11 | LLM 매매가 Buy&Hold보다 나은지 미래 데이터를 엿보지 않는 조건에서 재는 실험 하네스. 테스트 162개 |
| [환율과 코스피](https://github.com/SkyWith628/kospi-exchange-analysis) | 2025.09 ~ 12 | 환율이 코스피 수익률에 주는 영향을 상관·회귀·PCA·ARIMA로 분석. KIPS 양식 논문, 학과 세미나 발표 |
| [shop69](https://github.com/SkyWith628/php_shop_project) | 2025 1학기 | 프레임워크 없이 PHP·MySQL로 만든 첫 쇼핑몰. 온라인쇼핑몰 개발 경진대회 은상 |

## Tech Stack

| 영역 | 사용 기술 |
| --- | --- |
| Backend | Python, FastAPI, SQLAlchemy, Redis |
| LLM | LangGraph, Claude API, Gemini API, Claude Code Hooks |
| Database | PostgreSQL (pgvector, RLS), SQLite, Neo4j, MySQL |
| Infra | Docker Compose, GitHub Actions, AWS ECS Fargate, Caddy |
| Frontend | Next.js, TypeScript, SwiftUI |

## Awards

| 날짜 | 내용 |
| --- | --- |
| 2026.06 | React 웹 프론트엔드 과정 최종 프로젝트 우수상 (CHECKMATE) |
| 2026 | 지능정보 SW 아이디어 경진대회 우수상, 고려대 지능정보 아카데미 (케어노트AI) |
| 2026.03 | 성적우수상 (2025-2학기) |
| 2025.12 | Laravel 웹 솔루션 경진대회 은상 |
| 2025.09 | 대학생 핵심역량진단(K-CESA) 최우수상 |
| 2025.06 | 온라인쇼핑몰 개발 경진대회 은상 (shop69) |
| 2024.12 | C++ 사용 설명서 경진대회 장려상 |
| 2024.11 | Smart DBMS 경진대회 동상 |

## Activities

- 컴퓨터소프트웨어학과 학생회장, 총학생회 기획부장
- 전공 멘토: iOS 프로그래밍 기초(2025), 데이터베이스·Java·PHP 쇼핑몰 실무(2026)
- 글로벌 인덕 리더스쿨 팀장 (2024, 2026)
