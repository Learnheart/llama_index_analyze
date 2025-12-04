# CORE ENGINE LAYER

## Tổng quan

Core Engine Layer là tầng nền tảng của LlamaIndex, chứa các abstraction cơ bản và engine xử lý cốt lõi. Tất cả các tính năng khác đều được xây dựng trên tầng này.

**Location**: `llama-index-core/llama_index/core/`

---

## CORE COMPONENTS

### 1. Schema & Data Structures
**File**: `schema.py` (~600 lines)

Định nghĩa các data structures cơ bản của toàn bộ framework.

| Class | Mô tả |
|-------|-------|
| `BaseComponent` | Base class cho tất cả serializable components |
| `TransformComponent` | Base cho pipeline transformations |
| `Document` | Đại diện cho một document với text và metadata |
| `BaseNode` | Abstract base cho tất cả node types |
| `TextNode` | Node chứa text content |
| `ImageNode` | Node chứa image data |
| `IndexNode` | Composite node trỏ đến index khác |
| `NodeWithScore` | Node kèm similarity score |
| `QueryBundle` | Normalized query representation |

**Chi tiết**: Xem file `schema.md`

---

### 2. LLM Abstraction
**Directory**: `llms/`, `base/llms/`

Interface và implementations cho Large Language Models.

| Component | File | Mô tả |
|-----------|------|-------|
| `BaseLLM` | `base/llms/base.py` | Abstract interface cho LLMs |
| `LLM` | `llms/llm.py` | Extended implementation với structured prediction |
| `StructuredLLM` | `llms/structured_llm.py` | Wrapper cho structured outputs |
| `MockLLM` | `llms/mock.py` | Mock LLM cho testing |
| `FunctionCallingLLM` | `llms/function_calling.py` | Function calling support |

**Key Methods**:
- `chat(messages)` → `ChatResponse`
- `complete(prompt)` → `CompletionResponse`
- `structured_predict(output_cls, prompt)` → Pydantic model
- `predict_and_call_tools(tools, prompt)` → Tool selection

**Chi tiết**: Xem file `llms.md`

---

### 3. Embedding Models
**Directory**: `embeddings/`, `base/embeddings/`

Interface và implementations cho text/image embeddings.

| Component | File | Mô tả |
|-----------|------|-------|
| `BaseEmbedding` | `base/embeddings/base.py` | Abstract embedding interface |
| `MultiModalEmbedding` | `embeddings/multi_modal_base.py` | Text + image embeddings |
| `MockEmbedding` | `embeddings/mock_embed_model.py` | Mock embedding cho testing |

**Key Methods**:
- `get_text_embedding(text)` → `List[float]`
- `get_query_embedding(query)` → `List[float]`
- `get_image_embedding(image_path)` → `List[float]`

**Chi tiết**: Xem file `embeddings.md`

---

### 4. Index Implementations
**Directory**: `indices/`

Các chiến lược indexing khác nhau cho dữ liệu.

| Index Type | Directory | Mô tả |
|------------|-----------|-------|
| `VectorStoreIndex` | `indices/vector_store/` | Semantic search với embeddings |
| `KeywordTableIndex` | `indices/keyword_table/` | Keyword/BM25 matching |
| `TreeIndex` | `indices/tree/` | Hierarchical indexing |
| `ListIndex` | `indices/list/` | Simple sequential index |
| `KnowledgeGraphIndex` | `indices/knowledge_graph/` | Entity-relation graphs |
| `PropertyGraphIndex` | `indices/property_graph/` | Labeled property graphs |
| `DocumentSummaryIndex` | `indices/document_summary/` | Document-level summaries |
| `MultiModalIndex` | `indices/multi_modal/` | Image + text indexing |
| `StructStoreIndex` | `indices/struct_store/` | SQL/structured data |

**Base Class**: `BaseIndex` (file: `indices/base.py`)

**Key Methods**:
- `from_documents(documents)` → Index
- `insert_nodes(nodes)` → void
- `as_retriever()` → BaseRetriever
- `as_query_engine()` → BaseQueryEngine

**Chi tiết**: Xem file `indices.md`

---

### 5. Ingestion Pipeline
**Directory**: `ingestion/`

Pipeline xử lý documents thành nodes với embeddings.

| Component | File | Mô tả |
|-----------|------|-------|
| `IngestionPipeline` | `ingestion/pipeline.py` | Main pipeline orchestrator |
| `run_transformations` | `ingestion/transformations.py` | Execute transformation chain |
| `IngestionCache` | `ingestion/cache.py` | Cache transformation results |
| `DataSource` | `ingestion/data_sources.py` | Data input sources |
| `DataSink` | `ingestion/data_sinks.py` | Data output sinks |

**Chi tiết**: Xem file `ingestion.md`

---

### 6. Node Parser / Text Splitter
**Directory**: `node_parser/`, `text_splitter/`

Chuyển đổi documents thành nodes (chunks).

| Component | File | Mô tả |
|-----------|------|-------|
| `NodeParser` | `node_parser/interface.py` | Base class (TransformComponent) |
| `SentenceSplitter` | `node_parser/text/sentence.py` | Split by sentences |
| `TokenTextSplitter` | `node_parser/text/token.py` | Split by tokens |
| `SentenceWindowNodeParser` | `node_parser/text/sentence_window.py` | Sliding window |
| `SemanticSplitterNodeParser` | `node_parser/text/semantic_splitter.py` | Semantic-based splitting |
| `FileNodeParser` | `node_parser/file/` | File format specific parsers |
| `RelationalNodeParser` | `node_parser/relational/` | Relational data parsing |

**Chi tiết**: Xem file `node_parser.md`

---

### 7. Prompts & Templates
**Directory**: `prompts/`

Quản lý prompt templates cho LLM interactions.

| Component | File | Mô tả |
|-----------|------|-------|
| `BasePromptTemplate` | `prompts/base.py` | Base prompt interface |
| `PromptTemplate` | `prompts/prompts.py` | Simple text prompt |
| `ChatPromptTemplate` | `prompts/chat_prompts.py` | Multi-turn chat prompts |
| `SelectorPromptTemplate` | `prompts/prompts.py` | Multi-choice prompts |
| `PromptMixin` | `prompts/mixin.py` | Adds prompt management to classes |
| Default Prompts | `prompts/default_prompts.py` | Built-in default prompts |

**Chi tiết**: Xem file `prompts.md`

---

### 8. Data Readers
**Directory**: `readers/`

Load data từ various sources.

| Component | File | Mô tả |
|-----------|------|-------|
| `BaseReader` | `readers/base.py` | Abstract reader interface |
| `SimpleDirectoryReader` | `readers/simple_directory_reader.py` | Directory traversal |
| `FileReader` | `readers/file/` | File format readers |
| `download_loader` | `readers/download.py` | Download từ LlamaHub |

---

### 9. Settings & Configuration
**File**: `settings.py`

Global configuration cho framework.

```python
from llama_index.core import Settings

Settings.llm = OpenAI(model="gpt-4")
Settings.embed_model = OpenAIEmbedding()
Settings.chunk_size = 1024
Settings.chunk_overlap = 20
```

**Properties**:
- `llm`: Default LLM
- `embed_model`: Default embedding model
- `node_parser`: Default node parser
- `callback_manager`: Callback handlers
- `chunk_size`, `chunk_overlap`: Chunking settings

---

### 10. Callbacks & Instrumentation
**Directory**: `callbacks/`, `instrumentation/`

Event handling và observability.

| Component | File | Mô tả |
|-----------|------|-------|
| `CallbackManager` | `callbacks/base.py` | Event subscription |
| `BaseCallbackHandler` | `callbacks/base_handler.py` | Handler interface |
| `LlamaDebugHandler` | `callbacks/llama_debug.py` | Debug logging |
| `TokenCountingHandler` | `callbacks/token_counting.py` | Token usage tracking |
| `Dispatcher` | `instrumentation/dispatcher.py` | Centralized event dispatch |

---

## DESIGN PATTERNS

### 1. Template Method Pattern
Abstract methods trong base classes được implement ở subclasses:
```python
class BaseIndex:
    @abstractmethod
    def _build_index_from_nodes(self, nodes) -> IndexStruct:
        """Implemented by each index type"""
        pass
```

### 2. Factory Pattern
Factory methods cho flexible object creation:
```python
index = VectorStoreIndex.from_documents(documents)
storage = StorageContext.from_defaults()
```

### 3. Strategy Pattern
Nhiều implementations cho cùng interface:
```python
# Different node parsers for same interface
parser = SentenceSplitter(chunk_size=1024)
parser = TokenTextSplitter(chunk_size=1024)
parser = SemanticSplitterNodeParser(embed_model=embed)
```

### 4. Mixin Pattern
Reusable functionality qua mixins:
```python
class QueryEngine(PromptMixin, DispatcherSpanMixin):
    # Gets prompt management + instrumentation
    pass
```

---

## COMPONENT RELATIONSHIPS

```
┌─────────────────────────────────────────────────────────────────┐
│                         Settings                                 │
│  (Global configuration: llm, embed_model, chunk_size, etc.)    │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    IngestionPipeline                             │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │  Documents → NodeParser → Nodes → Embedding → Nodes+Embed  │ │
│  └─────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                         BaseIndex                                │
│  ┌──────────────────┐  ┌──────────────────┐  ┌────────────────┐ │
│  │ VectorStoreIndex │  │ KeywordTableIndex│  │ KnowledgeGraph │ │
│  └──────────────────┘  └──────────────────┘  └────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

---

## FILES TRONG FOLDER NÀY

| File | Mô tả |
|------|-------|
| `README.md` | Tài liệu này |
| `schema.md` | Phân tích chi tiết data structures |
| `llms.md` | Phân tích LLM abstraction |
| `embeddings.md` | Phân tích Embedding models |
| `indices.md` | Phân tích các loại Index |
| `ingestion.md` | Phân tích Ingestion Pipeline |
| `node_parser.md` | Phân tích Node Parser |
| `prompts.md` | Phân tích Prompt management |
