---
title: "Uber Config Knowledge Graph & AI Context Graph 심층 해부"
created: 2026-12-01
tags:
  - GraphRAG
  - KnowledgeGraph
  - Neo4j
  - MCP
  - Uber
  - ContextGraph
  - Microservices
  - AgentEvaluation
summary: "Uber의 Neo4j 기반 Config Knowledge Graph(3,000+ 마이크로서비스, 15,000+ 도시 설정 검증), MCP+GraphRAG 노출 구조, 그리고 2억 노드 규모 AI Context Graph와 비정형 검색 대비 평가 방법론을 심층 분석"
---

# Uber Config Knowledge Graph & AI Context Graph 심층 해부

상위 인덱스: [[00-overview]] | 다음 사례: [[02-uber-legal-redlining-agent]] | 비교 분석: [[04-comparative-analysis-and-production-lessons]]

Uber는 초고속 성장 과정에서 발생한 **설정 확산(Configuration Sprawl)**과 **대규모 모노레포/사내 시스템 파편화**라는 두 가지 구조적 난제를 해결하기 위해 **Neo4j 기반 Config Knowledge Graph**와 전사 엔지니어링용 **AI Context Graph**를 프로덕션에 구축했습니다.

---

## 1. 문제 배경: Configuration Sprawl과 평면 RAG의 실패

Uber의 Senior Staff Engineer **Vignesh Murugesan**이 Neo4j 사례 및 GraphSummit NYC에서 밝힌 프로덕션 규모와 병목은 다음과 같습니다.

* **운영 규모:** **3,000개 이상의 마이크로서비스**, **3,500개 이상의 피처 플래그(Feature-Flag) 네임스페이스**, **15,000개 이상의 도시(City)**별 고유 규제 및 비즈니스 로직이 공존합니다.
* **도메인 사일로(Silo):** 드라이버 온보딩(Onboarding), 서류 검증(Documents), 신원 조회(Screenings/BGC), 배차(Dispatch)가 각기 다른 팀과 독립된 API 뒤에 분리되어 운영됩니다.
* **치명적 교차 도메인 불일치(Cross-Domain Misalignment) 사례:**
  * 예: 뉴욕(NYC)에서 특정 드라이버가 온보딩 서비스의 신원 조회와 서류 검증을 모두 통과해 "승인된 드라이버" 상태가 되었으나, 지역 배차 마이크로서비스의 상품 자격 규칙(예: *NYC Uber Comfort 차량 연식 제한*)과 미세하게 어긋나 **승인 후에도 단 한 건의 배차 요청도 받지 못하는 장애**가 발생합니다.
  * 이런 불일치는 단일 서비스 단위 테스트나 개별 API 체크로는 탐지되지 않으며, 수백만 달러 규모의 기회 손실로 직결됩니다.
* **왜 기존 Document-based Vector RAG가 실패했는가?**
  * 설정 문서나 코드 청크를 벡터 DB에 넣고 시맨틱 검색을 수행하면 관련 텍스트 조각은 찾을 수 있지만, **"온보딩 규칙 A → 필요 서류 B → 신원조회 트리거 C → 뉴욕시 Uber Comfort 배차 조건 D"**로 이어지는 **다중 홉(Multi-hop) 교차 시스템 의존성**을 추적할 수 없습니다.

---

## 2. Uber Config Knowledge Graph 스키마 설계 (Neo4j)

Uber는 분산된 비즈니스 로직과 마이크로서비스 설정을 **Neo4j** 위의 통합 지식 계층으로 모델링했습니다. 각 팀의 API 뒤에 숨어 있던 암묵적 의존성을 **명시적 노드(Node)와 엣지(Edge)**로 끌어올린 것이 핵심입니다.

### 2.1 핵심 노드(Node) 및 엣지(Edge) 타입

| 구분 | 엔티티 / 관계명 | 역할 및 설명 |
| :--- | :--- | :--- |
| **Node** | `:OnboardingGraph` | 드라이버/어너(Earner) 온보딩 요구사항 세트 및 워크플로우 정의 |
| **Node** | `:DocumentType` | 필수 제출 서류 및 검증 항목 (예: 차량 등록증, 보험 증권, 면허증) |
| **Node** | `:BGCTrigger` | 신원 조회(Background Check) 발동 조건 및 평가 로직 |
| **Node** | `:City` / Market | 고유한 지역 규제 및 컴플라이언스 규칙을 보유한 15,000+ 도시 엔티티 |
| **Node** | `:Product` | Uber 서비스 티어 (예: UberX, Uber Comfort, Uber Black) |
| **Node** | `:Service` / `:FeatureFlag` | 실제 비즈니스 로직을 실행하는 3,000+ 마이크로서비스 및 3,500+ 피처 플래그 네임스페이스 |
| **Edge** | `[:REQUIRES]` | 온보딩 워크플로우가 요구하는 필수 서류/검증 연결 (`OnboardingGraph → DocumentType`) |
| **Edge** | `[:EVALUATES]` | 트리거가 평가하는 신원 조회 기준 연결 (`BGCTrigger → Rule/Check`) |
| **Edge** | `[:CAN_LAUNCH_IN]` | 특정 상품 티어나 규칙이 적용되는 도시/관할권 매핑 (`Product → City`) |
| **Edge** | Cross-Domain Dependency | 온보딩–서류–배차 서비스 간 설정 의존성 및 자격 조건 교차 연결 |

### 2.2 그래프 토폴로지 다이어그램

```mermaid
flowchart LR
    City["City\n(e.g., NYC / 15,000+ Cities)"]
    Product["Product\n(e.g., Uber Comfort)"]
    OG["OnboardingGraph\n(Driver Requirement Flow)"]
    Doc["DocumentType\n(Vehicle Reg / Insurance)"]
    BGC["BGCTrigger\n(Background Check Logic)"]
    SvcOnb["Service\n(Onboarding / Docs API)"]
    SvcDisp["Service\n(Dispatch Eligibility API)"]
    FF["FeatureFlag\n(3,500+ Namespaces)"]

    Product -->|"CAN_LAUNCH_IN"| City
    OG -->|"REQUIRES"| Doc
    OG -->|"TRIGGERS"| BGC
    BGC -->|"EVALUATES"| Doc
    OG -->|"GOVERNED_BY"| SvcOnb
    Product -->|"ELIGIBILITY_CHECKED_BY"| SvcDisp
    SvcDisp -->|"CONTROLLED_BY"| FF
    SvcOnb -.->|"Cross-Domain Validation\n(Conflict Detection)" .-> SvcDisp
```

### 2.3 Validation Agent용 교차 도메인 검증 Cypher 패턴 (개념 모델)

검증 에이전트(Validation Agent)는 배포 전(Pre-production) 단계에서 고립된 API 호출 대신 그래프를 순회하며 누락·충돌 규칙을 탐지합니다.

```cypher
// 특정 도시(NYC)의 상품(Uber Comfort) 배차 자격 요건과 온보딩 요구 서류 간 불일치 탐지 패턴
MATCH (p:Product {name: 'Uber Comfort'})-[:CAN_LAUNCH_IN]->(c:City {code: 'NYC'})
MATCH (p)-[:ELIGIBILITY_CHECKED_BY]->(disp:Service)-[:REQUIRES_RULE]->(rule)
OPTIONAL MATCH (og:OnboardingGraph {city: c.code})-[:REQUIRES]->(doc:DocumentType)
WHERE doc.satisfies_rule = rule.id
WITH p, c, rule, doc
WHERE doc IS NULL
RETURN p.name AS product, c.code AS city, rule.id AS unmet_dispatch_rule
```

---

## 3. MCP + Agentic GraphRAG 노출 아키텍처

Uber의 설계에서 주목할 점은 **Neo4j 그래프를 LLM에게 직접 덤프하거나 거대한 단일 Cypher를 한 번에 생성하게 하지 않았다**는 것입니다.

```mermaid
flowchart TD
    Dev["Developer CLI / Coding Agent\n(Minion / Claude Code)"]
    ValAgent["Config Validation Agent\n(Pre-deployment Guardrail)"]
    MCP["MCP Server Layer\n(Scoped Graph Tools & Projections)"]
    KG["Neo4j Config Knowledge Graph\n(Unified Rules & Dependencies)"]
    Unstruct["Unstructured Docs / Code\n(On-demand Leaf Fetch)"]

    Dev -->|"Scoped Tool Calls"| MCP
    ValAgent -->|"Cross-Domain Graph Checks"| MCP
    MCP -->|"Incremental Traversal\n(Explore Adjacencies)"| KG
    KG -.->|"Exact Pointer / Reference"| Unstruct
```

1. **Model Context Protocol (MCP) 표준화:** Neo4j Config Knowledge Graph를 **MCP 서버**로 노출해 사내 CLI, IDE, 검증 에이전트, 코딩 에이전트가 동일한 인터페이스로 그래프 인접 노드(Adjacency)와 파라미터를 탐색할 수 있게 했습니다.
2. **지도처럼 점진 탐색 (Traverse Like a Map):** 에이전트는 처음에 상위 스키마(Map)만 받고, 필요한 노드와 이웃 엣지를 단계적으로 좁혀가며 조회한 뒤 최종적으로 필요한 코드 파일이나 문서 레퍼런스만 가져옵니다. 이는 [[agentic-rag-vector-db-granularity]]에서 다룬 **Progressive Disclosure(점진적 노출)** 패턴의 그래프 버전입니다.

---

## 4. 전사 확장: Uber AI Context Graph (~2억 노드/엣지)

Config Knowledge Graph의 성공은 전사 소프트웨어 엔지니어링 에이전트(**Managed Software Factory**, 내부 어시스턴트 *Cortana*, 백그라운드 코딩 에이전트 *Minion*, *Claude Code* 통합)를 지원하는 **AI Context Graph**로 확장되었습니다.

Distinguished Engineer **Uday Kiran Medisetty**가 공개한 아키텍처 핵심 사양은 다음과 같습니다.

* **통합 대상:** 기존에 개발자와 에이전트가 수동으로 뒤져야 했던 **20~30개의 파편화된 사내 시스템**(Jira, 사내 위키, 디자인 문서, 소스 코드, 데이터 레이크 카탈로그, 장애 인시던트 로그, 서비스 소유권 정보)을 단일 그래프로 연결했습니다.
* **규모의 급팽창:** 초기 약 **1억 400만 개**(2,400만 노드 + 8,000만 엣지)에서 **약 2억(200M) 개 이상의 노드 및 엣지**, **150개 이상의 노드/엣지 타입**으로 빠르게 확장되었습니다.
* **정형 + 비정형 융합 인제션:**
  * 정형 메타데이터(서비스 카탈로그, 소유자, 데이터셋, 과거 쿼리 이력)는 직접 인제션(Direct Ingestion).
  * 비정형 텍스트(마크다운 README, 디자인 스펙, Slack/인시던트 노트)는 청킹 + NER 파이프라인을 거쳐 그래프 엔티티에 연결.
* **토큰 비용 폭주 통제:** 초기 코딩 에이전트 도입 시 원시 문서와 모노레포 탐색으로 AI 예산이 급증했으나, **Context Graph + 모델 게이트웨이 + CLI/MCP Projection + 자동 컴팩션(Compaction)** 조합으로 불필요한 원시 텍스트가 컨텍스트 윈도우에 유입되는 것을 차단했습니다.

---

## 5. AI Context Graph vs 비정형 검색(Unstructured Search) 평가 방법론

Uber는 하루 수만 건의 에이전트 스킬 실행이 발생하는 프로덕션 환경에서, **Context Graph를 연결했을 때 vs 기존 비정형 검색(grep / 원시 문서 RAG / 코드 전체 탐색)을 썼을 때의 차이**를 엄격하게 평가했습니다.

| 평가 차원 | 비정형 검색 기반 에이전트 (Baseline) | AI Context Graph 기반 에이전트 |
| :--- | :--- | :--- |
| **탐색 행태** | 20~30개 시스템과 대형 모노레포를 grep/벡터 검색으로 반복 탐색 (탐색 루프 및 타임아웃 빈발) | 그래프 스키마를 지도처럼 순회해 서비스 위치, 상·하위 의존성, 소유자를 수 초 내 특정 |
| **컨텍스트 효율** | 원시 문서/코드 대량 유입으로 Context Bloat 및 토큰 비용 급증 | MCP/CLI Projection으로 정제된 구조화 컨텍스트만 주입, 추론 턴 수·지연시간·토큰 비용 대폭 감소 |
| **정확도 및 가드레일** | 사일로 간 암묵적 규칙 누락, 환각 위험 높음 | 다중 홉 관계 기반 그라운딩으로 정확도 향상 + Draft PR 단계 Human-in-the-Loop 유지 |

### Uber의 프로덕션 에이전트 평가 3대 기법
1. **Outcome & Trajectory Scoring (결과 + 경로 채점):** 최종 답안(PR 성공 여부)만 보지 않고, 에이전트의 **단계별 추론 궤적(Trajectory)**—올바른 테이블/Context Graph 노드를 조회했는지, 에러 복구 절차를 따랐는지—을 채점합니다.
2. **Ablation Testing (제거 실험):** 특정 컨텍스트 조각, 프롬프트 문구, 스킬을 체계적으로 제거(Ablate)한 뒤, 실제 프로덕션 프롬프트를 격리된 샌드박스 환경에서 리플레이(Replay)하고 자동/블라인드 심판(Blind Judge)으로 품질 저하 여부를 검증해 토큰을 최적화합니다.
3. **Inner-Loop Validation (내부 루프 사전 검증):** 무거운 중앙 CI/빌드 큐에 코드를 올리기 전, 로컬/에이전트 하네스 단계에서 Context Graph와 프리뷰 도구(*Slate* 등)로 시스템 스펙 정합성을 선제 검증해 전체 작업 처리량(Throughput)을 극대화합니다.

> [!tip] 엔지니어링 시사점
> Uber 사례는 **"RAG의 병목은 LLM의 지능이 아니라 Context Bloat와 구조적 탐색 능력의 부재"**임을 보여줍니다. 에이전트에게 거대한 비정형 텍스트 덩어리를 던져주는 대신, **그래프로 탐색 공간(Search Space)을 먼저 좁히고(Map), 필요한 리프(Leaf) 문서만 정밀 인출**하는 것이 대규모 프로덕션에서 비용과 정확도를 동시에 잡는 해법입니다.

---

## 6. 출처 및 레퍼런스

* Neo4j Case Study — *Uber Powers Cross-Domain Config Validation With Neo4j Graph Intelligence* ([neo4j.com](https://neo4j.com/))
* Neo4j GraphSummit NYC (Video/Session) — Vignesh Murugesan, *Uber's Config Knowledge Graph: GenAI with GraphRAG and MCP* ([neo4j.com](https://neo4j.com/))
* VentureBeat — *How Uber scaled its internal AI Context Graph to 200M nodes & edges for coding agents* (Uday Kiran Medisetty) ([venturebeat.com](https://venturebeat.com/))
* Uber Engineering & Industry Talks — *Managed Software Factory, Minion, Cortana, and Agent Evaluation (Trajectory Scoring & Ablation)* ([uber.com/blog](https://www.uber.com/blog/))
