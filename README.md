# 고진석 포트폴리오

> 정확성이 중요한 서비스에서 LLM을 통제하고, 그 결과를 수치로 검증하는 개발자입니다.

- GitHub: https://github.com/jinko0404
- 이메일: kojinsug0404@gmail.com
- 팀 프로젝트 [FinSight AI — 공시 데이터 기반 기업 재무 분석](#finsight-ai)
- 개인 프로젝트 [PDF Report Agent — PDF 보고서 검색·비교와 원문 근거 확인](#pdf-report-agent)

---

## FinSight AI

### 프로젝트 한눈에 보기

**공시 기반 기업 재무 탐색·비교·분석 AI Agent**

| 항목 | 내용 |
|---|---|
| 기간 / 팀 | 2026.12 · 4인 팀 (PM·프론트, 데이터, AI, Agent·백엔드) |
| 내 역할 | **AI Engineer** (재무 계산 엔진, LLM 분석 설계, AI 평가) |
| 데이터 | DART 재무제표 + KRX 상장 목록, 상장기업 약 2,600개 |
| 기술 | Python, FastAPI, Pydantic, pandas, SQLite, OpenAI API, React, pytest |

#### 담당 시스템 아키텍처
<img width="703" height="346" alt="image" src="https://github.com/user-attachments/assets/8310da3a-8a40-4d40-850c-5d3766bad44c" />

#### 서비스 화면 및 소개
![서비스 화면](https://github.com/KING-LEORIC/finscope-agent/raw/dev/docs/images/explore.png)

재무 조건 검색, 기업 비교, 자연어 질의(Agent)를 지원하는 서비스입니다. **LLM이 재무 숫자를 지어내지 못하게 만드는 것**을 가장 중요한 설계 목표로 삼았습니다.

### 내가 맡은 범위

| 영역 | 내용 | 위치 |
|---|---|---|
| 재무 계산 | 재무지표 6종, 추세 판정, 검색·필터·통계, 기업 비교 | `backend/app/finance` |
| LLM 분석 | LLM 클라이언트, 프롬프트·스키마, 분석 보고서 생성과 검증 | `backend/app/llm` |
| AI 평가 | 질문 세트 설계, 실제 SQLite·실제 LLM 평가, 결과 보고서 | `reports/C` |
| 협업 | Agent·API 담당과 인터페이스(Protocol, API 계약)로 연결 | — |

---

### 핵심 기여 3가지

#### ① LLM이 숫자를 지어내지 못하는 구조 설계

- **문제**: LLM은 재무 수치를 그럴듯하게 만들어 낼 수 있고, 틀린 숫자는 금융 서비스의 신뢰를 무너뜨립니다.
- **해결**
  - 모든 수치는 서버가 `Decimal`로 계산하고, LLM에는 원본이 아니라 **사실 ID와 완성된 문장**만 전달했습니다.
  - LLM은 작가가 아니라 **선택자**입니다. 질문과 관련된 사실을 골라 서버 문장을 그대로 배치합니다.
  - 응답은 JSON 스키마, 사실 ID, 문장 일치, 질문 범위를 서버가 다시 검증하고, 실패하면 **규칙 기반 응답으로 대체**합니다. (결과 모드: `llm` / `fallback` / `unavailable`)
  - LLM 호출은 호출당 20초·요청 전체 45초 제한, SDK 자동 재시도 비활성화, 오류 3종(시간 초과·공급자 실패·잘못된 출력) 분류로 직접 통제했습니다.
- **결과**
  - 모의 LLM이 근거 없는 외부 원인을 덧붙이면 거부하고 검증된 대체 해석으로 응답하는 시험을 통과했습니다.
  - 실제 LLM을 켠 평가에서 응답이 인용한 **근거 ID 12,003회를 SQLite 원본 행과 대조해 불일치 0건**을 확인했습니다.
- **배운 점**: 프롬프트로 "지어내지 마"라고 지시하는 것보다, 구조적으로 지어낼 수 없게 만들고 서버가 검증하는 편이 훨씬 확실합니다.

#### ② 틀린 숫자와 "아는 척"을 막는 계산·검색 설계

- **문제**: 결측을 0으로 처리하거나, 기간이 맞지 않는 값을 비교하거나, 평균이 극단값에 왜곡되면 그럴듯하지만 틀린 결과가 나옵니다.
- **해결**
  - 계산이 불가능하면 값은 `None`, 사유는 **상태 코드 7종**(우선순위 규칙)으로 남기고, 근거 ID는 보존했습니다. 기수가 연속이 아니거나 분모가 0 이하이면 계산하지 않습니다.
  - 추세는 **참/거짓/판정 불가** 세 값으로 구분하고, 검색에서는 "조건 불충족"과 "데이터 부족으로 판단 불가"를 따로 집계(`excluded_missing`)합니다.
  - 기업 비교는 통화·재무제표 구분·사업연도가 다르면 거부하고, 비율 차이는 `%p`로 표시합니다.
  - 올해·작년·특정 결산연도 질문을 사업보고서 기수에 매핑하고, 자료가 없으면 최신 결산으로 안내하도록 보완했습니다.
- **결과**
  - 같은 검색 결과에서 영업이익률 **평균 -249.91%, 중앙값 2.78%**로 극단값이 평균을 크게 왜곡하는 것을 확인하고, 중앙값 집계를 추가했습니다.
  - 실제 SQLite(기본 검색 2,578개 등)에서 지표 6종의 평균·중앙값·유효 표본 수를 원값으로 다시 계산해 응답과 일치함을 확인했습니다.
- **배운 점**: 금융 데이터에서는 "계산을 못 하는 경우"를 정확히 표현하는 일이 계산식만큼 중요합니다.

#### ③ 상태 코드로는 안 잡히는 오류를 찾는 평가 체계

- **문제**: Agent 응답의 상태가 `OK`여도 틀린 기업이 선택되거나 검색 조건이 조용히 무시될 수 있습니다.
- **해결**
  - 질문 세트에 **기대 기업 코드와 조건**을 붙이고, 실제 SQLite에서 같은 조건의 직접 조회와 **건수·순서까지 대조**했습니다.
  - 개발에 쓴 질문의 점수는 과대평가되기 쉬워서, **개발에 쓰지 않은 질문 100건을 분리**해 별도로 측정했습니다.
  - 실제 LLM을 켠 상태의 평가를 따로 만들고, 응답 모델과 계획 경로(규칙/LLM)를 기록했습니다.
- **결과**
  - 질문 500건 기준 의도와 조건 충족 **245건 → 488건**, 조건을 무시하고도 정상 응답한 건 **54건 → 0건**, 분리한 최종 100건에서 **90건 충족**.
  - 평가 중 약칭 "현대차"가 다른 기업(현대차증권)으로 해석되는 오류를 찾았고, 수정 후 같은 세트로 다시 확인했습니다.
  - 잘못된 LLM 계획을 주입하는 시험에서 서버가 **기존 검색 조건 누락을 막지 못하는 문제**(기대 167건, 실제 486건)를 재현해 담당자에게 전달하고, 미해결 항목으로 기록했습니다.
- **배운 점**: 점수보다 중요한 건 "어떤 질문이 어떤 이유로 실패하는지"를 같은 기준으로 반복해서 볼 수 있는 평가 세트입니다.

---

### 검증 요약

| 검증 | 결과 | 기록 |
|---|---|---|
| 백엔드 테스트 (팀 전체) | 501개 통과 | `backend/tests` |
| 질문 500건 수정 전후 | 조건 충족 245 → 488 | [보고서](https://github.com/KING-LEORIC/finscope-agent/blob/dev/reports/C/testing/agent-example-questions-500-retest.md) |
| 분리한 최종 100건 | 90건 충족 | [보고서](https://github.com/KING-LEORIC/finscope-agent/blob/dev/reports/C/testing/agent-quality-holdout-100.md) |
| 실제 LLM 활성화 평가 (한·영 426문항) | 413건 충족, 근거 ID 12,003회 원본 대조 불일치 0건 | [보고서](https://github.com/KING-LEORIC/finscope-agent/blob/dev/reports/C/testing/agent-english-rerun-results.md) |
| 후속 질문 인수 시험 (T12) | 시나리오 6개·질문 10개 통과 | [보고서](https://github.com/KING-LEORIC/finscope-agent/blob/dev/reports/C/testing/v8.1-t12-sqlite.md) |

> 위 결과는 지정된 질문 집합에 대한 시험 기록이며, 일반적인 AI 정확도를 의미하지 않습니다. 500건 중 일부는 템플릿으로 만든 질문이고 개발에 사용했기 때문에, **분리한 100건이 더 정직한 수치**입니다.

### 기술 스택

| 구분 | 기술 |
|---|---|
| Language | Python |
| Backend | FastAPI, Pydantic, pandas, SQLite |
| AI | OpenAI API(구조화 출력, 스키마 검증), 규칙 기반 fallback |
| Test | pytest, 실데이터·실제 LLM 평가 스크립트 |
| 협업 | Git, GitHub, API 계약(JSON Schema) 기반 병렬 개발 |

### 더 보기

- 팀 저장소: [finscope-agent](https://github.com/KING-LEORIC/finscope-agent)
- 내 커밋: `https://github.com/KING-LEORIC/finscope-agent/commits/dev?author=jinko0404`
- C 담당 시험 결과: [reports/C/TEST_RESULTS.md](https://github.com/KING-LEORIC/finscope-agent/blob/dev/reports/C/TEST_RESULTS.md)

---

## PDF Report Agent

### 프로젝트 한눈에 보기

**기업 실적 PDF를 검색·비교하고 답변의 출처를 원문에서 확인하는 RAG 에이전트**

| 항목 | 내용 |
|---|---|
| 기간 / 팀 | 2026.12 · 개인 프로젝트 |
| 내 역할 | 기획, PDF 처리, 데이터 모델링, 백엔드·화면 개발, 인수 테스트 |
| 데이터 | CJ그룹 공개 분기 경영실적 PDF |
| 기술 | Python, FastAPI, PostgreSQL, pgvector, LangChain, GPT Luna, 바닐라 JavaScript, pytest |

### 시연 화면

![분기 영업이익 비교와 보고서 13쪽 원문 근거 조회 화면](https://raw.githubusercontent.com/jinko0404/pdf-report-agent/main/docs/images/demo-compare-source.png)

### 핵심 구현

- **보고서 등록부터 원문 확인까지** — PDF의 본문과 표를 페이지별로 추출하고, 검토·확정된 버전을 색인했습니다. 키워드와 벡터 검색 순위를 RRF로 결합해 답변에 근거가 된 보고서 쪽을 연결했습니다.
- **비교 기준을 명시하는 재무 계산** — GPT Luna가 질문을 해석하면 서버가 PostgreSQL에서 실적 기간과 집계 기준이 맞는 셀을 고르고 Python `Decimal`로 계산합니다. 같은 2024년 4분기 연결 영업이익도 당시 발표값 **6,301억 원**과 후속 보고서의 비교값 **6,270억 원**을 각각 출처와 함께 표시합니다.
- **추출 실패를 재시험으로 검증** — CJ ENM의 영업이익이 본문에는 있었지만 표 셀로 추출되지 않아 계산이 보류된 사례를 재현했습니다. 계열사 표를 복구한 뒤 **−304억 원 → 353억 원, +657억 원·흑자 전환**을 원문 근거와 함께 확인했습니다.

### 검증과 지원 범위

인수 테스트 v1.1의 고정 시나리오에서 그룹별 첫 결과 **11/21**에서 최종 **21/21**을 확인했습니다. 자연어 비교와 공식 인수 테스트는 첫 실패와 수정 후 재시험을 함께 기록했습니다. 새 클론에서도 PDF 등록·확정부터 질의·원문 조회까지 검증했고, GPT Luna 키와 임베딩 캐시 없이 키워드 검색이 동작하는 것을 별도로 확인했습니다.

CJ의 텍스트 기반 실적 보고서를 중심으로 검증했습니다. 초기 양식 일부에는 표 비교 제약이 있으며, 스캔 PDF의 OCR과 처음 보는 질문에 대한 일반화 평가는 후속 범위입니다.

### 더 보기

- [프로젝트 저장소 및 실행 방법](https://github.com/jinko0404/pdf-report-agent)
- [인수 테스트 결과와 롤백 기록](https://github.com/jinko0404/pdf-report-agent/blob/main/report/mvp-acceptance-results.md#실데이터-경계-테스트-첫-실행)
