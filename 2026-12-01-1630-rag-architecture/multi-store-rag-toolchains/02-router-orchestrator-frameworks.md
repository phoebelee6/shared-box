---
title: "라우터·오케스트레이터 설계 및 LangGraph / LlamaIndex 멀티 리트리버 툴 아키텍처"
created: 2026-12-01
tags:
  - AgenticRAG
  - MultiStoreRAG
  - LangGraph
  - LlamaIndex
  - QueryRouting
  - ToolCalling
  - DeepResearch
summary: "Deterministic·Semantic·LLM·Agentic 4단계 라우터 설계 패턴과 LlamaIndex(RouterQueryEngine/SubQuestionQueryEngine) + LangGraph(StateGraph/Send) 하이브리드 멀티 리트리버 구현 블루프린트"
---

# 라우터·오케스트레이터 설계 및 LangGraph / LlamaIndex 멀티 리트리버 툴 아키텍처

상위 총론: [[00-overview]] | 이전 문서: [[01-store-separation-criteria]]

N개의 특화 스토어를 잘 분리해 두었더라도, 사용자 질의를 **어느 스토어에, 어떤 형태의 서브 쿼리로, 병렬(Fan-out)로 보낼지 순차(Sequential)로 보낼지** 결정하는 **라우터·오케스트레이터(Router & Orchestrator)**가 부실하면 전체 시스템이 오작동합니다.

---

## 1. 라우터 아키텍처 4단계 스펙트럼

프로덕션에서는 단일 라우터만 쓰지 않고, **지연시간 예산(Latency Budget)과 질의 복잡도에 따라 계층화된 라우터(Tiered Router)**를 구성합니다.

| 단계 | 라우터 유형 | 동작 방식 | 지연시간 | 적합한 상황 & 한계 |
| :--- | :--- | :--- | :--- | :--- |
| **Level 1** | **Deterministic / Rule-based** | 정규식, 접두어(`/sql`, `@code`), 메타데이터/세션 상태 기반 분기 | **< 1ms** | 명확한 슬래시 명령어·UI 탭 필터에 최적. 자연어 모호성 처리 불가. |
| **Level 2** | **Semantic / Embedding Router** | 사용자 쿼리 임베딩과 각 스토어 대표 앵커 문장(Utterance) 간 코사인 유사도 매칭 (예: `semantic-router`) | **10 ~ 25ms** | 단일 스토어로 명확히 떨어지는 고빈도 FAQ·도메인 라우팅. 복합 질의 분해 불가. |
| **Level 3** | **Structured LLM Router** | 소형 고속 모델(GPT-4o-mini, Claude Haiku, Llama-3-8B) + Pydantic Structured Output으로 `List[TargetStore]` 선택 | **150 ~ 400ms** | 복수 스토어 동시 선택(Multi-label Routing) 가능. 쿼리 재작성(Rewrite) 동시 수행. |
| **Level 4** | **Agentic Planner & Decomposer** | 복합 질의를 N개의 서브 질문으로 분해(Deconstruction) → 병렬 Fan-out → **Evidence Gap 평가 후 재검색 루프** | **800ms ~ 3s+** | *"Stripe 결제 재시도 로직(Code AST)과 이를 추적하는 테이블(DB Schema), 환불 예외 규정(Docs)을 함께 설명해줘"* 같은 멀티홉 복합 질의. |

> [!tip] 실전 최적화 패턴: Cascading Router
> Level 2(Semantic Router)에서 신뢰도(Confidence)가 `≥ 0.88`이면 즉시 해당 스토어로 직행(<20ms)하고, 애매하거나 복합 의도가 감지된 쿼리(전체 트래픽의 약 25~35%)만 Level 3/4 LLM Planner로 에스컬레이션하면 **전체 p50 지연시간과 라우팅 토큰 비용을 60% 이상 절감**할 수 있습니다.

---

## 2. 프레임워크 역할 분담: LlamaIndex vs LangGraph 하이브리드 스택

최근 영미권 엔지니어링 블로그(`dev.to`, `leanware.co`, `truefoundry.com`, `withremote.ai`)에서 가장 높은 평가를 받는 프로덕션 패턴은 **LlamaIndex와 LangGraph의 명확한 역할 분업**입니다.

```mermaid
flowchart TD
    subgraph LG["LangGraph (Control & Orchestration Layer)"]
        Start((START)) --> Planner["Query Planner & Decomposer\n(StateGraph Node)"]
        Planner -->|"Send() Parallel Fan-out"| ToolNode["ToolNode / Multi-Retriever"]
        ToolNode --> Eval{"Evidence Gap Evaluator\n(Sufficient or Max Iter?)"}
        Eval -->|"Gap Detected\n(Rewrite Query)"| Planner
        Eval -->|"Ready"| Synth["Synthesizer & Citation Node"]
        Synth --> End((END))
    end

    subgraph LI["LlamaIndex (Data & Retrieval Intelligence Layer)"]
        RQE["RouterQueryEngine\n(PydanticSingle/MultiSelector)"]
        SQE["SubQuestionQueryEngine\n(Async Sub-Query Fan-out)"]
        RQE --> T1["QueryEngineTool: Docs (Qdrant)"]
        RQE --> T2["QueryEngineTool: DB Schema (pgvector)"]
        SQE --> T1 & T2 & T3["QueryEngineTool: Code AST"]
    end

    ToolNode <-->|"Wrapped as @tool"| RQE
    ToolNode <-->|"Wrapped as @tool"| SQE
```

### ① LlamaIndex 계층 (Data & Retrieval Primitives)
* **`RouterQueryEngine`**: `PydanticSingleSelector` 또는 `PydanticMultiSelector`를 사용해 `QueryEngineTool` 목록 중 쿼리에 가장 적합한 1개 또는 N개 엔진을 선택합니다.
* **`SubQuestionQueryEngine`**: 복합 질의를 받아 각 데이터 소스(`QueryEngineTool`)에 특화된 하위 질문(`SubQuestion`) 리스트로 자동 분해하고 `use_async=True`로 병렬 실행한 뒤 결과를 취합합니다.
* 강점: 계층적 인덱스(SummaryIndex + VectorStoreIndex), Recursive Retrieval, Node Postprocessor(Reranker) 등 **검색 품질 고도화 프리미티브**가 매우 풍부합니다.

### ② LangGraph 계층 (Stateful Control Loop & Guardrails)
* **`StateGraph` & 체크포인팅**: 대화 이력, 스토어별 검색 결과, 현재 반복 횟수(`iteration_count`), 테넌트 권한 컨텍스트를 명시적 `TypedDict` 상태로 관리합니다.
* **`Send` API를 통한 동적 병렬 Fan-out**: 플래너가 생성한 N개의 `(target_store, sub_query)` 튜플을 컴파일 타임에 고정하지 않고 런타임에 동적으로 병렬 노드에 분배(Map-Reduce 패턴)합니다.
* **가드레일 & 루프 제어**: 에이전트가 잘못된 스토어를 무한 반복 조회하는 것을 막기 위해 `max_iterations` 상한선, Evidence Gap 평가 노드, Human-in-the-loop 승인 인터럽트를 결정론적으로 강제합니다.
* **대규모 툴 확장 (`langgraph-bigtool`)**: 스토어와 외부 MCP 툴이 20개 이상으로 늘어나면 프롬프트에 모든 툴 스키마를 넣지 않고, LangGraph `Store`에서 현재 쿼리에 필요한 리트리버 툴만 동적으로 검색·바인딩합니다.

---

## 3. 실전 코드 블루프린트: LangGraph `Send` Fan-out + LlamaIndex Multi-Retriever

아래 코드는 **LlamaIndex의 특화 리트리버들을 LangGraph `StateGraph`의 동적 병렬 Fan-out(`Send`)으로 오케스트레이션**하는 프로덕션 패턴입니다.

```python
import operator
from typing import Annotated, Literal, TypedDict
from pydantic import BaseModel, Field
from langchain_openai import ChatOpenAI
from langgraph.graph import StateGraph, START, END
from langgraph.types import Send

# --- 1. 상태(State) 및 라우팅 스키마 정의 ---
class SubQueryTask(BaseModel):
    store: Literal["docs", "db_schema", "episodic_memory", "code_ast"] = Field(
        description="조회할 특화 스토어 이름"
    )
    query: str = Field(description="해당 스토어에 최적화된 서브 쿼리")

class RoutingPlan(BaseModel):
    tasks: list[SubQueryTask] = Field(
        description="병렬 실행할 스토어별 서브 쿼리 목록 (최대 4개)"
    )

class AgentState(TypedDict):
    user_query: str
    tenant_id: str
    plan: list[SubQueryTask]
    # 병렬 노드의 반환값을 안전하게 누적(Reduce)하기 위한 operator.add
    retrieved_contexts: Annotated[list[dict], operator.add]
    iteration: int
    final_answer: str

# --- 2. Planner 노드 (소형 고속 모델로 라우팅 & 분해) ---
router_llm = ChatOpenAI(model="gpt-4o-mini", temperature=0).with_structured_output(RoutingPlan)

def plan_and_route(state: AgentState):
    prompt = f"""
    사용자 질의를 분석해 필요한 스토어와 최적화된 서브 쿼리를 생성하세요.
    - docs: 사내 정책, 규정, 가이드, 매뉴얼 (자연어 질의)
    - db_schema: 테이블명, 컬럼, DDL, SQL 조인 경로 (테이블/엔티티 중심)
    - episodic_memory: 과거 세션 결정사항, 사용자 선호도
    - code_ast: 함수, 클래스, 에러 처리 로직, API 구현 (심볼/모듈 중심)
    질의: {state['user_query']}
    """
    plan = router_llm.invoke(prompt)
    return {"plan": plan.tasks, "iteration": state.get("iteration", 0) + 1}

# --- 3. 동적 병렬 Fan-out 엣지 (LangGraph Send API) ---
def fan_out_retrievers(state: AgentState):
    return [
        Send("execute_retriever", {
            "store": task.store,
            "query": task.query,
            "tenant_id": state["tenant_id"]
        })
        for task in state["plan"]
    ]

# --- 4. 스토어별 실행 노드 (내부적으로 LlamaIndex QueryEngine/Retriever 호출) ---
def execute_retriever(payload: dict):
    store = payload["store"]
    query = payload["query"]
    tenant_id = payload["tenant_id"]

    # 각 스토어는 별도 초기화된 LlamaIndex Retriever / QueryEngine에 매핑됨
    # docs_retriever, schema_retriever, memory_retriever, code_retriever
    results = RETRIEVER_REGISTRY[store].retrieve(query, tenant_id=tenant_id)
    return {
        "retrieved_contexts": [
            {"store": store, "query": query, "chunks": results}
        ]
    }

# --- 5. 그래프 조립 (Map-Reduce + Evidence Gap Loop) ---
workflow = StateGraph(AgentState)
workflow.add_node("planner", plan_and_route)
workflow.add_node("execute_retriever", execute_retriever)
workflow.add_node("rerank_and_eval", rerank_and_evaluate_gap)   # 04-context 문서 참조
workflow.add_node("synthesize", synthesize_final_answer)

workflow.add_edge(START, "planner")
workflow.add_conditional_edges("planner", fan_out_retrievers, ["execute_retriever"])
workflow.add_edge("execute_retriever", "rerank_and_eval")
workflow.add_conditional_edges(
    "rerank_and_eval",
    lambda s: "planner" if (s.get("has_gap") and s["iteration"] < 3) else "synthesize",
    {"planner": "planner", "synthesize": "synthesize"},
)
workflow.add_edge("synthesize", END)
app = workflow.compile()
```

---

## 4. 프로덕션 라우터 튜닝 & 보안 핵심 체크리스트

1. **Tool Description 엔지니어링 (Negative Boundary 명시)**
   * 라우팅 오탐의 80%는 모호한 툴 설명에서 발생합니다. 각 툴 docstring에는 *"언제 써야 하는지(When to use)"*뿐만 아니라 ***"언제 쓰지 말아야 하는지(When NOT to use)"***를 반드시 명시합니다.
   * 예: `search_db_schema` → *"테이블 구조·컬럼·조인 경로 확인용. 실제 비즈니스 정책 설명이나 Python 코드 구현 조회에는 사용하지 말 것."*
2. **Tool-Description Poisoning & 권한 스코핑 (`withremote.ai` 보안 패턴)**
   * 외부 MCP 서버나 사용자 입력이 라우터 툴 설명에 주입되지 않도록 툴 레지스트리를 불변(Immutable)으로 관리하고, `tenant_id`·`acl_groups`는 절대 LLM이 생성하는 툴 인자(Tool Argument)로 받지 않고 **LangGraph `State` 또는 `RunnableConfig`를 통해 서버 측에서 강제 주입(Injected State)**해야 합니다.
3. **Skip-Retrieval 경로 허용**
   * 단순 인사말, 앞선 턴에 이미 컨텍스트가 충분한 후속 질문, 일반 상식 질의에는 `tasks: []`를 반환해 불필요한 Fan-out을 건너뛰는 **Skip-Retrieval** 분기를 반드시 포함합니다.

---

> [!tip] 다음 읽을 문서
> 여러 스토어로 병렬 Fan-out을 던질 때 필연적으로 발생하는 **Tail Latency(p95/p99) 급증 문제와 Semantic Caching(RedisVL / GPTCache / LangCache) 완화 전략**은 **[[03-latency-and-semantic-caching]]**에서 다룹니다.
