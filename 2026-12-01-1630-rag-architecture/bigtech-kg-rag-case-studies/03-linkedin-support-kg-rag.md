---
title: "LinkedIn Customer Support Knowledge Graph RAG 심층 해부 (SIGIR 2024)"
created: 2026-12-01
tags:
  - GraphRAG
  - KnowledgeGraph
  - LinkedIn
  - CustomerSupport
  - Jira
  - Neo4j
  - Qdrant
  - SIGIR
  - PaperReview
summary: "LinkedIn의 SIGIR 2024 논문(arXiv:2404.17723)을 바탕으로 Jira 고객지원 티켓의 내부 트리(Intra-Issue) 및 티켓 간 명시/암묵적 관계(Inter-Issue) 스키마, Vector+Cypher 서브그래프 검색 파이프라인, MRR/BLEU/P50·P90 정량 성과를 심층 해부"
---

# LinkedIn Customer Support Knowledge Graph RAG 심층 해부 (SIGIR 2024)

상위 인덱스: [[00-overview]] | 이전 사례: [[02-uber-legal-redlining-agent]] | 비교 분석: [[04-comparative-analysis-and-production-lessons]]

LinkedIn 엔지니어링·리서치 팀(Zhentao Xu, Mark Jerome Cruz, Matthew Guevara, Tie Wang, Manasi Deshpande, Xiaofeng Wang, Zheng Li)이 **SIGIR 2024**에서 발표하고 실제 사내 고객지원 운영에 6개월 이상 배포한 논문 ***Retrieval-Augmented Generation with Knowledge Graphs for Customer Service Question Answering* ([arXiv:2404.17723](https://arxiv.org/abs/2404.17723))**은 **반정형(Semi-structured) 이슈 트래킹 데이터(Jira 티켓)에 KG-RAG를 적용해 프로덕션 KPI까지 입증한 교과서적 사례**입니다.

---

## 1. 문제 배경: Jira 티켓에 평면 텍스트 청킹 RAG를 적용할 때의 2대 손실

기술 지원 조직의 핵심 지식은 Jira와 같은 이슈 트래킹 시스템의 과거 티켓에 축적되어 있습니다. 기존 Embedding-Based Retrieval(EBR) 기반 Naive RAG는 각 티켓을 단순 텍스트로 평탄화(Flatten)한 뒤 고정 길이 청크로 잘라 벡터 DB에 넣었습니다. 이로 인해 **두 가지 치명적인 정보 손실**이 발생합니다.

1. **티켓 내부 구조 손실 (Loss of Intra-Issue Structure):**
   * 하나의 Jira 티켓 안에는 `Issue Summary`(요약), `Description`(상세 설명), `Steps to Reproduce`(재현 절차), `Code Sections`(코드/로그), `Root Cause`(원인), `Solution`(해결책), `Comments`(논의) 등 명확한 섹션 계층이 존재합니다.
   * 이를 고정 길이 청크로 자르면 **"어떤 재현 절차와 원인이 어떤 해결책으로 이어졌는가"**의 구조적 연결이 끊어지고, 검색 시 질문과 무관한 잡음(로그 일부, 인사말 코멘트)이 함께 반환됩니다.
2. **티켓 간 관계 단절 (Loss of Inter-Issue Relations):**
   * 실무 티켓들은 독립적이지 않고 서로 강하게 얽혀 있습니다(`CLONED_FROM`, `CAUSED_BY`, `DUPLICATES`, `RELATED_TO` 등). 예를 들어 *"A 장애 티켓의 근본 원인과 패치 방법은 연결된 B 티켓의 해결책에 적혀 있는"* 경우가 빈번합니다.
   * 평면 벡터 검색은 각 티켓을 고립된 섬으로 취급하므로, 연결된 티켓에 숨겨진 진짜 해결책을 절대 찾지 못합니다.

---

## 2. 2계층 Knowledge Graph 스키마 및 구축 파이프라인

LinkedIn은 이 문제를 해결하기 위해 **① 티켓 내부 트리($\mathcal{T}_i$) 구축**과 **② 티켓 간 그래프($\mathcal{G}$) 연결**의 2단계 하이브리드 구축 파이프라인을 설계했습니다.

### 2.1 Intra-Ticket Tree ($\mathcal{T}_i$): Rule-based + YAML-guided LLM 파싱
* **정형 필드 (Rule-based Parsing):** Jira API에서 제공하는 메타데이터(`Ticket_ID`, `Product`, `Priority`, `Status`, `Assignee` 등)는 결정론적 규칙으로 즉시 노드/속성화합니다.
* **반정형/비정형 본문 (YAML-guided LLM Parsing):** 자유 텍스트로 작성된 본문(`Description`, `Comments`)은 **사전 정의된 YAML 스키마 가이드**를 LLM에 제공해 `StepsToReproduce`, `ErrorCode`, `CodeSection`, `RootCause`, `Solution` 등 일관된 하위 노드로 파싱해 트리 구조를 복원합니다.

### 2.2 Inter-Ticket Graph ($\mathcal{G}$): Explicit Edge + Implicit Edge
개별 티켓 트리 $\mathcal{T}_i$ 들을 하나의 거대한 전사 고객지원 Knowledge Graph $\mathcal{G}$로 엮을 때 **두 종류의 엣지**를 결합합니다.

* **명시적 엣지 ($E_{\text{exp}}$):** Jira 시스템에 엔지니어가 직접 기록한 링크(`CAUSED_BY`, `CLONED_FROM`, `RELATED_TO`, `BLOCKS` 등).
* **암묵적 엣지 ($E_{\text{imp}}$):** 엔지니어가 수동 링크를 누락한 티켓들을 보완하기 위해, 티켓의 `Summary`/`Title` 텍스트 임베딩 간 코사인 유사도를 계산해 **임계값 $\theta$ 이상인 티켓 쌍을 시맨틱 엣지(`SIMILAR_TO`)로 자동 연결**합니다.

### 2.3 그래프 스키마 다이어그램

```mermaid
flowchart TD
    subgraph T1 ["Intra-Ticket Tree T1 (Ticket: ENT-22970)"]
        J1["Ticket\nENT-22970"]
        S1["Summary\nAPI Timeout on Sync"]
        D1["Description"]
        STR1["StepsToReproduce"]
        CODE1["CodeSection / Log"]
        SOL1["Solution / Workaround"]

        J1 -->|"HAS_SUMMARY"| S1
        J1 -->|"HAS_DESCRIPTION"| D1
        D1 -->|"HAS_STEPS_TO_REPRODUCE"| STR1
        D1 -->|"HAS_CODE"| CODE1
        J1 -->|"HAS_SOLUTION"| SOL1
    end

    subgraph T2 ["Intra-Ticket Tree T2 (Ticket: ENT-23105)"]
        J2["Ticket\nENT-23105"]
        S2["Summary\nRetry Loop Config Fix"]
        SOL2["Solution\nPatch v2.4.1"]

        J2 -->|"HAS_SUMMARY"| S2
        J2 -->|"HAS_SOLUTION"| SOL2
    end

    subgraph T3 ["Intra-Ticket Tree T3 (Ticket: ENT-22811)"]
        J3["Ticket\nENT-22811"]
        S3["Summary\nSync Latency Spike"]
        J3 -->|"HAS_SUMMARY"| S3
    end

    J1 -->|"CAUSED_BY (Explicit Edge E_exp)"| J2
    J1 -.->|"SIMILAR_TO, cos >= theta\n(Implicit Edge E_imp)" .-> J3
```

---

## 3. 하이브리드 서브그래프 검색 및 QA 파이프라인

온라인에서 고객지원 상담원이나 사용자가 질문을 입력하면, LinkedIn 시스템은 **단순 벡터 Top-K 청크가 아니라 질문 의도에 정확히 부합하는 서브그래프(Subgraph)**를 검색합니다.

```mermaid
sequenceDiagram
    participant User as Support Agent / User
    participant Parser as LLM Query Parser (NER & Intent)
    participant VecDB as Vector DB (Qdrant / BERT·E5)
    participant GraphDB as Graph DB (Neo4j / Cypher)
    participant Gen as LLM Answer Generator

    User->>Parser: 자연어 질의 입력 (예: "ENT-22970 재현 절차와 해결책은?")
    Parser->>Parser: 1. 의도(Intent) 및 개체명(Named Entity) 추출
    par Hybrid Candidate & Subgraph Retrieval
        Parser->>VecDB: 2a. 텍스트 리치 노드(Summary/Description) 시맨틱 매칭
        VecDB-->>Parser: 후보 Ticket ID 및 노드 리스트 반환
    and
        Parser->>GraphDB: 2b. LLM이 동적 Cypher 쿼리 생성 및 실행
        GraphDB-->>Parser: 정확히 매칭된 서브그래프(트리 섹션 + 인접 티켓) 반환
    end
    Parser->>Gen: 3. 구조화된 서브그래프 컨텍스트 조립 및 전달
    Gen-->>User: 4. 근거 티켓 및 단계별 해결책 답변 생성
```

### 파이프라인 세부 메커니즘
1. **Query Parsing (의도 및 엔티티 추출):** LLM(GPT-4 등)이 사용자 질의에서 명시적 티켓 번호, 제품명, 에러 증상, 요구하는 섹션 의도(예: *재현 절차를 묻는가, 해결책을 묻는가*)를 추출합니다.
2. **Vector + Graph 하이브리드 매칭:**
   * `Description`, `Summary`, `StepsToReproduce` 등 텍스트가 풍부한 노드 속성은 사전학습 임베딩 모델(**BERT / E5**)로 벡터화해 **Qdrant**에 저장하고 초기 시맨틱 후보를 빠르게 찾습니다.
   * 동시에 LLM 기반 **Cypher Query Formulation** 모듈이 사용자 의도를 Property Graph 쿼리(**Cypher**)로 변환해 **Neo4j**에서 단일 티켓 내부의 특정 섹션 또는 다중 티켓에 걸친 서브그래프를 정밀 추출합니다.
3. **논문에 수록된 실제 Cypher 쿼리 패턴:**
   ```cypher
   MATCH (j:Ticket {ticket_ID: 'ENT-22970'})
   -[:HAS_DESCRIPTION]->(description:Description)
   -[:HAS_STEPS_TO_REPRODUCE]->(steps_to_reproduce:StepsToReproduce)
   RETURN steps_to_reproduce.value
   ```
   * 다중 홉 질의의 경우 `-[:CAUSED_BY|CLONED_FROM|SIMILAR_TO*1..2]->(related:Ticket)-[:HAS_SOLUTION]->(sol)` 형태로 확장해 연결된 티켓의 해결책까지 한 번에 끌어옵니다.
4. **Subgraph Context Assembly & Generation:** 추출된 서브그래프를 계층 구조가 살아 있는 텍스트 포맷으로 직렬화해 LLM에 주입함으로써, 환각을 억제하고 정확한 절차적 답변을 생성합니다.

---

## 4. 정량 성과 완벽 해부 (Offline Benchmark + 6개월 Production 배포)

LinkedIn은 사내 전문가가 검수한 "Golden Test Dataset"을 이용한 **오프라인 검색·생성 평가(Table 1, Table 2)**와, 실제 다수 제품군의 고객지원 팀에 **약 6개월간 실전 배포한 온라인 비즈니스 KPI(Table 3)**를 모두 공개했습니다.

### 4.1 검색 성능 (Table 1 — Retrieval Performance)

기존 평면 텍스트 기반 Embedding-Based Retrieval(EBR) Baseline 대비 압도적인 순위 정확도 향상을 기록했습니다.

| 지표 (Metric) | Baseline (Flat Text EBR) | LinkedIn KG-RAG | 개선 폭 / 의미 |
| :--- | :---: | :---: | :--- |
| **MRR** *(Mean Reciprocal Rank)* | `0.522` | **`0.927`** | **+77.6% 상대 개선** (정답 티켓/서브그래프를 거의 항상 최상단에 노출) |
| **Recall@1** | *(Baseline 대비 대폭 열위)* | **`0.860`** | 1순위 결과만으로 86%의 질의에서 핵심 티켓 적중 |
| **Recall@3** | — | **`1.000`** | 상위 3개 결과 내 관련 과거 이슈 **100% 포착** |
| **NDCG@1** | — | **`0.860`** | 최상위 순위 정밀도 극대화 |
| **NDCG@3** | — | **`0.946`** | 상위 3개 순위 품질(위치 가중 관련성) 매우 우수 |

### 4.2 답변 생성 품질 (Table 2 — Question-Answering Performance)

인간 상담원이 작성한 Golden Resolution 대비 LLM 생성 답변의 정밀도·재현율·의미 일치도를 측정했습니다.

| 지표 (Metric) | Baseline (Flat Text RAG) | LinkedIn KG-RAG | 절대 개선 폭 | 평가 의미 |
| :--- | :---: | :---: | :---: | :--- |
| **BLEU** | `0.057` | **`0.377`** | **+0.320** *(약 6.6배)* | n-gram 정밀도 급상승 (정확한 명령어·절차·해결책 인용) |
| **ROUGE** | `0.183` | **`0.546`** | **+0.363** *(약 3.0배)* | 핵심 해결 단계 누락 방지 (재현율 대폭 향상) |
| **METEOR** | `0.279` | **`0.613`** | **+0.334** *(약 2.2배)* | 동의어·의미적 자연스러움 및 실무 활용성 입증 |

### 4.3 실제 프로덕션 비즈니스 임팩트 (Table 3 — 6개월 실전 운영)

| 비즈니스 KPI | 도입 전 (Before) | 도입 후 (After KG-RAG) | 개선 효과 |
| :--- | :---: | :---: | :--- |
| **이슈 해결 중앙값 시간 (P50)** | `7시간` | **`5시간`** | **28.6% 단축** |
| **롱테일 고난도 이슈 해결 시간 (P90)** | `87시간` | **`47시간`** | **약 46.0% 단축** *(다중 티켓 얽힘 해소에 극적 효과)* |

> [!IMPORTANT] 왜 P50(-28.6%)보다 P90(-46.0%) 개선 폭이 훨씬 큰가?
> 단순 FAQ성 티켓(P50 이하)은 기존 키워드/벡터 검색으로도 어느 정도 처리됩니다. 반면 **P90에 해당하는 고난도 기술 장애는 여러 개의 과거 티켓(`CAUSED_BY`, `CLONED_FROM`, `SIMILAR_TO`)에 원인과 우회책이 흩어져 있는 경우**가 많습니다. LinkedIn KG-RAG의 **서브그래프 탐색**이 바로 이 롱테일 병목을 정면으로 돌파했기 때문에 P90이 87시간에서 47시간으로 거의 절반 가까이 줄어들었습니다.

---

## 5. 출처 및 레퍼런스

* **원문 논문 (SIGIR 2024 / arXiv):** Zhentao Xu, Mark Jerome Cruz, Matthew Guevara, Tie Wang, Manasi Deshpande, Xiaofeng Wang, Zheng Li (LinkedIn Corporation), *Retrieval-Augmented Generation with Knowledge Graphs for Customer Service Question Answering* — [https://arxiv.org/abs/2404.17723](https://arxiv.org/abs/2404.17723)
* **Open Research Knowledge Graph (ORKG) & ZenML LLMOps 요약:** 평가 테이블(Table 1~3) 및 프로덕션 배포 분석 ([zenml.io](https://www.zenml.io/), [arxiv.org](https://arxiv.org/abs/2404.17723))
