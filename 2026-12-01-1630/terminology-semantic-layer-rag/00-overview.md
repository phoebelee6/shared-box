---
title: "도메인 용어집·시맨틱 레이어·온톨로지 기반 RAG 아키텍처 총론 (MOC)"
created: 2026-12-01
tags:
  - AgenticRAG
  - SemanticLayer
  - BusinessGlossary
  - Ontology
  - ContextEngineering
  - ApacheOssie
  - Atlan
  - TrustGraph
  - MOC
summary: "2025-2026 영미권 엔터프라이즈 AI 아키텍처 트렌드를 바탕으로 Business Glossary, Semantic Layer, Ontology Runtime, RAG를 결합해 사내 도메인 용어 모호성과 환각을 해소하는 심층 리서치 인덱스 및 총론"
---

# 도메인 용어집·시맨틱 레이어·온톨로지 기반 RAG 아키텍처 총론

2025~2026년 엔터프라이즈 AI 에이전트 프로덕션 환경에서 가장 명확하게 드러난 사실은 **"LLM은 지능이 부족해서 실패하는 것이 아니라, 조직의 맥락(Context)과 공식 용어 정의가 없어서 실패한다"**는 점입니다.

단순 벡터 검색(Naive RAG)이나 Raw 스키마 기반 Text-to-SQL은 사내에서 *"Revenue(매출)"*가 GAAP 기준인지 ARR인지, *"Active Customer"*가 최근 30일 로그인 기준인지 유료 결제 유지 기준인지 구분하지 못해 **문법적으로는 완벽하지만 비즈니스 로직이 틀린 조용한 환각(Silent Hallucination)**을 일으킵니다.

이 리서치 시리즈는 영미권 최신(2025~2026) 엔지니어링 블로그, 공식 스펙, 오픈소스 프로젝트를 기반으로 **Terminology / Business Glossary / Semantic Layer / Ontology Runtime**을 RAG 및 AI 에이전트 파이프라인에 결합하는 아키텍처와 실전 패턴을 5개의 세부 문서로 해부합니다.

---

## 리서치 시리즈 목차 (Map of Content)

| 문서 | 핵심 주제 | 다루는 기술 / 패턴 |
| :--- | :--- | :--- |
| **[[01-semantic-layer-rag-stacking]]** | **Business Glossary + Semantic Layer + RAG 스태킹** | 3계층 역할 분리(Lexicon / Answering / Retrieval), MCP 기반 하이브리드 라우팅, Warehouse-Native vs Headless Semantic Layer |
| **[[02-apache-ossie-open-semantic-interchange]]** | **Apache Ossie (구 Snowflake OSI)** | ASF Incubating 표준화 타임라인, YAML 스펙 구조(`datasets`, `fields`, `metrics`, `ai_context`), Iceberg+Polaris+Ossie 오픈 스택, 컨버터 생태계 |
| **[[03-atlan-context-engineering]]** | **Atlan Context Engineering 파이프라인** | Passive Catalog → Active Metadata 전환, Context Engineering Studio & Context Lakehouse, 컬럼 리니지 기반 용어 전파, Hosted Atlan MCP Server |
| **[[04-trustgraph-ontology-runtime]]** | **TrustGraph (`trustgraph-ai/trustgraph`)** | W3C 표준(RDF-star, OWL, SPARQL, SHACL-AF, PROV-O), OntoRAG, Context Cores, Pulsar+Qdrant+Cassandra 런타임, Hot-path 정책 필터링 |
| **[[05-enterprise-terminology-disambiguation-patterns]]** | **사내 용어 모호성 해소 & 환각 방지 실전 패턴** | 동의어·다의어·약어 충돌 유형, Query Rewriting, Entity Linking, Clarification Loop, SHACL 검증, 단계별 도입 로드맵 |

관련 상위/연관 노트:
* [[rag-graphdb-agent-architecture-landscape]] — RAG + GraphDB 기반 AI Agent 아키텍처 전체 지형도
* [[agentic-rag-vector-db-granularity]] — AI Agent 환경에서의 3계층 문서 분할 및 에이전트 장기 기억 단위

---

## 1. 패러다임 전환: "Fix the Model"에서 "Fix the Context"로

2025년 하반기부터 영미권 엔터프라이즈 데이터 팀들은 도메인 사실과 사내 용어를 모델 가중치에 넣기 위한 파인튜닝(Fine-tuning) 시도를 사실상 중단하고, **Context Engineering(컨텍스트 엔지니어링)**과 **시맨틱 인프라(Semantic Infrastructure)** 구축으로 투자를 집중하고 있습니다.

### 정량적 근거: 2025~2026 주요 벤치마크

| 벤치마크 / 발표 | 실험 조건 | Raw Text-to-SQL 정확도 | Semantic Layer / Context Grounding 정확도 | 핵심 시사점 |
| :--- | :--- | :--- | :--- | :--- |
| **dbt Labs Benchmark (2026.04)** | ACME Insurance 데이터셋, 11개 비즈니스 질의 × 20회 반복 | Claude Sonnet 4.6: **90.0%**<br>GPT-5.3-Codex: **84.1%** | Claude Sonnet 4.6: **98.2%**<br>GPT-5.3-Codex: **100.0%** | 시맨틱 레이어(MetricFlow) 경유 시 문법은 맞지만 로직이 틀린 **Silent Hallucination 원천 차단** |
| **Spider 2.0 / 2.0-Snow (2024~2026)** | 실제 엔터프라이즈 Snowflake/BigQuery 멀티테이블 스키마 | 초기 o1-preview 에이전트: **21.3%** | 메타데이터·시맨틱 컨텍스트 결합 에이전트: **최대 ~96.7%** | 프론티어 모델의 실패 원인은 SQL 문법이 아니라 **테이블·컬럼·지표의 사내 맥락 부재(Context Gap)** |

> [!IMPORTANT] Silent Hallucination (조용한 환각)의 위험성
> Raw Text-to-SQL 에이전트는 존재하지 않는 컬럼을 참조할 때보다, **실제 존재하는 컬럼을 조합해 그럴듯한 SQL을 실행하지만 사내 공식 지표 정의(예: 환불 제외 여부, 내부 테스트 계정 필터링)를 누락할 때** 훨씬 치명적입니다. 에러 없이 숫자가 출력되기 때문에 의사결정자가 오류를 인지하지 못합니다.

---

## 2. 4대 지식 계층 비교: Glossary vs Semantic Layer vs Ontology vs RAG

프로덕션 에이전트 아키텍처에서 이 4가지 계층은 대체 관계가 아니라 **서로 다른 데이터 형태와 추론 책임을 분담하는 상호 보완적 스택**입니다.

| 계층 | 비유적 역할 | 다루는 대상 | 핵심 질문 유형 | 대표 도구 / 표준 |
| :--- | :--- | :--- | :--- | :--- |
| **Business Glossary** | **사전 (The Lexicon)** | 사내 표준 용어 정의, 약어, 동의어, 오너십, 인증(Certified) 상태 | *"우리 회사에서 '활성 고객'과 '순매출'의 공식 정의가 무엇인가?"* | Atlan, Collibra, Alation, Dawiso |
| **Semantic Layer** | **계산기 (The Calculator)** | 정형 지표(Metrics), 차원(Dimensions), 조인 경로, 결정론적 SQL 컴파일 | *"지난 분기 리전별 순매출과 전년 대비 성장률은 얼마인가?"* | Apache Ossie, dbt Semantic Layer, Cube, Snowflake Semantic Views, Databricks Metric Views |
| **Ontology / Knowledge Graph** | **세계 모델 (The World Model)** | 엔티티 간 타입화된 관계(OWL), 구조·정책 제약조건(SHACL), 출처(PROV-O) | *"A 고객사와 모회사를 공유하면서 계약 위반 리스크가 있는 계열사는?"* | TrustGraph (`trustgraph-ai/trustgraph`), RDF/SPARQL, Neo4j |
| **RAG (Vector / Hybrid)** | **리서처 (The Researcher)** | 비정형 텍스트(정책서, 계약서, 위키, 티켓, PDF) 의미 검색 | *"엔터프라이즈 고객 계약서상 SLA 미달 시 위약금 면제 조항은?"* | Qdrant, Pinecone, pgvector, Weaviate |

---

## 3. 통합 엔터프라이즈 컨텍스트 아키텍처 조감도

```mermaid
flowchart TD
    User["사용자 / 비즈니스 질의\n(예: 'Q3 엔터프라이즈 ARR 하락 원인과 관련 계약 위약금 조항 알려줘')"]
    Agent["AI Agent Orchestrator\n(LangGraph / Claude / Custom Agent)"]

    subgraph ContextControl["1. Context & Disambiguation Control Plane"]
        Glossary["Business Glossary & Active Metadata\n(Atlan Context Engineering / MCP)"]
        Disambig["용어 정규화 & 모호성 해소\n(Query Rewrite / Entity Linking / Clarification)"]
    end

    subgraph ExecutionTiers["2. Multi-Tier Execution Plane"]
        SemLayer["Semantic Layer (Answering Tier)\nApache Ossie / dbt / Snowflake Semantic Views\n→ 결정론적 SQL 컴파일 & 정형 지표 조회"]
        OntoRuntime["Ontology Runtime (Reasoning & Policy Tier)\nTrustGraph (RDF-star / OWL / SPARQL / SHACL-AF)\n→ 관계 추론, 제약조건 검증, 출처(PROV-O) 추적"]
        RAGTier["Unstructured RAG (Retrieval Tier)\nHybrid Vector + BM25 + Reranker\n→ 계약서·정책서·위키 원문 스니펫 검색"]
    end

    Guard["3. Verification & Provenance\n(SHACL 정책 필터링 + Lineage/Citation 부착)"]
    Answer["근거 기반 최종 응답\n(정확한 수치 + 정책 인용 + 출처 링크)"]

    User --> Agent
    Agent <-->|"MCP (OAuth RBAC)"| Glossary
    Glossary --> Disambig
    Disambig -->|"정형 지표/집계"| SemLayer
    Disambig -->|"엔티티 관계/규칙 검증"| OntoRuntime
    Disambig -->|"비정형 문서 해석"| RAGTier
    SemLayer --> Guard
    OntoRuntime --> Guard
    RAGTier --> Guard
    Guard --> Answer
```

---

## 4. 핵심 참고 출처 (2025~2026)

* **Apache Ossie (구 Snowflake OSI):** [github.com/apache/ossie](https://github.com/apache/ossie) · [core-spec/spec.md](https://github.com/apache/ossie/blob/main/core-spec/spec.md)
* **Atlan Context Engineering & MCP:** [Atlan Context Engineering](https://atlan.com) · Hosted MCP Endpoint (`mcp.atlan.com/mcp`) · [github.com/atlanhq/agent-toolkit](https://github.com/atlanhq/agent-toolkit)
* **TrustGraph Ontology Runtime:** [github.com/trustgraph-ai/trustgraph](https://github.com/trustgraph-ai/trustgraph) · [trustgraph.ai](https://trustgraph.ai)
* **Semantic Layer + RAG Stacking & Benchmarks:** dbt Labs Benchmark Update (April 2026, `getdbt.com`) · `colrows.com` · `getgalaxy.io` · Spider 2.0 (`arxiv.org`)
