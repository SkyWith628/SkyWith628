<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:4F46E5,100:06B6D4&height=200&section=header&text=SkyWith&fontSize=60&fontColor=FFFFFF&fontAlignY=36&desc=Agentic%20Engineering%20%C2%B7%20Harness%20Engineering%20%C2%B7%20Backend&descSize=18&descAlignY=58&animation=fadeIn" width="100%" alt="SkyWith" />

<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
<img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
<img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangGraph" />
<img src="https://img.shields.io/badge/Claude_API-D97757?style=for-the-badge&logo=anthropic&logoColor=white" alt="Claude API" />
<br />
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
<img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" alt="Redis" />
<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
<img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions" />

<a href="https://hskywith.tistory.com"><img src="https://img.shields.io/badge/Blog-Tistory-000000?style=for-the-badge&logo=tistory&logoColor=white" alt="Blog" /></a>

</div>

**LLM이 틀려도 서비스는 틀리지 않게 만드는 백엔드 개발자입니다.**

지금은 4인 팀장으로 메시지 첨삭 서비스 [Persona_ize](https://github.com/SkyWith628/persona-ize)를 만들고 있습니다. AI가 문장을 다듬다 보면 "내일 오전까지"가 "최대한 빨리"로 바뀌기도 해서, 다시 쓴 문장에 원문의 날짜와 약속이 남아 있는지 코드로 검사하고 통과하지 못하면 원문을 돌려주게 했습니다. 어떤 맥락을 넣어야 첨삭이 나아지는지도 4가지 조건을 192번 돌려 보고 정했습니다.

이렇게 프로젝트마다 다시 짜던 검증, 재시도, 사람 승인 흐름은 [agent-harness](https://github.com/SkyWith628/agent-harness)로 떼어 냈습니다. 같은 코드로 직구곰의 고객 응대를 돌려 보니, 검증을 껐을 때 24% 나가던 잘못된 답이 켰을 때는 한 건도 나가지 않았습니다.

인덕대학교 컴퓨터소프트웨어학과 2027년 졸업 예정이고, 신입 AI Agent Engineer, 에이전틱·하네스 엔지니어링, 백엔드 자리를 찾고 있습니다.

## Projects

<table>
<tr>
<td width="50%" valign="top">

### [agent-harness](https://github.com/SkyWith628/agent-harness)
<sub>2026.11 · 개인</sub>

검증·재시도·사람 승인·대체 결과를 묶은 LangGraph 하네스 템플릿

재생성 1회로 쓸 수 있는 결과 51% → 77%, pytest 185개

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" /> <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white" alt="LangGraph" /> <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite" />

</td>
<td width="50%" valign="top">

### [Persona_ize](https://github.com/SkyWith628/persona-ize)
<sub>2026.11 ~ 개발 중 · 4인 팀장, 개발 전담</sub>

받는 사람에 맞게 말투를 바꾸되 날짜·약속은 지키는 AI 첨삭 서비스

컨텍스트 4조건 192회 비교, pytest 1,650개

<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" /> <img src="https://img.shields.io/badge/Claude_API-D97757?style=flat-square&logo=anthropic&logoColor=white" alt="Claude API" /> <img src="https://img.shields.io/badge/pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="pgvector" /> <img src="https://img.shields.io/badge/Neo4j-4581C3?style=flat-square&logo=neo4j&logoColor=white" alt="Neo4j" />

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [skywith-marketplace](https://github.com/SkyWith628/skywith-marketplace)
<sub>2026.11 · 개인</sub>

Claude Code용 하네스. 위험 명령은 실행 전에 묻고, 검사가 실패하면 종료를 보류

가드 2개, 종료 전 검증 훅, 테스트 26개

<img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js" /> <img src="https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=anthropic&logoColor=white" alt="Claude Code" />

</td>
<td width="50%" valign="top">

### [직구곰](https://github.com/SkyWith628/jikgugom)
<sub>2026.04 ~ 06 · 개인</sub>

마진·발주는 코드로, 상품 평가와 CS만 LLM에 맡긴 구매대행 자동화

적자 주문 자동 발주 차단, pytest 311개

<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" /> <img src="https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white" alt="SQLAlchemy" /> <img src="https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" alt="Gemini" />

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [CodeSage](https://github.com/SkyWith628/codesage)
<sub>2026.02 ~ 04 · 개인</sub>

PR diff만 골라 리뷰 코멘트를 다는 GitHub App 봇

Webhook·Redis 큐·Worker 분리, pytest 55개

<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" /> <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis" /> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />

</td>
<td width="50%" valign="top">

### [AI Radar](https://github.com/SkyWith628/ai-radar)
<sub>2026.11 ~ 개발 중 · 개인</sub>

새로 뜬 AI 레포·논문·소식을 모아 한국어로 요약하는 개인 대시보드

수집기 8개, 프롬프트 인젝션·SSRF 방어, pytest 169개

<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" /> <img src="https://img.shields.io/badge/pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="pgvector" /> <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />

</td>
</tr>
</table>

<details>
<summary><b>설계하면서 고민한 것</b></summary>
<br />

- **agent-harness**: 다음 단계를 모델이 아니라 상태만 보는 함수가 정하게 했습니다. 같은 입력이 같은 경로를 타야 테스트할 수 있어서, 모델이 스스로 경로를 고르는 유연성은 포기했습니다.
- **직구곰**: 주문이 들어오면 현재 원가로 이익을 다시 계산하고, 적자거나 품절이면 발주하지 않고 승인 큐로 보냅니다. Amazon 결제는 되돌릴 수 없어서 자동화하지 않았습니다.
- **Persona_ize**: Neo4j 대화 그래프가 가장 좋을 거라 예상했지만, 측정해 보니 토큰은 1.62배 쓰는데 나아진 사례가 적어서 기본값에서 뺐습니다.

</details>

## Other Projects

| 프로젝트 | 기간 | 내용 |
| :-- | :-: | :-- |
| [CHECKMATE](https://github.com/SkyWith628/checkmate) | 2026.03 ~ 05 | 주얼리 쇼핑몰을 Next.js·Supabase로 다시 만들고 주문 금액·재고 판단을 DB 함수와 RLS 정책 53개로 옮김 · 2인 팀, 우수상 |
| [경쟁사 모니터링 Agent](https://github.com/SkyWith628/competitor-monitoring-agent) | 2026.11 | 4인 팀 PM·플랫폼 담당. 단계별 데이터 형식, 폴더 소유권, 브랜치 보호 규칙을 정함 |
| [Snip](https://github.com/SkyWith628/url-shortener) | 2026.11 | URL 단축 서비스를 컨테이너 3개로 나눠 AWS ECS Fargate에 배포 |
| [toss-llm-trader](https://github.com/SkyWith628/toss-llm-trader) | 2026.08 ~ 11 | LLM 매매가 Buy&Hold보다 나은지 미래 데이터를 엿보지 않는 조건에서 재는 실험 |
| [OBLIGE](https://github.com/SkyWith628/oblige) | 2026.05 ~ 06 | 공병 사진을 YOLOv8로 인식해 포인트로 돌려주는 ESG 쇼핑몰 · 팀 프로젝트 개발 단독 담당 |
| [케어노트AI](https://github.com/SkyWith628/carenote-ai) | 2026.09 ~ 10 | 요양보호사 음성 기록을 방문요양 기록지 초안으로 바꾸는 서비스 기획 · 우수상 |
| [환율과 코스피](https://github.com/SkyWith628/kospi-exchange-analysis) | 2025.09 ~ 12 | 환율이 코스피 수익률에 주는 영향을 회귀·PCA·ARIMA로 분석 · 학과 세미나 발표 |
| [shop69](https://github.com/SkyWith628/php_shop_project) | 2025 | 프레임워크 없이 PHP·MySQL로 만든 첫 쇼핑몰 · 은상 |

## Awards

| 연도 | 수상 | 프로젝트 |
| :-: | :-- | :-- |
| 2026 | React 웹 프론트엔드 과정 최종 프로젝트 우수상 | CHECKMATE |
| 2026 | 지능정보 SW 아이디어 경진대회 우수상, 고려대 지능정보 아카데미 | 케어노트AI |
| 2025 | Laravel 웹 솔루션 경진대회 은상 | |
| 2025 | 온라인쇼핑몰 개발 경진대회 은상 | shop69 |
| 2025 | K-CESA 핵심역량진단 최우수상 | |
| 2024 | Smart DBMS 경진대회 동상 | |

## Activities

- 컴퓨터소프트웨어학과 학생회장, 총학생회 기획부장
- 전공 멘토: iOS 프로그래밍 기초 2025, 데이터베이스·Java·PHP 쇼핑몰 실무 2026

<br />

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:4F46E5,100:06B6D4&height=100&section=footer" width="100%" alt="" />

</div>
