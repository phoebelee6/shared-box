---
title: "분산 트레이싱과 평가 파이프라인 (OpenInference, Arize Phoenix, RAGAS)"
created: 2026-12-01
tags:
  - AgenticRAG
  - MultiStoreRAG
  - Observability
  - ArizePhoenix
  - OpenInference
  - RAGAS
  - Evaluation
  - DeepResearch
summary: "비선형 Multi-Store Agentic RAG의 장애 원인을 라우팅·스토어 검색·리랭킹·생성 단계별로 분리 진단하기 위한 OpenInference + Arize Phoenix 분산 트레이싱과 RAGAS 자동 평가 파이프라인"
---

# 분산 트레이싱과 평가 파이프라인 (OpenInference, Arize Phoenix, RAGAS)

상위 총론: [[00-overview]] | 이전 문서: [[04-context-conflict-reranking-contextual]]

단일 선형 RAG(`Query → Retrieve → Generate`)는 질문 1개당 검색 1회만 로그로 남기면 디버깅이 끝납니다. 하지만 **Multi-Store Agentic RAG**에서는 에이전트가 질문을 3개로 쪼개고, 4개 스토어에 비동기 Fan-out을 던지고, 리랭킹 후 Evidence Gap을 발견해 쿼리를 재작성하고 다시 검색합니다. 최종 답변 점수만 봐서는 **도대체 어느 구간이 망가졌는지 전혀 알 수 없는 블랙박스**가 됩니다.

---

## 1. Multi-Store Observability & Eval 기술 스택

프로덕션 표준은 **표준 텔레메트리(OpenInference) + 분산 트레이싱 시각화(Arize Phoenix) + 다차원 LLM-as-a-Judge 평가(RAGAS)**의 3단 결합입니다.

```mermaid
flowchart TD
    subgraph App["Multi-Store Agentic RAG App (LangGraph + LlamaIndex)"]
        Agent["Agent / Router Span"]
        R1["RETRIEVER Span: Docs (Qdrant)"]
        R2["RETRIEVER Span: DB Schema (pgvector)"]
        R3["RETRIEVER Span: Code AST"]
        RR["RERANKER Span: Cross-Encoder"]
        LLM["LLM Span: Synthesizer"]
        Agent --> R1 & R2 & R3
        R1 & R2 & R3 --> RR --> LLM
    end

    App -->|"OpenTelemetry + OpenInference\n(OTLP gRPC/HTTP)"| Phoenix["Arize Phoenix Server\n(Distributed Trace Tree & Root-Cause Slicing)"]
    Phoenix -->|"Export Trace Dataset\n(user_input, tool_calls, contexts, response)"| RAGAS["RAGAS Evaluation Engine\n(Tool Call Accuracy, Context Recall,\nFaithfulness, Answer Relevance)"]
    RAGAS -->|"Score Regression Check"| CI["CI/CD Eval Gate & A/B Experiment Dashboard"]
```

* **OpenInference (OpenTelemetry 확장 표준)**: LangGraph, LlamaIndex, OpenAI, Qdrant, Cohere 등 이기종 프레임워크를 관통해 `AGENT`, `TOOL`, `RETRIEVER`, `RERANKER`, `LLM`, `EMBEDDING` 스팬 종류(`openinference.span.kind`)를 단일 스키마로 통일합니다.
* **Arize Phoenix**: OpenInference 트레이스를 수집해 멀티 리트리버의 병렬 Fan-out 타임라인(Waterfall), 스토어별 지연시간 병목, 토큰 비용, 각 리트리버에 전달된 실제 서브 쿼리와 반환 청크를 트리 형태로 시각화합니다.
* **RAGAS**: 트레이스에서 추출한 데이터셋을 기반으로 **검색 품질(Context Precision/Recall), 생성 충실도(Faithfulness), 에이전트 라우팅 정확도(Tool Call Accuracy, Agent Goal Accuracy)**를 정량 채점합니다.

---

## 2. Multi-Store 장애 원인 분해 (Root-Cause Slicing)

Arize Phoenix의 분산 트레이스와 RAGAS 메트릭을 교차 분석하면, 답변 실패를 **4가지 독립 장애 유형**으로 정확히 절개(Slicing)할 수 있습니다.

| 장애 유형 | Phoenix 트레이스 진단 포인트 | RAGAS 핵심 지표 신호 | 개선 액션 |
| :--- | :--- | :--- | :--- |
| **1. Routing Failure**<br>*(라우터 오분류)* | `AGENT`/`TOOL` 스팬에서 필요한 스토어(예: `db_schema`)가 아예 호출되지 않거나 엉뚱한 스토어 호출 | `Tool Call Accuracy` 급락 | Tool Description에 Negative Boundary 보강, 라우터 Few-shot 추가 |
| **2. Store Retrieval Failure**<br>*(특정 스토어 검색 누락)* | `openinference.span.kind = RETRIEVER` 스팬의 반환 문서 목록에 정답 청크 부재 | `Context Recall` 하락 (특정 스토어 슬라이스) | 해당 스토어 청킹/Contextual Preamble 개선, Hybrid BM25 가중치 튜닝 |
| **3. Reranker / Fusion Drop**<br>*(병합·리랭킹 탈락)* | 개별 `RETRIEVER` 스팬에는 정답이 있었으나 `RERANKER` 출력 Top-K에서 탈락 | `Context Precision` 하락 | RRF 스토어 가중치($w_s$) 조정, 리랭커 모델 교체 또는 Top-K 상향 |
| **4. Generation Hallucination**<br>*(생성 환각·충돌 오판)* | `RERANKER` 출력에 정확한 근거가 있었으나 `LLM` 스팬 출력이 이를 왜곡·무시 | `Faithfulness` 하락 (`Context Recall`은 높음) | Source Authority 계층 프롬프트 강화, Synthesizer 모델 업그레이드 |

---

## 3. 실전 구현 블루프린트: Phoenix 계측 + RAGAS 평가 연동

### Step 1: OpenInference + Arize Phoenix 자동 계측
LangGraph / LlamaIndex 앱 시작 지점에 단 몇 줄의 OTEL 등록만으로 모든 스토어 호출과 리랭킹이 계층적 트레이스로 캡처됩니다.

```python
from phoenix.otel import register
from opentelemetry import trace

# 1. Phoenix OTLP Collector 등록 (LangChain/LangGraph, LlamaIndex, OpenAI 자동 계측)
tracer_provider = register(
    project_name="multistore-rag-prod",
    endpoint="http://localhost:6006/v1/traces",
    auto_instrument=True,
)
tracer = trace.get_tracer(__name__)

# 2. 커스텀 스토어/리랭커 구간에 OpenInference 표준 속성(Attribute) 부착 예시
def retrieve_from_store(store_name: str, query: str, tenant_id: str):
    with tracer.start_as_current_span(
        f"retriever.{store_name}",
        attributes={
            "openinference.span.kind": "RETRIEVER",
            "input.value": query,
            "metadata.store_name": store_name,
            "metadata.tenant_id": tenant_id,
        },
    ) as span:
        docs = RETRIEVER_REGISTRY[store_name].retrieve(query, tenant_id=tenant_id)
        for i, doc in enumerate(docs):
            span.set_attribute(f"retrieval.documents.{i}.document.id", doc.id)
            span.set_attribute(f"retrieval.documents.{i}.document.score", doc.score)
            span.set_attribute(f"retrieval.documents.{i}.document.content", doc.text[:500])
        return docs
```

### Step 2: Phoenix 트레이스 기반 RAGAS 멀티 리트리버 배치 평가
수집된 트레이스(또는 골든 벤치마크 셋)를 RAGAS에 투입해 **에이전트 라우팅 정확도와 스토어 검색·생성 품질을 한 번에 평가**합니다.

```python
from datasets import Dataset
from ragas import evaluate
from ragas.metrics import (
    Faithfulness,
    ResponseRelevancy,
    LLMContextPrecisionWithReference,
    LLMContextRecall,
    ToolCallAccuracy,
    AgentGoalAccuracyWithReference,
)

# Phoenix에서 Export한 멀티스토어 실행 트레이스 데이터
eval_samples = [
    {
        "user_input": "Stripe 결제 재시도 횟수와 이를 저장하는 DB 테이블을 알려줘.",
        "response": "StripeRetryPolicy 코드상 최대 3회 재시도하며, prod_billing.payment_retries 테이블에 기록됩니다.",
        "retrieved_contexts": [
            "[code_ast] class StripeRetryPolicy: MAX_RETRIES = 3 ...",
            "[db_schema] CREATE TABLE payment_retries (retry_id UUID, order_id UUID, attempt_cnt INT ...)",
        ],
        "reference": "최대 3회 재시도하며 payment_retries 테이블에 기록된다.",
        # 멀티 리트리버 라우팅 평가를 위한 툴 호출 궤적
        "reference_tool_calls": [
            {"name": "search_code_ast", "args": {"query": "StripeRetryPolicy"}},
            {"name": "search_db_schema", "args": {"query": "payment_retries"}},
        ],
    }
]

dataset = Dataset.from_list(eval_samples)

results = evaluate(
    dataset=dataset,
    metrics=[
        ToolCallAccuracy(),                  # 올바른 스토어 조합을 선택했는가?
        LLMContextRecall(),                  # N개 스토어에서 필요한 근거를 빠짐없이 가져왔는가?
        LLMContextPrecisionWithReference(),  # 불필요한 노이즈 청크 없이 상위에 배치했는가?
        Faithfulness(),                      # 수집된 컨텍스트에 충실하게 답변했는가?
        ResponseRelevancy(),                 # 사용자 질문 의도에 부합하는가?
        AgentGoalAccuracyWithReference(),    # 최종 에이전트 목표를 달성했는가?
    ],
)
print(results.to_pandas())
```

---

## 4. 폐쇄 루프 최적화(Closed-Loop Optimization) 및 CI/CD 운영 전략

프로덕션 Multi-Store RAG 팀이 품질 저하(Regression) 없이 시스템을 진화시키는 실무 사이클입니다.

1. **골든 멀티스토어 평가셋 구축 (최소 100~200문항)**
   * 단일 스토어 질의(40%), 2~3개 스토어 복합 Fan-out 질의(40%), 상충 사실 포함 질의(10%), Skip-Retrieval/권한 거부 질의(10%) 비율로 구성합니다.
2. **PR 단위 CI/CD Eval Gate**
   * Tool Description, 청킹 크기, Reranker 모델, Semantic Cache 임계값 변경 PR마다 RAGAS 평가를 자동 실행해 **`Tool Call Accuracy ≥ 0.92`, `Faithfulness ≥ 0.90`, `p95 Latency ≤ 1.8s`** 기준 미달 시 머지를 차단합니다.
3. **프로덕션 실패 트레이스 → 회귀 테스트셋 자동 승격**
   * Arize Phoenix에서 사용자 부정 피드백(Thumbs-down)이나 High-Latency(>3s)가 찍힌 트레이스를 주간 단위로 리뷰해 골든 평가셋에 추가함으로써, 한 번 발생한 라우팅·충돌 버그가 재발하지 않도록 폐쇄 루프를 완성합니다.

---

## 5. 핵심 출처 및 레퍼런스

* Arize Phoenix Documentation — *Tracing LangGraph & LlamaIndex with OpenInference*: https://docs.arize.com/phoenix
* OpenInference Semantic Conventions (GitHub): https://github.com/Arize-ai/openinference
* RAGAS Documentation — *Agentic & Tool Call Evaluation Metrics*: https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/agents/

---

> [!tip] 시리즈 처음으로 돌아가기
> 전체 아키텍처 지도와 영미권 사례 요약은 **[[00-overview]]**에서 다시 확인할 수 있습니다.
