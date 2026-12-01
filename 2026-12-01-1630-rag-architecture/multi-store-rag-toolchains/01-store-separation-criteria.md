---
title: "목적별 N개 스토어 분리 기준과 데이터 모델링 (Docs / DB Schema / Episodic Memory / Code AST)"
created: 2026-12-01
tags:
  - AgenticRAG
  - MultiStoreRAG
  - VectorDB
  - Qdrant
  - pgvector
  - Redis
  - CodeAST
  - DeepResearch
summary: "비정형 문서, DB 스키마, 에피소드 메모리, 코드베이스 AST를 5가지 엔지니어링 기준에 따라 N개 독립 스토어로 분리하는 설계 원칙과 프로덕션 스키마 가이드"
---

# 목적별 N개 스토어 분리 기준과 데이터 모델링

상위 총론: [[00-overview]] | 관련 노트: [[agentic-rag-vector-db-granularity]], [[rag-chunking-strategy-guide]]

Multi-Store RAG 아키텍처의 성패는 **"무엇을 별도 스토어로 떼어내고, 무엇을 같은 스토어에 둘 것인가"**를 결정하는 분리 기준(Separation Criteria)에 달려 있습니다. 무분별하게 스토어를 20개로 쪼개면 라우터 정확도가 급락하고 Fan-out 지연시간이 폭증하는 **과분할(Over-fragmentation)** 함정에 빠집니다.

---

## 1. 스토어 분리의 5가지 엔지니어링 의사결정 축

새로운 데이터 소스를 기존 벡터 DB에 합칠지, 독립 스토어로 분리할지 판단할 때 다음 5가지 축 중 **2개 이상이 충돌하면 물리적 또는 논리적 스토어를 분리**합니다.

| 의사결정 축 | 통합 유지 가능 | 독립 스토어 분리 필수 |
| :--- | :--- | :--- |
| **1. 구조 & 청킹 단위** | 유사한 산문형 문서(Wiki, Notion, PDF) | 산문(문단) vs 정형 DDL(테이블/컬럼) vs 코드(AST 함수/클래스) vs 원자적 사실(1문장) |
| **2. 갱신 빈도 & Write 패턴** | 일/주 단위 배치 업서트(Batch Upsert) | 배치 읽기 전용 문서 vs 밀리초 단위 실시간 쓰기·덮어쓰기(에피소드 메모리) |
| **3. 검색/인덱스 특성** | 동일한 Dense 임베딩 모델 + BM25 | 자연어 시맨틱 검색 vs 정확한 식별자·심볼 검색(Code) vs SQL/조인 경로 탐색(Schema) |
| **4. 보안·권한(RBAC) & 수명주기** | 동일한 접근 제어 그룹 및 보존 기간 | 전사 공개 문서 vs 테넌트별 격리 데이터(RLS) vs 세션 TTL 만료 메모리 |
| **5. 지연시간 SLO** | 동일한 p95 응답 목표 (예: 200ms) | 초저지연 인메모리 캐시/메모리(<10ms) vs 고정밀 하이브리드 검색(100~300ms) |

---

## 2. 4대 핵심 스토어 심층 설계

프로덕션 에이전트 시스템에서 가장 보편적으로 정립된 **4-Store 표준 구성**의 아키텍처와 데이터 모델링입니다.

```mermaid
flowchart LR
    subgraph Ingestion["전용 수집·파싱 파이프라인 (Async)"]
        I1["PDF/Wiki/Confluence\n+ Contextual Preamble"] --> S1
        I2["CI/CD SQL Migrations\n+ Business Glossary"] --> S2
        I3["Agent Session Hook\n(Episode Compressor)"] --> S3
        I4["Git Webhook\n+ Tree-sitter cAST"] --> S4
    end

    subgraph Stores["목적별 4대 특화 스토어"]
        S1["Store 1: Unstructured Docs\nQdrant / Pinecone\n(Hybrid Dense + BM25/SPLADE)"]
        S2["Store 2: DB Schema & Meta\nPostgreSQL (pgvector + RLS)\n/ DuckDB"]
        S3["Store 3: Episodic Memory\nRedis (RediSearch + TTL)\n/ LangGraph Store"]
        S4["Store 4: Codebase AST\nQdrant (Code Emb + Sparse)\n+ Postgres/SQLite Call Graph"]
    end

    S1 --> T1["@tool search_docs / read_section"]
    S2 --> T2["@tool search_db_schema / lookup_glossary"]
    S3 --> T3["@tool recall_memory / save_episode"]
    S4 --> T4["@tool search_code_ast / get_callers"]
```

---

### Store 1: 비정형 문서 (Unstructured Docs)
* **대상 데이터**: 사내 위키, 정책 문서, PDF 매뉴얼, 계약서, 고객 지원 가이드
* **권장 엔진**: **Qdrant** (Payload 필터링 + Binary Quantization + Native Sparse/Dense Hybrid) 또는 **Pinecone / Weaviate**
* **인덱싱 & 청킹 전략**:
  * [[agentic-rag-vector-db-granularity]]에서 정리한 **3계층(Tier 1 문서 카탈로그 / Tier 2 정독 섹션 / Tier 3 검색 스니펫)** 구조를 적용합니다.
  * 모든 Tier 3 검색 청크에 **Anthropic Contextual Preamble**을 붙여 Dense Vector와 BM25/SPLADE Sparse Vector를 동시에 인덱싱합니다.
* **권장 Payload 설계**: `doc_id`, `section_id`, `prev/next_section_id`, `effective_date`, `access_groups` (ACL 필터), `doc_version_hash` (시맨틱 캐시 무효화용).

---

### Store 2: DB 스키마 & 메타데이터 (DB Schema / Semantic Layer)
* **대상 데이터**: `CREATE TABLE` DDL, 컬럼 설명, 외래 키(FK) 조인 경로, 사내 비즈니스 지표 정의(예: ARR vs GAAP Revenue), 검증된 Few-shot SQL 예제
* **권장 엔진**: **PostgreSQL + `pgvector` + RLS** (프로덕션 트랜잭션·권한 통합) 또는 **DuckDB** (경량 분석/로컬 카탈로그)
* **왜 비정형 Docs 스토어와 분리하는가?**
  * Text-to-SQL 에이전트가 수백 개 테이블 중 필요한 3~5개 테이블만 정확히 고르는 **Schema Linking** 작업은 일반 문서 검색과 완전히 다릅니다.
  * 컬럼 하나가 빠져도 SQL이 문법 에러를 내므로, **테이블 1개 = 1개 완결된 DDL + 조인 관계 그래프** 단위로 검색되어야 하며, `withremote.ai` 등 프로덕션 사례에서도 강조하듯 **PostgreSQL RLS(Row-Level Security)**로 테넌트/부서별 조회 가능 테이블을 DB 엔진 레벨에서 강제 격리할 수 있습니다.
* **프로덕션 스키마 예시 (PostgreSQL + `pgvector`)**:

```sql
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE db_schema_registry (
    schema_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    db_name TEXT NOT NULL,
    table_name TEXT NOT NULL,
    ddl_statement TEXT NOT NULL,              -- 완전한 CREATE TABLE 문
    business_description TEXT NOT NULL,       -- 도메인 용어·지표 설명 포함
    foreign_keys JSONB DEFAULT '[]'::jsonb,   -- [{"col": "user_id", "ref": "users.id"}]
    sample_queries TEXT[],                    -- 검증된 Few-shot SQL
    embedding vector(1536),                   -- description + table/column 명세 임베딩
    schema_version TEXT NOT NULL,             -- Git commit / Migration ID
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- 테넌트 격리를 위한 Row-Level Security
ALTER TABLE db_schema_registry ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON db_schema_registry
    USING (tenant_id = current_setting('app.current_tenant_id')::uuid);
```

* **Schema Drift 방지**: CI/CD 파이프라인에서 DB 마이그레이션 PR이 `main`에 머지될 때 SQL 파서/Tree-sitter로 변경된 DDL만 자동 추출해 `db_schema_registry`를 업서트합니다.

---

### Store 3: 에피소드 & 대화 메모리 (Episodic / Conversational Memory)
* **대상 데이터**: 과거 세션의 문제 해결 경험(`[상황 → 호출 툴 → 결과]`), 사용자별 장기 선호도(Atomic Facts), 진행 중인 작업 상태
* **권장 엔진**: **Redis Stack (RediSearch + RedisVL)** 또는 **LangGraph Postgres/Redis Store**
* **왜 Docs 스토어와 분리하는가?**
  * **고속 쓰기 & 잦은 무효화(Mutation)**: Docs 스토어는 Read-heavy(99% 읽기)지만, 메모리 스토어는 매 대화 턴마다 Write/Update/Invalidate(`status: superseded`)가 발생합니다.
  * **초저지연 요구**: 매 턴 에이전트 프롬프트 조립 전에 메모리를 회상해야 하므로 인메모리 기반 <10ms 응답이 필수입니다.
  * **시간 감쇠(Recency Decay) & TTL**: 6개월 전 임시 선호도보다 어제의 결정이 더 높은 가중치를 받아야 하며, 세션 단기 기억은 TTL로 자동 만료되어야 합니다.
* **데이터 단위**: CoALA 프레임워크 기준 **Semantic Memory(30~80토큰 원자적 명제)**와 **Episodic Memory(150~300토큰 태스크 요약 블록)**로 분리 저장합니다 (`[[agentic-rag-vector-db-granularity]]` 참조).

---

### Store 4: 코드베이스 AST 인덱스 (Codebase AST Index)
* **대상 데이터**: 소스 코드(Python, TypeScript, Go, Rust 등), 심볼 정의, 함수 호출 관계(Call Graph), 모듈 의존성
* **권장 엔진**: **Tree-sitter(cAST 파서) + Qdrant(코드 특화 Dense + BM25/SPLADE Sparse)** + **PostgreSQL/SQLite 의존성 테이블(또는 경량 GraphDB)**
* **왜 일반 텍스트 청킹이 실패하는가?**
  * 고정 토큰(512토큰) 청킹은 함수 시그니처와 본문, 데코레이터, `import` 컨텍스트를 반으로 잘라내어 LLM이 존재하지 않는 메서드를 환각하게 만듭니다.
  * **Tree-sitter 기반 구조적 청킹(cAST)**은 AST 노드를 순회하며 **함수·메서드·클래스 단위의 문법적으로 완결된 블록**만 추출하고, 상단에 경로 브레드크럼(`repo > path/to/file.py > PaymentService > process_refund`)과 `dependencies`(호출 함수/임포트 목록)를 메타데이터로 부착합니다.
* **프로덕션 검색 패턴 (Hybrid + Dependency Expansion)**:
  1. **1차 검색 (Qdrant Hybrid)**: 코드 임베딩(예: Voyage-code-3, Qodo-Embed)으로 의도를 찾고, **Sparse Vector(BM25/SPLADE)**로 정확한 함수명·에러 코드·변수명을 놓치지 않고 매칭합니다.
  2. **2차 확장 (Postgres/SQLite Graph Lookup)**: 매칭된 AST 노드의 `dependencies` 배열을 따라 호출 대상 함수나 관련 DB 스키마를 1-hop 자동 확장해 컨텍스트 완결성을 확보합니다.
  3. **비동기 증분 인덱싱**: 절대 HTTP 요청 경로에서 Tree-sitter를 돌리지 않고, Git Webhook → Redis Queue(Celery/BullMQ) → 변경된 파일(`git diff`)만 재파싱하는 워커로 운영합니다.

---

## 3. 4대 스토어 통합 비교 매트릭스

| 구분 | **Store 1: Unstructured Docs** | **Store 2: DB Schema** | **Store 3: Episodic Memory** | **Store 4: Codebase AST** |
| :--- | :--- | :--- | :--- | :--- |
| **추천 엔진** | Qdrant / Pinecone | PostgreSQL(`pgvector`+RLS) / DuckDB | Redis(RedisVL) / LangGraph Store | Qdrant + Postgres/SQLite Call Graph |
| **데이터 단위** | 3계층(Catalog / Section / 128~300t Snippet) | 테이블 1개 DDL + FK + 용어 정의 | Atomic Fact(30~80t) / Episode(150~300t) | Tree-sitter AST 함수·클래스 블록 |
| **검색 방식** | Hybrid(Dense + BM25) + Contextual | Dense + Exact Table/Col Filter + SQL | Dense + User/Session Filter + Recency | Hybrid(Code Dense + Exact Sparse) + 1-hop Graph |
| **갱신 트리거** | 배치 / CMS 웹훅 (저빈도) | CI/CD 마이그레이션 머지 (중빈도) | 매 턴/세션 종료 시 실시간 (고빈도) | Git Push 웹훅 증분 파싱 (중~고빈도) |
| **주요 실패 모드** | 청크 문맥 소실, 구버전 정책 잔존 | Schema Drift, 조인 경로 누락 | 노이즈 대화 로그 오염, 사실 충돌 | 함수 절단, 정확한 심볼명 검색 누락 |

---

## 4. 주의해야 할 안티패턴: 과분할(Over-Fragmentation) 방지 기준

> [!warning] 스토어 개수가 늘어나면 라우터 정확도는 지수적으로 하락한다
> 프로덕션 팀들이 흔히 저지르는 실수는 **"팀/폴더마다 별도 Vector DB와 `@tool`을 만드는 것"**입니다 (예: `search_hr_docs`, `search_finance_docs`, `search_it_docs`, `search_legal_docs` 등 15개 툴 난립).
> * **원칙**: 구조·갱신 주기·검색 방식이 **동일한 비정형 문서**라면 하나의 Docs 스토어(Qdrant) 안에 두고 **`domain` / `department` Payload 필터**로 처리해야 합니다.
> * 물리적/툴 레벨 분리는 **데이터 모델이나 검색 메커니즘 자체가 다를 때**(Docs vs DB Schema vs Memory vs Code AST) 또는 **법적·물리적 테넌트 격리가 강제될 때**로 제한하는 것이 황금률입니다.

---

> [!tip] 다음 읽을 문서
> 이렇게 분리된 N개의 스토어를 어떤 라우터 전략으로 호출하고, **LangGraph**와 **LlamaIndex**로 멀티 리트리버 툴체인을 어떻게 구현하는지는 **[[02-router-orchestrator-frameworks]]**에서 다룹니다.
