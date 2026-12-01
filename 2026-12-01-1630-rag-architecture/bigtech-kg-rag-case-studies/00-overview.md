---
title: "빅테크 실전 KG-RAG 사례 해부 — Uber & LinkedIn 아키텍처 총괄 (Overview)"
created: 2026-12-01
tags:
  - GraphRAG
  - KnowledgeGraph
  - Neo4j
  - AgenticRAG
  - Uber
  - LinkedIn
  - CaseStudy
  - DeepResearch
summary: "Uber(Config KG, AI Context Graph, Legal Redlining Agent)와 LinkedIn(Customer Support KG RAG)의 프로덕션 그래프 스키마, 하이브리드 검색 파이프라인, 정량 성과를 종합 정리한 심층 리서치 인덱스 문서"
---

# 빅테크 실전 KG-RAG 사례 해부 — Uber & LinkedIn 아키텍처 총괄

2024~2026년 영미권 빅테크 엔지니어링 블로그, SIGIR 논문(`arXiv:2404.17723`), Neo4j GraphSummit, InfoQ, VentureBeat 등에서 공개된 **실전 프로덕션 Knowledge Graph + RAG(KG-RAG) 및 하이브리드 에이전트 사례**를 해부한 심층 리서치 시리즈입니다.

단순한 데모 수준의 텍스트 청킹 RAG(Naive RAG)가 프로덕션에서 실패하는 지점—**다중 시스템 의존성 추론, 문서 내/간 구조 보존, 결정론적 정책 강제, 컨텍스트 폭발(Context Bloat)**—을 Uber와 LinkedIn이 각각 어떤 그래프 스키마와 하이브리드 검색 파이프라인으로 돌파했는지 정리합니다.

---

## 1. 문서 목차 및 탐색 지도

* [[01-uber-config-kg-and-context-graph]] — **Uber Config Knowledge Graph & AI Context Graph**: Neo4j 기반 3,000+ 마이크로서비스·15,000+ 도시 설정 검증, MCP 기반 GraphRAG 노출, 2억(200M) 노드/엣지 Context Graph 확장 및 비정형 검색 대비 평가 방법론
* [[02-uber-legal-redlining-agent]] — **Uber Legal Redlining Agent (LRA)**: Microsoft Word Add-in + LangGraph + OpenSearch + Redis 기반 계약 검토 에이전트, 결정론적 정책 가드레일 + Time-Decay 피드백 루프, Legal Ontology/KG 진화 로드맵
* [[03-linkedin-support-kg-rag]] — **LinkedIn Customer Support KG RAG (SIGIR '24)**: Jira 티켓 내부 트리($\mathcal{T}_i$) 및 티켓 간 명시적/암묵적 관계($\mathcal{G}$) 보존 스키마, Vector + Dynamic Cypher 서브그래프 검색 파이프라인, MRR/BLEU/P50·P90 정량 성과 완벽 해부
* [[04-comparative-analysis-and-production-lessons]] — **종합 비교 및 프로덕션 교훈**: 두 기업의 그래프 스키마·하이브리드 검색(Vector+Graph+Rules) 비교, 실전 7대 교훈, 아키텍처 도입 의사결정 매트릭스

관련 상위·기존 노트:
* [[rag-graphdb-agent-architecture-landscape]] — RAG + GraphDB 기반 AI Agent 아키텍처 최신 동향 (넓은 탐색)
* [[agentic-rag-vector-db-granularity]] — AI Agent 환경에서의 3계층 문서 분할 단위 및 장기 기억 설계

---

## 2. 왜 빅테크는 Flat Vector RAG를 넘어 Graph + Hybrid로 이동했는가?

```mermaid
flowchart LR
    P1["문제 1: Configuration Sprawl\n(3,000+ 서비스 / 15,000+ 도시 규칙 사일로)"] --> S1["Uber Config KG & Context Graph\n(Neo4j + MCP + Agentic Traversal)"]
    P2["문제 2: 비협상 법률 규칙 위반\n(일반 RAG의 방어적/임의적 레드라이닝)"] --> S2["Uber Legal Redlining Agent\n(LangGraph + Rules Override + OpenSearch/Redis)"]
    P3["문제 3: Jira 티켓 구조·관계 단절\n(평면 청킹 시 원인-해결책 및 티켓 링크 소실)"] --> S3["LinkedIn Support KG RAG\n(Intra-Tree + Inter-Graph + Cypher/Vector)"]

    S1 --> O1["교차 도메인 설정 충돌 사전 차단\n토큰·지연시간 대폭 절감"]
    S2 --> O2["계약 검토 시간 >20% 단축\nAI 판단 정확도 91%"]
    S3 --> O3["MRR +77.6% / BLEU +0.32\nP50 해결시간 -28.6% / P90 -46%"]
```

---

## 3. 핵심 사례 및 정량 성과 한눈에 보기

| 구분 | Uber Config KG & Context Graph | Uber Legal Redlining Agent (LRA) | LinkedIn Customer Support KG RAG |
| :--- | :--- | :--- | :--- |
| **핵심 문제 영역** | 마이크로서비스·배차·온보딩 설정 충돌 및 코딩 에이전트 컨텍스트 탐색 | 대량 계약서 협상(Redlining) 검토 자동화 및 리스크 통제 | Jira 기반 기술 지원 티켓 QA 및 복잡한 다중 이슈 해결 |
| **핵심 기술 스택** | **Neo4j**, GraphRAG, **MCP**, 내부 에이전트(*Minion*, *Cortana*, Claude Code) | **LangGraph**, **OpenSearch**, **Redis**, Deterministic Rules Engine, MS Word Add-in | **Neo4j**(Cypher), **Qdrant**(Vector), BERT/E5 임베딩, LLM(GPT-4) YAML 파싱·쿼리 생성 |
| **데이터/그래프 규모** | 3,000+ 서비스, 3,500+ 피처 플래그, 15,000+ 도시 / Context Graph **~200M 노드·엣지** (150+ 타입) | 사내 법률 플레이북, 비협상 조항 규칙, 과거 변호사 레드라인 피드백 | 사내 다수 제품군의 대규모 과거 Jira 고객지원 티켓 코퍼스 |
| **핵심 검색/추론 방식** | **Graph-First Agentic Traversal** (MCP/CLI Projection으로 필요한 인접 노드만 점진 탐색) | **Rules-Override + Time-Decay Vector RAG** (향후 Legal Ontology/KG 확장) | **Vector-Seeded Subgraph Retrieval** (엔티티 추출 → Vector 매칭 + Dynamic Cypher) |
| **대표 정량 성과** | • 비정형 탐색 대비 에이전트 트레이스·토큰·지연시간 대폭 축소<br>• 블라인드 Ablation 및 Trajectory 평가로 검증 | • 평균 계약 검토 시간 **20% 이상 단축**<br>• AI 판단 정확도 **91%**<br>• ALM Legalweek 혁신상 수상 | • **MRR**: `0.522 → 0.927` (**+77.6%**)<br>• **BLEU**: `0.057 → 0.377` (**+0.32**)<br>• **P50 해결시간**: `7h → 5h` (**-28.6%**)<br>• **P90 해결시간**: `87h → 47h` (**-46.0%**) |

> [!IMPORTANT] 이 리서치 시리즈의 핵심 결론
> 빅테크의 프로덕션 KG-RAG는 *"문서에서 무작정 트리플을 뽑아 거대한 그래프를 만드는"* 학술적 데모가 아닙니다. **도메인이 이미 갖고 있는 구조적 경계(마이크로서비스 설정, 법률 정책 규칙, Jira 티켓 계층·링크)를 결정론적/반자동 파이프라인으로 보존**하고, 그 위에 **벡터 검색(시맨틱 매칭) + 그래프 탐색(구조적 추론) + 규칙 엔진(안전 가드레일)**을 얹는 **하이브리드 컨텍스트 엔지니어링**이 공통된 성공 공식입니다.

---

## 4. 주요 레퍼런스 총괄

1. **Neo4j Case Study & GraphSummit NYC** — Vignesh Murugesan (Senior Staff Engineer, Uber), *Uber Powers Cross-Domain Config Validation With Neo4j Graph Intelligence* / *Uber's Config Knowledge Graph: GenAI with GraphRAG and MCP* ([neo4j.com](https://neo4j.com/))
2. **VentureBeat / Uber Managed Software Factory** — Uday Kiran Medisetty (Distinguished Engineer, Uber), Uber Internal AI Context Graph (~200M nodes & edges, *Minion*, Claude Code evaluation) ([venturebeat.com](https://venturebeat.com/))
3. **Uber Engineering Blog & InfoQ** — *Scaling AI in Legal: Building Uber's Redlining Agent* ([uber.com/blog](https://www.uber.com/blog/), [infoq.com](https://www.infoq.com/))
4. **SIGIR 2024 / arXiv** — Zhentao Xu et al. (LinkedIn Corporation), *Retrieval-Augmented Generation with Knowledge Graphs for Customer Service Question Answering* ([arXiv:2404.17723](https://arxiv.org/abs/2404.17723))
