---
title: "대규모 MCP 환경의 툴 인덱싱 & 검색 전략 (Indexing & Retrieval)"
created: 2026-12-01
tags:
  - ToolRAG
  - MCP
  - HybridSearch
  - Reranking
  - Indexing
  - RBAC
  - Reference
summary: "대규모 MCP 서버·API 카탈로그에서 단순 JSON 스키마 임베딩이 실패하는 이유와 Multi-Representation 인덱싱, 합성 쿼리 증강, TDWA(ScaleMCP), Auto-Sync 레지스트리, Hybrid(BM25+Vector)+RRF+Cross-Encoder Reranking, RBAC 게이팅 전략"
---

# 대규모 MCP 환경의 툴 인덱싱 & 검색 전략

상위 목차: [[00-overview]] | 이전 문서: [[02-opensource-implementations]] | 다음 문서: [[04-dynamic-loading-and-code-mode]]

일반 문서 RAG에서 *"검색용 텍스트(Vector)와 생성용 문맥(Payload)을 분리하라"*([[rag-chunking-strategy-guide]])는 원칙은 Tool RAG에서 훨씬 더 엄격하게 적용됩니다. ACL 2025 **ToolRet** 벤치마크(7.6k 태스크, 43k 툴)는 **표준 IR 임베딩 모델에 원시 툴 정의를 그대로 넣으면 검색 성능이 급락한다**는 사실을 실증했습니다.

---

## 1. 왜 원시 JSON 스키마 임베딩은 실패하는가?

1. **어휘 불일치 (Vocabulary Mismatch):**
   * 사용자는 *"내일 오후에 시간 되는지 보고 밥(Bob)한테 문자 보내줘"*라고 말하지만, 실제 툴 이름은 `calendar_v2_beta_check_availability`와 `twilio_send_sms_v1`입니다. 개발자용 API 명세 문체와 자연어 의도 사이의 임베딩 거리가 매우 멉니다.
2. **스키마 노이즈 희석 (Schema Dilution):**
   * JSON Schema의 `type: "object"`, `additionalProperties: false`, 장황한 에러 코드·옵션 필드 설명이 벡터 표현을 지배해 정작 핵심 동작 의도(Action Intent)가 희석됩니다.
3. **도구 명세의 동적 드리프트 (Catalog Drift):**
   * 수십 개의 원격 MCP 서버가 수시로 툴을 추가·수정·폐기하므로, 정적 배치로 수동 인덱싱한 벡터 DB는 빠르게 낡아(Stale) 존재하지 않는 툴을 반환하거나 신규 툴을 누락합니다.

---

## 2. 프로덕션 툴 인덱싱 5대 전략

### ① Multi-Representation 인덱싱 (검색 인덱스 ↔ 실행 스키마 분리)
툴 하나를 단일 텍스트 덩어리로 취급하지 않고 두 계층으로 분리합니다.
* **Search Index (검색 전용 표현):** 툴 이름, 재작성된 자연어 설명, 합성 사용자 쿼리(Synthetic Queries), 도메인/서버 태그, 주요 파라미터 요약만 임베딩·BM25 인덱싱.
* **Execution Metadata Store (실행 전용 페이로드):** LLM에 최종 주입할 정확한 원시 JSON Schema, `input_examples`, 업스트림 MCP 서버 엔드포인트, 권한 스코프(RBAC)를 키-값 스토어에 보관.

### ② Synthetic Query Generation & Description Rewriting (오프라인 증강)
인덱싱 파이프라인에서 보조 LLM을 통해 각 툴 정의를 오프라인으로 보강합니다.
* **Description Rewriting:** 개발자 축약어·전문 용어를 일상 동의어, 트리거 문구, 예외 상황 설명으로 재작성.
* **Synthetic Queries (툴당 5~10개 생성):** *"일정 잡아줘"*, *"캘린더에 회의 추가"*처럼 실제 사용자가 던질 법한 자연어 질문들을 생성해 함께 임베딩합니다. 사용자의 질문 벡터가 **툴 설명이 아니라 합성 질문 벡터와 직접 매칭**되므로 Recall이 크게 상승합니다.

### ③ TDWA (Tool Document Weighted Average) — ScaleMCP (arXiv:2505.06416)
단순 문자열 이어붙이기(Concatenation)나 모든 필드의 균등 평균(Uniform Average)은 장황한 파라미터 설명에 의해 핵심 의도가 묻힙니다.
* **TDWA 방식:** 툴 문서를 구성하는 필드별 임베딩 벡터($v_{\text{name}}, v_{\text{desc}}, v_{\text{synthetic\_q}}, v_{\text{params}}$)를 각각 계산한 뒤, **핵심 필드(툴 이름, 합성 질문)에 더 높은 가중치**를 부여해 가중 평균 벡터를 생성합니다.
  $$v_{\text{tool}} = w_1 v_{\text{name}} + w_2 v_{\text{desc}} + w_3 v_{\text{synthetic\_q}} + w_4 v_{\text{params}}$$

### ④ 계층적 2-Tier 인덱싱 (Server/Namespace → Tool)
[[agentic-rag-vector-db-granularity]]의 3계층 점진적 노출(Progressive Disclosure)을 툴 카탈로그에 적용한 패턴입니다.
* **Tier 1 (Server / Namespace 카탈로그):** 각 MCP 서버나 도메인(예: `billing_mcp`, `github_mcp`, `hr_workday`)의 고수준 요약 인덱스.
* **Tier 2 (개별 Tool 인덱스):** 1단계에서 좁혀진 네임스페이스 내에서 개별 툴을 정밀 검색. 툴이 1,000개를 넘을 때 검색 공간과 오탐(False Positive)을 획기적으로 줄여줍니다.

### ⑤ Auto-Synchronizing Registry (Single Source of Truth)
ScaleMCP 및 엔터프라이즈 MCP Gateway(Kong, agentgateway)가 채택한 방식입니다.
* 업스트림 MCP 서버의 `tools/list` 응답을 **단일 진실 공급원(SSOT)**으로 삼아, 스키마 해시(Hash) 변경을 감지할 때마다 CRUD 동기화(신규 툴 증강·임베딩, 변경 툴 재인덱싱, 삭제 툴 Soft-delete)를 자동 실행하고 네임스페이스 프리픽스(`server_name__tool_name`)로 이름 충돌을 방지합니다.

---

## 3. 프로덕션 툴 검색 파이프라인 (Retrieval Pipeline)

```mermaid
flowchart TD
    Q["사용자 프롬프트 + 최근 대화 맥락"] --> QR["1. Query Rewriting & Intent Decomposition\n(대명사 해소, 다중 행동 의도 분해)"]
    QR --> Gate["2. Pre-Filter: RBAC / ACL & State Gating\n(사용자 권한·테넌트·활성 스코프 필터링)"]
    Gate --> Sparse["3a. Sparse Search (BM25)\n(정확한 API 슬러그·서비스명·고유명사 매칭)"]
    Gate --> Dense["3b. Dense Vector Search\n(합성 쿼리·TDWA 임베딩 의미 매칭)"]
    Sparse --> RRF["4. Reciprocal Rank Fusion (RRF)\n(Top 15~20 후보 툴 통합)"]
    Dense --> RRF
    RRF --> Rerank["5. Cross-Encoder Reranker\n(BGE-reranker / Cohere Rerank로 정밀 재정렬)"]
    Rerank --> Inject["6. Top-K (3~5개) 실행 스키마 로드\n(Metadata Store에서 JSON Schema + input_examples 결합)"]
```

### 단계별 핵심 설계 포인트
1. **Query Rewriting & Multi-Intent Decomposition:**
   * *"지난번 주문 상태 확인하고 지연됐으면 슬랙으로 알려줘"* 같은 복합 질의는 단일 벡터로 임베딩하면 두 의도가 섞여 검색 품질이 떨어집니다.
   * 리라이터가 `[query_1: "check order delivery status", query_2: "send slack notification message"]`로 분해해 병렬 검색합니다.
2. **RBAC / State-Aware Pre-Filtering (검색 전 권한 격리):**
   * 검색 결과 후처리가 아니라 **벡터/BM25 쿼리 단계의 메타데이터 필터(`tenant_id`, `allowed_roles`, `env`)**로 권한 없는 툴(예: 관리자 전용 DB 삭제 툴)이 후보군에 아예 진입하지 못하게 차단합니다.
3. **Hybrid Search (Dense + BM25) + RRF:**
   * Dense 검색은 *"돈 보내기" → `transfer_funds`* 같은 의미 매칭에 강하고, BM25는 *"GitHub PR #42" → `github_get_pull_request`* 같은 정확한 고유명사·식별자 매칭에 강합니다. 두 결과를 **RRF(Reciprocal Rank Fusion)**로 결합해 Recall@20을 극대화합니다.
4. **Cross-Encoder Reranking:**
   * Bi-Encoder는 쿼리와 툴 스키마 간 미세한 교차 어텐션(Cross-attention)이 부족해 유사 툴(`send_user_notification` vs `send_channel_notification`)을 잘 구분하지 못합니다.
   * Top 15~20 후보에 경량 Cross-Encoder(BGE-reranker-v2-m3, Cohere Rerank 등)를 적용해 최종 Top 3~5만 컨텍스트에 올립니다.

---

## 4. 프로덕션 툴 인덱스 레코드 스키마 예시

```json
{
  "tool_uid": "jira_mcp__create_issue",
  "mcp_server": "jira_mcp",
  "namespace": "project_management",
  "schema_hash": "sha256:9f84c2...",
  "search_representation": {
    "rewritten_description": "Create a new bug report, task, or story ticket in Jira under a specified project key and assign priority or assignee.",
    "synthetic_queries": [
      "버그 티켓 하나 만들어줘",
      "Jira에 새 이슈 등록해줘",
      "Open a high priority task for the backend team",
      "Log a defect ticket in project CORE"
    ],
    "keywords": ["jira", "issue", "ticket", "bug", "story", "task", "create"]
  },
  "access_control": {
    "allowed_roles": ["engineer", "pm", "support"],
    "requires_approval": false,
    "risk_level": "write_low"
  },
  "execution_payload": {
    "name": "jira_mcp__create_issue",
    "input_schema": { "...": "Full JSON Schema" },
    "input_examples": [
      { "project_key": "CORE", "issue_type": "Bug", "summary": "Login timeout on Safari" }
    ]
  }
}
```

---

## 5. 출처 (References)

* Lumer et al. (2025) — [ScaleMCP: Dynamic and Auto-Synchronizing Model Context Protocol Tools for LLM Agents (arXiv:2505.06416)](https://arxiv.org/abs/2505.06416)
* ACL 2025 — [ToolRet: Retrieval Models Aren't Tool-Savvy: Benchmarking Tool Retrieval for Large Language Models](https://arxiv.org/abs/2503.01763)
* Red Hat Developer / Engineering Blogs — [ToolRAG: Hybrid Search, Synthetic Queries & Reranking for Agentic Tools](https://developers.redhat.com/)
* Gan & Sun (2025) — [RAG-MCP: Mitigating Prompt Bloat in LLM Tool Selection via RAG (arXiv:2505.03275)](https://arxiv.org/abs/2505.03275)
