# LLAMA-INDEX ARCHITECTURE OVERVIEW

## Tổng quan Repository

**LlamaIndex** là một framework toàn diện để xây dựng ứng dụng LLM (Large Language Model), tập trung vào **Retrieval-Augmented Generation (RAG)**. Repository được tổ chức dưới dạng **monorepo** với hơn 558 integration packages.

### Thông tin kỹ thuật
- **Ngôn ngữ**: Python 3.9+
- **Package Manager**: `uv` (modern Python package manager)
- **Build System**: Hatchling
- **Current Version**: 0.14.9

---

## CÁC LAYER CHÍNH CỦA KIẾN TRÚC

Kiến trúc LlamaIndex được tổ chức thành **6 layer chính** theo chức năng:

```
┌─────────────────────────────────────────────────────────────────┐
│                    APPLICATION LAYER                             │
│         (llama-index-cli, llama-index-packs)                    │
├─────────────────────────────────────────────────────────────────┤
│                    INTEGRATION LAYER                             │
│     (llama-index-integrations: 558+ providers/services)         │
├─────────────────────────────────────────────────────────────────┤
│                    AGENT & WORKFLOW LAYER                        │
│     (ReAct agents, Function agents, Multi-agent workflows)      │
├─────────────────────────────────────────────────────────────────┤
│                  QUERY PROCESSING LAYER                          │
│  (Query Engines, Retrievers, Response Synthesizers, Rerankers)  │
├─────────────────────────────────────────────────────────────────┤
│                      STORAGE LAYER                               │
│  (Document Store, Vector Store, Graph Store, Index Store)       │
├─────────────────────────────────────────────────────────────────┤
│                    CORE ENGINE LAYER                             │
│  (Schema, LLM, Embeddings, Indices, Ingestion, Prompts)         │
└─────────────────────────────────────────────────────────────────┘
```

---

## 1. CORE ENGINE LAYER
**Location**: `llama-index-core/llama_index/core/`

Tầng nền tảng chứa các abstraction cơ bản và engine xử lý cốt lõi của framework.

### Chức năng chính:
- Định nghĩa các data structures cơ bản (Document, Node, Embedding)
- Cung cấp interface cho LLM và Embedding models
- Quản lý pipeline ingestion (chuyển đổi document → nodes)
- Triển khai các loại Index khác nhau
- Quản lý prompts và templates

### Các module con:
| Module | Mô tả |
|--------|-------|
| `schema.py` | Core data structures: `Document`, `TextNode`, `ImageNode`, `IndexNode` |
| `llms/` | LLM abstraction: `BaseLLM`, structured prediction, function calling |
| `embeddings/` | Embedding models: `BaseEmbedding`, multi-modal embeddings |
| `indices/` | 10+ loại index: VectorStore, Keyword, Tree, KnowledgeGraph, etc. |
| `ingestion/` | `IngestionPipeline`: document processing và transformation |
| `node_parser/` | Text splitting: SentenceSplitter, FileNodeParser |
| `prompts/` | Prompt management: templates, selectors, mixins |

### Design Patterns sử dụng:
- **Template Method**: Abstract methods trong base classes
- **Strategy**: Nhiều implementations cho mỗi interface
- **Factory**: `from_defaults()`, `from_documents()` methods

---

## 2. STORAGE LAYER
**Location**: `llama-index-core/llama_index/core/storage/`, `vector_stores/`, `graph_stores/`

Tầng persistence xử lý lưu trữ và truy xuất dữ liệu.

### Chức năng chính:
- Lưu trữ Documents và Nodes
- Quản lý Vector embeddings
- Lưu trữ Knowledge Graphs
- Persistence metadata của Indices

### Các component chính:
| Component | Mô tả |
|-----------|-------|
| `StorageContext` | Orchestrator cho tất cả storage types |
| `BaseDocumentStore` | Lưu trữ nodes (SimpleDocumentStore, KVDocumentStore) |
| `BasePydanticVectorStore` | Vector storage với similarity search |
| `GraphStore` | Knowledge graph storage |
| `BaseIndexStore` | Index metadata storage |

### Đặc điểm:
- Support in-memory storage (default) và persistent storage
- Plugin architecture cho các external vector stores (Pinecone, Chroma, etc.)
- Flexible query modes: semantic, sparse, hybrid, MMR

---

## 3. QUERY PROCESSING LAYER
**Location**: `llama-index-core/llama_index/core/query_engine/`, `retrievers/`, `response_synthesizers/`, `postprocessor/`

Tầng xử lý queries từ người dùng và tổng hợp câu trả lời.

### Chức năng chính:
- Nhận và xử lý user queries
- Truy xuất thông tin liên quan từ indices
- Tổng hợp câu trả lời từ retrieved context
- Post-processing và reranking kết quả

### Luồng xử lý Query:
```
User Query → Query Engine → Retriever → Nodes
                                           ↓
                          Response Synthesizer ← Postprocessors
                                           ↓
                                        Response
```

### Các component chính:
| Component | Mô tả |
|-----------|-------|
| `BaseQueryEngine` | 15+ query engine implementations |
| `BaseRetriever` | Retrieval strategies (fusion, recursive, router) |
| `BaseSynthesizer` | Response modes: refine, accumulate, tree summarize |
| `BaseNodePostprocessor` | Reranking: LLM, SBERT, RankGPT, filtering |

### Query Engine types:
- `RetrieverQueryEngine`: Retrieve + Synthesize (phổ biến nhất)
- `RouterQueryEngine`: Route đến multiple engines
- `SubQuestionQueryEngine`: Phân tách câu hỏi phức tạp
- `KnowledgeGraphQueryEngine`: Truy vấn knowledge graphs
- `SQLQueryEngine`, `PandasQueryEngine`: Structured data

---

## 4. AGENT & WORKFLOW LAYER
**Location**: `llama-index-core/llama_index/core/agent/`, `workflow/`, `tools/`

Tầng autonomous systems hỗ trợ các tác vụ phức tạp và multi-step reasoning.

### Chức năng chính:
- ReAct reasoning loop (Reason + Act)
- Function calling và tool use
- Workflow orchestration với event-driven architecture
- Multi-agent collaboration

### Các component chính:
| Component | Mô tả |
|-----------|-------|
| `ReactAgent` | LLM-based reasoning loop |
| `FunctionAgent` | Function calling agent |
| `CodeActAgent` | Code generation agent |
| `Workflow` | Event-driven workflow orchestration |
| `BaseTool` | Tool abstraction: FunctionTool, QueryEngineTool |

### Design Patterns:
- **Observer**: Event-driven workflow system
- **Command**: Tool calling abstraction
- **State Machine**: Agent state management

---

## 5. INTEGRATION LAYER
**Location**: `llama-index-integrations/`

Tầng plugins tích hợp với các external services và platforms.

### Chức năng chính:
- Kết nối với 100+ LLM providers (OpenAI, Claude, Llama, etc.)
- Tích hợp 70+ embedding providers
- Kết nối với các vector databases (Pinecone, Chroma, Milvus, etc.)
- Data loaders cho nhiều định dạng file

### Cấu trúc:
```
llama-index-integrations/
├── llms/           # 100+ LLM providers
├── embeddings/     # 70+ embedding providers
├── vector_stores/  # Vector database integrations
├── readers/        # Data loaders
├── callbacks/      # Monitoring/observability
├── agent/          # Agent framework integrations
├── tools/          # External tool integrations
└── ... (26 categories total)
```

### Naming Convention:
- Pattern: `llama-index-[category]-[provider]`
- Ví dụ: `llama-index-llms-openai`, `llama-index-embeddings-huggingface`

---

## 6. APPLICATION LAYER
**Location**: `llama-index-cli/`, `llama-index-packs/`

Tầng ứng dụng cung cấp CLI tools và pre-built solutions.

### Chức năng chính:
- Command-line interface cho LlamaIndex operations
- Pre-built templates (LlamaPacks) cho các use cases phổ biến
- Development tools

### Components:
| Component | Mô tả |
|-----------|-------|
| `llama-index-cli` | CLI: rag, download-llamapack, upgrade |
| `llama-index-packs` | 51 pre-built solution packs |
| `llama-dev` | Development automation CLI |

### LlamaPacks phổ biến:
- `llama-index-packs-rag`: Basic RAG setup
- `llama-index-packs-agent-search-retriever`: Agent with search
- `llama-index-packs-fusion-retriever`: Hybrid retrieval
- `llama-index-packs-neo4j-query-engine`: Graph database queries

---

## CROSS-CUTTING CONCERNS

### Settings & Configuration
- `Settings` class: Global configuration (LLM, embed_model, chunk_size, etc.)
- Lazy initialization pattern cho performance

### Callbacks & Observability
- `CallbackManager`: Event subscription system
- `BaseCallbackHandler`: Custom handlers
- Events: Query, Retrieval, Synthesis, LLM, Embedding

### Instrumentation & Tracing
- `Dispatcher`: Centralized event dispatch
- Span system cho distributed tracing
- Integration với OpenTelemetry

---

## DATA FLOW TỔNG QUAN

### 1. Document Ingestion Flow:
```
Documents
    ↓
IngestionPipeline
├── NodeParser (text splitting)
├── MetadataExtractor (optional)
└── Embedding (vectorization)
    ↓
Storage
├── DocumentStore (nodes)
├── VectorStore (embeddings)
└── IndexStore (metadata)
    ↓
Index Ready
```

### 2. Query Processing Flow:
```
User Query
    ↓
Query Engine
    ↓
Retriever
├── VectorStore.query()
├── KeywordTable.query()
└── Graph.query()
    ↓
NodeWithScore[]
    ↓
Postprocessors
├── Rerank
├── Filter
└── Optimize
    ↓
Response Synthesizer
├── LLM.chat()
└── Prompt template
    ↓
Response
```

---

## FILE CẤU TRÚC OUTPUT

```
personal_analyze/
├── 01-layers-overview.md          # Tài liệu này
├── core-engine/
│   ├── README.md                  # Tổng quan Core Engine
│   ├── schema.md                  # Data structures
│   ├── llms.md                    # LLM abstraction
│   ├── embeddings.md              # Embedding models
│   ├── indices.md                 # Index implementations
│   └── ingestion.md               # Ingestion pipeline
├── storage-layer/
│   ├── README.md                  # Tổng quan Storage
│   ├── storage_context.md         # StorageContext
│   └── vector_stores.md           # Vector store types
├── query-processing/
│   ├── README.md                  # Tổng quan Query Processing
│   ├── query_engine.md            # Query engines
│   ├── retrievers.md              # Retriever strategies
│   └── response_synthesizers.md   # Response synthesis modes
├── agent-workflow/
│   ├── README.md                  # Tổng quan Agent & Workflow
│   ├── react_agent.md             # ReAct agent
│   └── workflow.md                # Workflow system
├── integration-layer/
│   ├── README.md                  # Tổng quan Integrations
│   └── popular_integrations.md    # Popular providers
└── application-layer/
    ├── README.md                  # Tổng quan Applications
    └── llama_packs.md             # LlamaPacks guide
```

---

## NEXT STEPS

Tiếp theo sẽ phân tích chi tiết từng layer:
1. **Tầng 2**: Xác định core components trong mỗi layer
2. **Tầng 3**: Phân tích chi tiết từng component với sequence diagrams và code examples
