---
title: "Business Glossary + Semantic Layer + RAG 스태킹 아키텍처"
created: 2026-12-01
tags:
  - AgenticRAG
  - SemanticLayer
  - BusinessGlossary
  - MCP
  - TextToSQL
  - Architecture
summary: "비정형 텍스트 검색(RAG)과 정형 지표 계산(Semantic Layer), 사내 용어 정의(Business Glossary)를 상호 보완적 계층으로 스태킹하고 MCP로 오케스트레이션하는 프로덕션 아키텍처 패턴 분석"
---

# Business Glossary + Semantic Layer + RAG 스태킹 아키텍처

상위 목차: [[00-overview]] · 관련 노트: [[02-apache-ossie-open-semantic-interchange]], [[03-atlan-context-engineering]], [[agentic-rag-vector-db-granularity]]

---

## 1. 왜 RAG 단독으로도, Semantic Layer 단독으로도 부족한가?

엔터프라이즈 현업의 질문은 정형 데이터(숫자)와 비정형 데이터(규정·맥락)가 한 문장에 뒤섞여 들어옵니다.

> *"지난 분기 북미 엔터프라이즈 세그먼트의 순매출 유지율(NRR)이 떨어진 상위 3개 고객사를 뽑고, 해당 고객사들의 MSA 계약서에서 조기 해지 위약금 예외 조항이 있는지 확인해줘."*

이 단일 질문에는 세 가지 서로 다른 지식 계층이 동시에 필요합니다.

1. **용어 정의(Glossary):** `'엔터프라이즈 세그먼트'`의 기준(예: 연 계약액 $100K 이상)과 `'NRR'`의 공식 정의, `'MSA'` 약어 해석.
2. **정형 지표 계산(Semantic Layer):** DB 테이블을 조인해 지난 분기 북미 엔터프라이즈 고객별 NRR을 오차 없이 계산하고 하위 3개 고객사 ID를 추출.
3. **비정형 문서 검색(RAG):** 추출된 3개 고객사의 PDF/계약서 저장소에서 조기 해지 및 위약금 예외 조항 스니펫을 검색해 해석.

**RAG 단독**으로 이 문제를 풀면 수치 집계와 테이블 조인이 불가능하고, **Semantic Layer 단독**으로 풀면 계약서·정책서·회의록 같은 비정형 "다크 데이터(Dark Data)"를 읽을 수 없습니다. 따라서 2025~2026년 영미권 프로덕션 팀들(`colrows.com`, `getgalaxy.io`, `dbt Labs`, `Snowflake` 등)은 이를 **3계층 스태킹(Stacking) 아키텍처**로 표준화했습니다.

---

## 2. 3계층 스태킹 구조 (Lexicon → Answering → Retrieval)

```mermaid
flowchart LR
    subgraph Tier0["Tier 0: Business Glossary (The Lexicon)"]
        G1["표준 용어 & 동의어\n(NRR, ARR, Active User)"]
        G2["인증 상태 & 오너십\n(Certified / Deprecated)"]
        G3["데이터 자산 매핑\n(Term ↔ Metric / Table / Doc)"]
    end

    subgraph Tier1["Tier 1: Semantic Layer (Answering / Compilation Tier)"]
        S1["지표·차원·조인 정의\n(Ossie / dbt MetricFlow / Cube)"]
        S2["결정론적 SQL 컴파일러\n(No Raw-Schema Guesswork)"]
        S3["행/열 수준 접근 제어\n(RBAC / RLS)"]
    end

    subgraph Tier2["Tier 2: Unstructured RAG (Retrieval Tier)"]
        R1["3계층 문서 인덱스\n(Catalog / Section / Chunk)"]
        R2["Hybrid Search + Rerank\n(Vector + BM25 + Cross-Encoder)"]
        R3["메타데이터 사전 필터\n(customer_id, effective_date)"]
    end

    Orchestrator["AI Agent Orchestrator\n(Query Decomposition & MCP Tool Routing)"]

    Orchestrator -->|"1. 의도·용어 해석"| Tier0
    Tier0 -->|"정규화된 지표명/엔티티 ID"| Orchestrator
    Orchestrator -->|"2A. 정형 수치 질의"| Tier1
    Orchestrator -->|"2B. 비정형 정책/계약 검색"| Tier2
    Tier1 -->|"고객 ID 목록 + 확정 지표"| Orchestrator
    Tier2 -->|"근거 텍스트 스니펫"| Orchestrator
```

### 계층별 책임 경계 (Separation of Concerns)

| 계층 | 실행 패러다임 | 입력 → 출력 | 실패 시 리스크 |
| :--- | :--- | :--- | :--- |
| **Tier 0: Business Glossary** | **Lookup / Resolution** | 모호한 자연어 용어 → 공식 Canonical Term, 동의어, 연결된 Metric/Asset URI | 용어 오해로 인한 전체 파이프라인 오작동 |
| **Tier 1: Semantic Layer** | **Compilation-First (결정론적)** | 정규화된 지표·차원·필터 요청 → 검증된 SQL 실행 → 감사 가능한 정확한 수치 | 커버되지 않은 ad-hoc 질의 시 거절(Refusal) 발생 (단, Silent Hallucination은 차단) |
| **Tier 2: Unstructured RAG** | **Retrieval-First (확률적)** | 정규화된 검색 쿼리 + 엔티티 메타데이터 필터 → Top-K 근거 청크/섹션 | Retrieval 누락으로 인한 Extrinsic Hallucination |

> [!tip] Cross-Tier Chaining (계층 간 체이닝) 패턴
> 위 예시처럼 **Tier 1(Semantic Layer)의 출력이 Tier 2(RAG)의 메타데이터 필터 입력으로 들어가는 체이닝**이 프로덕션에서 가장 강력합니다.
> 1. Semantic Layer에서 `NRR < 90%`인 고객 ID `["CUST-104", "CUST-219", "CUST-882"]`를 정확히 산출.
> 2. 이 ID 배열을 RAG 검색 툴의 `filter: { customer_id: { $in: [...] }, doc_type: "MSA" }`로 넘겨 벡터 검색 공간을 수만 건에서 3건의 계약서로 좁힘으로써 검색 정밀도를 극대화합니다.

---

## 3. MCP(Model Context Protocol) 기반 에이전트 오케스트레이션

2025년 이전에는 에이전트가 시맨틱 레이어, 용어집, 벡터 DB를 연결하기 위해 각각 커스텀 REST 래퍼와 인증 로직을 작성해야 했습니다. 2026년 현재는 **Anthropic의 MCP(Model Context Protocol)**가 각 계층을 표준 Tool 인터페이스로 노출하는 접착제(Glue Layer) 역할을 합니다.

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Agent as AI Agent (LangGraph / Claude)
    participant GlossaryMCP as Glossary MCP (Atlan)
    participant SemanticMCP as Semantic Layer MCP (dbt / Cube / Snowflake)
    participant RagMCP as Document RAG MCP (Qdrant)

    User->>Agent: "Q3 엔터프라이즈 NRR 하위 3개사 및 위약금 조항 조회"
    Agent->>GlossaryMCP: lookup_term("엔터프라이즈"), lookup_term("NRR")
    GlossaryMCP-->>Agent: segment='ENT' (ARR>=$100k), metric='net_revenue_retention_v3' (Certified)
    Agent->>SemanticMCP: query_metric(metric="net_revenue_retention_v3", dims=["customer_id"], filters={quarter:"2026-Q3", segment:"ENT"}, order="ASC", limit=3)
    SemanticMCP-->>Agent: [{id:"CUST-104", nrr:0.78}, {id:"CUST-219", nrr:0.81}, {id:"CUST-882", nrr:0.84}]
    Agent->>RagMCP: search_chunks(query="조기 해지 위약금 면제 예외 조항", filter={customer_id:["CUST-104","CUST-219","CUST-882"], doc_type:"MSA"})
    RagMCP-->>Agent: Top-K 스니펫 + section_id (Progressive Disclosure)
    Agent->>User: 확정 지표 표 + 계약서 조항 인용 + 출처 링크 반환
```

### 에이전트 툴 라우팅 설계 원칙
* **Raw SQL 툴 격리:** 에이전트에게 `execute_raw_sql()`을 기본 툴로 열어두면 시맨틱 레이어를 우회해 테이블을 임의로 조인하려는 경향이 강합니다. **1차 기본 툴은 반드시 `query_semantic_metric()`**으로 두고, 시맨틱 모델에 정의되지 않은 탐색적 분석일 때만 명시적 승인/경고 플래그와 함께 Read-only SQL 툴로 폴백합니다.
* **인증·권한(RBAC) 전파:** MCP 호출 시 서비스 계정(God-mode token)이 아니라 **호출 사용자의 OAuth 토큰을 전파(Pass-through)**해, 시맨틱 레이어의 Row-Level Security(RLS)와 RAG 인덱스의 문서 ACL이 동일하게 강제되도록 설계합니다.

---

## 4. Semantic Layer 구현체 지형도 (2026): Warehouse-Native vs Headless

시맨틱 레이어를 RAG 스택에 얹을 때 팀이 가장 먼저 마주하는 아키텍처 선택은 **Warehouse-Native**냐 **Headless(독립형)**냐입니다.

| 구분 | 대표 구현체 | 장점 | 한계 / 트레이드오프 |
| :--- | :--- | :--- | :--- |
| **Warehouse-Native Semantic Layer** | **Snowflake Semantic Views** (+ Cortex Analyst)<br>**Databricks Metric Views** (+ Genie) | • 데이터 웨어하우스 내부에 네이티브 통합되어 지연시간·권한 관리가 단순함<br>• 추가 인프라 운영 부담 없음 | • 멀티 클라우드/멀티 웨어하우스 환경에서 벤더 종속(Lock-in) 발생<br>• 타 BI/에이전트 플랫폼으로 모델 이식 어려움 |
| **Headless / Independent Semantic Layer** | **dbt Semantic Layer (MetricFlow)**<br>**Cube (`cube.dev`)** | • Git 기반 코드형 시맨틱 모델(Metrics-as-Code)<br>• SQL/GraphQL/REST/MCP 등 다중 소비 채널 지원<br>• 벤치마크상 98~100% 수준의 높은 지표 정확도 | • 별도 서빙 레이어 운영 및 캐싱 튜닝 필요<br>• BI 도구별 자체 모델과 이중 관리 위험 |
| **Open Interchange Standard** | **Apache Ossie (Incubating)** (구 Snowflake OSI) | • 특정 엔진에 종속되지 않는 중립 YAML/JSON 교환 포맷<br>• dbt, Snowflake, Power BI, Databricks 간 모델 변환 | • 실행 엔진이 아닌 **빌드타임/교환 포맷**이므로 실제 쿼리 실행은 하위 엔진이 담당 |

> [!NOTE] 2026년의 수렴 방향
> Warehouse-Native와 Headless 진영의 대립은 **Apache Ossie** 같은 개방형 교환 표준을 중심으로 수렴하고 있습니다. Git에서 Ossie 표준(또는 dbt/Cube)으로 단일 소스(SSOT)를 관리하고, 배포 파이프라인에서 Snowflake Semantic Views, Databricks Metric Views, MCP 서버로 컴파일해 내보내는 **Define Once, Compile Everywhere** 패턴이 대세가 되고 있습니다. 상세 구조는 [[02-apache-ossie-open-semantic-interchange]]에서 다룹니다.

---

## 5. 스태킹 아키텍처 운영 시 핵심 함정과 대응

1. **지표-문서 버전 불일치 (Temporal Drift):**
   * 예: 2026년 1월부터 NRR 계산식이 바뀌었는데, RAG 벡터 DB에는 2024년 구버전 매출 인식 정책 PDF가 여전히 상위에 노출됨.
   * **대응:** Business Glossary의 `effective_date` / `status: deprecated` 메타데이터를 Semantic Layer 버전과 RAG 문서 메타데이터 양쪽에 동기화하고, 검색 시 최신 유효 버전(`status == active`)을 기본 필터로 강제합니다.
2. **Fan-out 지연시간(Latency) 증가:**
   * Glossary 조회 → Semantic Layer 컴파일 → RAG 검색이 직렬로 실행되면 응답 시간이 8~15초까지 늘어남.
   * **대응:** Glossary 핵심 용어 사전(상위 200~500개 빈출 지표·약어)은 인메모리/Redis에 캐싱하거나 경량 Trie/BM25로 10ms 이내에 선매칭하고, 독립적인 하위 질의(정형 + 비정형)는 에이전트가 병렬(Parallel Tool Calling)로 실행합니다.
3. **시맨틱 커버리지 갭(Coverage Gap):**
   * 현업의 모든 질문이 사전에 모델링된 Metric으로 커버되지는 않음.
   * **대응:** 시맨틱 레이어가 처리하지 못해 거절(Refusal)한 질의 로그를 수집해 주기적으로 데이터 팀에 리포팅하는 **Context Feedback Loop**를 구축합니다.

---

## 참고 출처

* Colrows — *RAG vs Semantic Layer for Enterprise AI* (`colrows.com`)
* Galaxy — *Semantic Layer vs Knowledge Graph vs RAG* (`getgalaxy.io`)
* dbt Labs — *Semantic Layer AI Agent Benchmark Update (April 2026)* (`getdbt.com`)
* Snowflake — *Snowflake Semantic Views & Cortex Analyst Documentation* (`snowflake.com`)
* Databricks — *Unity Catalog Metric Views & Genie* (`databricks.com`)
