---
title: "Uber Legal Redlining Agent (LRA) 아키텍처와 Legal Ontology/KG 진화"
created: 2026-12-01
tags:
  - AgenticRAG
  - LangGraph
  - OpenSearch
  - Redis
  - LegalAI
  - KnowledgeGraph
  - Uber
  - Guardrails
summary: "Uber Engineering이 구축한 Microsoft Word 통합 Legal Redlining Agent의 LangGraph+OpenSearch+Redis 아키텍처, 결정론적 정책 규칙 오버라이드, Time-Decay 피드백 학습, 91% 정확도 및 검토 시간 20%+ 단축 성과, 그리고 Legal Ontology/KG 진화 방향을 분석"
---

# Uber Legal Redlining Agent (LRA) 아키텍처와 Legal Ontology/KG 진화

상위 인덱스: [[00-overview]] | 이전 사례: [[01-uber-config-kg-and-context-graph]] | 다음 사례: [[03-linkedin-support-kg-rag]]

Uber Legal과 Uber Engineering이 공동 구축한 **Legal Redlining Agent (LRA)**는 전 세계 파트너·벤더와의 대규모 계약서 협상(Redlining, 수정 이력 검토)을 자동화하기 위해 **Microsoft Word 내부에 직접 통합된 프로덕션 AI 에이전트**입니다.

Uber Config KG가 *순수 그래프 중심(Graph-First)* 아키텍처라면, LRA는 **규칙 엔진(Deterministic Rules) + 벡터 RAG(OpenSearch) + 워크플로우 그래프(LangGraph)**를 결합한 실용적 하이브리드 설계이며, 향후 **Legal Ontology / Knowledge Graph**로 진화하는 과정을 보여주는 대표 사례입니다.

---

## 1. 문제 배경: 왜 일반 LLM과 Naive RAG는 법무 실무에서 실패했는가?

Uber Engineering 블로그(*Scaling AI in Legal: Building Uber's Redlining Agent*)와 InfoQ 분석에 따르면, 초기 프로토타입에서 일반 LLM이나 표준 벡터 RAG만 사용했을 때 다음과 같은 치명적 한계가 드러났습니다.

1. **과도하게 방어적이거나 일관성 없는 판단:** 동일한 계약 조항 수정 요청에 대해 LLM이 때로는 무조건 거절(Overly defensive)하거나, 때로는 회사 정책과 무관한 임의적(Random) 타협안을 제시했습니다.
2. **비협상 조항(Non-negotiable Clauses)의 확률적 위반:** 법무 실무에는 책임 한도(Liability Cap), 데이터 보호, 지식재산권 등 **절대 양보할 수 없는 하드 룰(Hard Guardrails)**이 존재합니다. 확률적 생성 모델에게만 판단을 맡기면 1%의 환각도 중대한 법적 리스크로 이어집니다.
3. **변화하는 협상 관행 반영의 어려움:** 법무 팀의 협상 기준과 변호사들의 선호도는 시장 상황과 규제 변화에 따라 수시로 바뀌는데, 그때마다 LLM을 파인튜닝(Fine-tuning)하는 것은 비용과 리드타임 측면에서 불가능했습니다.
4. **워크플로우 단절:** 별도의 웹 챗봇에 계약서를 복사·붙여넣기하는 방식은 변호사들의 실제 작업 도구(Microsoft Word의 Track Changes)와 단절되어 채택률(Adoption)이 떨어집니다.

---

## 2. LRA 프로덕션 아키텍처 (LangGraph + OpenSearch + Redis)

Uber는 느슨한 자율 에이전트 루프(Autonomous Loop) 대신, **명시적 상태 머신 기반의 구조화된 LangGraph 파이프라인**을 채택했습니다.

```mermaid
flowchart TD
    User["변호사 (Microsoft Word Add-in)\n계약서 Track Changes / Diff 업로드"]
    Diff["Document Diff & Clause Parser\n상대방 수정 조항(Redline) 추출"]
    LG["LangGraph Orchestrator (Python Backend)"]

    subgraph Parallel ["병렬 분석 & 검색 단계"]
        Intent["Intent Detection\n수정 의도 파악"]
        Risk["Risk Assessment\n리스크 등급 산정"]
        OS["OpenSearch (Vector + Memory)\n법률 플레이북 · 정책 · 과거 변호사 피드백\n(Time-Decay 가중치 적용)"]
    end

    Rules["Deterministic Policy Rules Engine\n비협상 조항 Hard Guardrails (Override)"]
    Redis["Redis Session Store\n멀티턴 대화 및 검토 세션 상태 유지"]
    Synth["Recommendation Synthesizer\nAccept / Reject / Modify + 근거 코멘트 생성"]
    HITL["Human-in-the-Loop\n변호사 최종 검토 · 수정 · 승인"]

    User --> Diff --> LG
    LG --> Intent & Risk & OS
    Intent & Risk & OS --> Rules
    LG <--> Redis
    Rules --> Synth --> HITL
    HITL -.->|"승인/수정 피드백 저장\n(No Fine-tuning)" .-> OS
```

### 핵심 기술 스택 및 역할

| 컴포넌트 | 기술 | 프로덕션에서의 역할 |
| :--- | :--- | :--- |
| **사용자 인터페이스** | **Microsoft Word Add-in** | 변호사가 일상적으로 쓰는 Word 환경에서 Track Changes를 직접 읽고, 조항별 추천(Accept/Reject/Modify)과 구조화된 코멘트를 즉시 삽입 |
| **에이전트 오케스트레이션** | **Python + LangGraph** | 의도 탐지(Intent Detection), 리스크 평가(Risk Assessment), 정책 조회(Policy Lookup)를 **병렬(Parallelized)**로 조율하고 결정론적 분기 제어 |
| **지식 & 메모리 스토어** | **OpenSearch** | 벡터화된 사내 법률 규칙, 플레이북(Playbooks), **과거 변호사들의 실제 레드라인 결정 및 피드백**을 저장·검색 |
| **세션 상태 관리** | **Redis** | 계약 검토 세션 중 변호사가 에이전트에게 던지는 후속 질문(Multi-turn Follow-up)과 작업 컨텍스트를 저지연으로 유지 |
| **결정론적 가드레일** | **Deterministic Policy Rules Engine** | 비협상(Non-negotiable) 핵심 조항에 대해 LLM 출력을 **강제 오버라이드(Hard Override)**하여 정책 위반 원천 차단 |

---

## 3. 핵심 설계 패턴 2가지

### ① Deterministic Rules + RAG 하이브리드 (Hard Guardrail Override)
* **패턴:** LLM이 OpenSearch에서 검색된 플레이북과 사례를 바탕으로 1차 판단을 생성하더라도, 최종 출력 직전에 **결정론적 정책 규칙 엔진**이 개입합니다.
* **효과:** "확률적 추론의 유연성(복잡한 문구 의도 파악, 자연스러운 협상 코멘트 작성)"은 LLM이 담당하고, "절대 준수해야 할 컴플라이언스 경계선"은 코드화된 결정론적 규칙이 보장합니다.

### ② Time-Decay 기반 과거 피드백 동적 학습 (Fine-tuning 대체)
* **패턴:** 변호사들이 Word Add-in에서 AI 추천을 수락·수정·거절한 이력(Feedback)을 OpenSearch에 지속적으로 축적합니다. 검색 시 단순 벡터 유사도만 쓰지 않고 **시간 감쇠(Time-Decay) 가중치**를 적용해 **최신 변호사 판단에 더 높은 가중치**를 부여합니다.
* **효과:** 모델 재학습(Fine-tuning) 없이도 최신 법무 방침과 협상 트렌드가 실시간으로 에이전트 행동에 반영됩니다.

---

## 4. 정량 성과 및 비즈니스 임팩트

Uber가 파일럿 및 프로덕션 배포를 통해 공개한 성과는 다음과 같습니다.

| 지표 | 성과 | 비고 |
| :--- | :--- | :--- |
| **평균 계약 검토 시간** | **20% 이상 단축** | 1차 조항별 레드라인 분석 및 코멘트 초안 자동화 |
| **AI 판단 정확도** | **91%** | 일상적·반복적 계약 수정(Routine decisions) 기준 |
| **거버넌스 원칙** | **100% Human-in-the-Loop** | 신규·고위험 조항 및 최종 서명 권한은 변호사가 보유 |
| **대외 수상** | **ALM Legalweek Awards 수상** | *Most Innovative Legal Department of the Year* 핵심 기여 사례 |

---

## 5. 한계와 Legal Ontology / Knowledge Graph(Neo4j)로의 진화 로드맵

현재의 LRA(LangGraph + OpenSearch + Rules Engine)는 **단일 조항(Clause-level) 단위의 정책 대조와 과거 사례 검색**에서는 91%의 높은 정확도를 달성했지만, InfoQ와 Uber의 기술 로드맵에서 지적하는 다음 단계의 난제는 **조항 간 다중 홉 의존성(Multi-hop Clause Dependencies)**입니다.

* **평면 벡터 검색의 잔존 한계:** 계약서에서 *"제5조(데이터 보안 의무) 위반 시 제18조(무제한 배상 예외)가 발동되며, 부속서 B의 정의를 따른다"* 같은 교차 참조(Cross-reference)는 조항 단위 청킹만으로 추적하기 어렵습니다.
* **Legal Ontology & Knowledge Graph 도입 방향:**
  * 계약서(Contract), 조항(Clause), 의무(Obligation), 책임 한도(Liability), 관련 법령(Legislation), 예외 조건(Exception)을 **Neo4j 기반 그래프 엔티티와 관계**로 모델링.
  * **Hybrid Cypher + Vector Retrieval**을 결합해, 상대방이 제5조의 단어를 하나 바꿨을 때 연결된 제18조와 타 계약서(Master Service Agreement vs SOW)에 미치는 **연쇄 영향 범위(Blast Radius)**를 자동 추론하는 구조로 진화하고 있습니다.

> [!NOTE] Uber 두 사례의 연결고리
> [[01-uber-config-kg-and-context-graph|Config Knowledge Graph]]가 마이크로서비스 설정 간의 숨겨진 연쇄 충돌을 Neo4j로 풀었듯이, **Legal Redlining Agent** 역시 단일 조항 규칙 검증에서 출발해 **계약 조항·법령 간 교차 의존성을 추적하는 Legal Knowledge Graph**로 수렴하고 있습니다.

---

## 6. 출처 및 레퍼런스

* Uber Engineering Blog — *Scaling AI in Legal: Building Uber's Redlining Agent* ([uber.com/blog](https://www.uber.com/blog/))
* InfoQ — *Uber Builds Legal Redlining Agent with LangGraph, OpenSearch, and Deterministic Rules* ([infoq.com](https://www.infoq.com/))
* ZenML LLMOps Database — *Uber Legal Redlining Agent Architecture & Production Metrics* ([zenml.io](https://www.zenml.io/))
* Neo4j Developer Blog — *GraphRAG for Legal Contracts & Regulatory Compliance (Hybrid Cypher + Vector)* ([neo4j.com](https://neo4j.com/))
