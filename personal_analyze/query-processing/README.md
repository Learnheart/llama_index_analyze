# QUERY PROCESSING LAYER

## Tổng quan

Query Processing Layer xử lý user queries và tổng hợp câu trả lời. Đây là layer quan trọng nhất cho RAG applications, bao gồm 4 sub-components chính: Query Engines, Retrievers, Response Synthesizers, và Postprocessors.

**Location**: `llama-index-core/llama_index/core/query_engine/`, `retrievers/`, `response_synthesizers/`, `postprocessor/`

---

## QUERY PROCESSING FLOW

```mermaid
sequenceDiagram
    participant User
    participant QueryEngine
    participant Retriever
    participant PostProcessor
    participant Synthesizer
    participant LLM

    User->>QueryEngine: query("What is X?")
    QueryEngine->>Retriever: retrieve(query)
    Retriever->>Retriever: search index
    Retriever-->>QueryEngine: List[NodeWithScore]
    QueryEngine->>PostProcessor: postprocess(nodes)
    PostProcessor->>PostProcessor: rerank/filter
    PostProcessor-->>QueryEngine: filtered nodes
    QueryEngine->>Synthesizer: synthesize(query, nodes)
    Synthesizer->>LLM: chat(prompt + context)
    LLM-->>Synthesizer: response text
    Synthesizer-->>QueryEngine: Response
    QueryEngine-->>User: Response
```

---

## CORE COMPONENTS

### 1. Query Engines
**Directory**: `query_engine/`

Query Engine là entry point chính để query dữ liệu. Nó orchestrates retrieval và synthesis.

#### BaseQueryEngine
**File**: `base/base_query_engine.py`

```python
class BaseQueryEngine(PromptMixin, DispatcherSpanMixin):
    @abstractmethod
    def _query(self, query_bundle: QueryBundle) -> RESPONSE_TYPE:
        pass

    def query(self, str_or_query_bundle) -> RESPONSE_TYPE:
        """Main query method"""

    async def aquery(self, str_or_query_bundle) -> RESPONSE_TYPE:
        """Async query"""
```

#### Query Engine Types

| Engine | File | Mô tả |
|--------|------|-------|
| `RetrieverQueryEngine` | `retriever_query_engine.py` | Retrieve + Synthesize (phổ biến nhất) |
| `RouterQueryEngine` | `router_query_engine.py` | Route to multiple engines |
| `TransformQueryEngine` | `transform_query_engine.py` | Pre/post-process queries |
| `MultiStepQueryEngine` | `multistep_query_engine.py` | Multi-turn reasoning |
| `SubQuestionQueryEngine` | `sub_question_query_engine.py` | Decompose complex questions |
| `KnowledgeGraphQueryEngine` | `knowledge_graph_query_engine.py` | Query knowledge graphs |
| `NLSQLTableQueryEngine` | `sql_query_engine.py` | Natural language to SQL |
| `PandasQueryEngine` | `pandas/pandas_query_engine.py` | Query DataFrames |
| `CitationQueryEngine` | `citation_query_engine.py` | Add citations to responses |
| `FLAREQueryEngine` | `flare/flare_query_engine.py` | Forward-looking active retrieval |
| `RetryQueryEngine` | `retry_query_engine.py` | Retry with refinement |
| `JSONalyzeQueryEngine` | `jsonalyze/jsonalyze_query_engine.py` | JSON analysis |

**Chi tiết**: Xem file `query_engine.md`

---

### 2. Retrievers
**Directory**: `retrievers/`

Retriever lấy các nodes liên quan từ index dựa trên query.

#### BaseRetriever
**File**: `base/base_retriever.py`

```python
class BaseRetriever(PromptMixin, DispatcherSpanMixin):
    @abstractmethod
    def _retrieve(self, query_bundle: QueryBundle) -> List[NodeWithScore]:
        pass

    def retrieve(self, query_bundle) -> List[NodeWithScore]:
        """Retrieve relevant nodes"""
```

#### Retriever Types

| Retriever | File | Mô tả |
|-----------|------|-------|
| `VectorIndexRetriever` | (from VectorStoreIndex) | Semantic similarity search |
| `KeywordTableRetriever` | (from KeywordTableIndex) | Keyword/BM25 matching |
| `AutoMergingRetriever` | `auto_merging_retriever.py` | Merge hierarchical nodes |
| `FusionRetriever` | `fusion_retriever.py` | Multi-query fusion (RRF) |
| `RecursiveRetriever` | `recursive_retriever.py` | Recursive patterns |
| `RouterRetriever` | `router_retriever.py` | Route to multiple retrievers |
| `TransformRetriever` | `transform_retriever.py` | Query transformation wrapper |

**Chi tiết**: Xem file `retrievers.md`

---

### 3. Response Synthesizers
**Directory**: `response_synthesizers/`

Synthesizer tổng hợp câu trả lời từ retrieved nodes.

#### BaseSynthesizer
**File**: `response_synthesizers/base.py`

```python
class BaseSynthesizer(PromptMixin, DispatcherSpanMixin):
    @abstractmethod
    def get_response(self, query_str, text_chunks, **kwargs) -> RESPONSE_TYPE:
        pass

    def synthesize(self, query, nodes) -> RESPONSE_TYPE:
        """Synthesize response from nodes"""
```

#### Response Modes

| Mode | Class | Mô tả |
|------|-------|-------|
| `REFINE` | `RefineResponseBuilder` | Iteratively refine answer |
| `COMPACT` | `CompactAndRefineResponseBuilder` | Compact context + refine |
| `TREE_SUMMARIZE` | `TreeSummarizeResponseBuilder` | Hierarchical summarization |
| `SIMPLE_SUMMARIZE` | `SimpleSummarizeResponseBuilder` | One-shot summarization |
| `ACCUMULATE` | `AccumulateResponseBuilder` | Stuff all context |
| `COMPACT_ACCUMULATE` | `CompactAndAccumulateResponseBuilder` | Compact + stuff |
| `NO_TEXT` | `NoTextResponseBuilder` | Return nodes only |
| `CONTEXT_ONLY` | `ContextOnlyResponseBuilder` | Return context only |
| `GENERATION` | `GenerationResponseBuilder` | Generate without context |

**Chi tiết**: Xem file `response_synthesizers.md`

---

### 4. Node Postprocessors
**Directory**: `postprocessor/`

Postprocessor xử lý và lọc retrieved nodes trước khi synthesis.

#### BaseNodePostprocessor
**File**: `postprocessor/types.py`

```python
class BaseNodePostprocessor(BaseComponent, DispatcherSpanMixin):
    @abstractmethod
    def _postprocess_nodes(
        self, nodes: List[NodeWithScore], query_bundle: QueryBundle
    ) -> List[NodeWithScore]:
        pass
```

#### Postprocessor Types

| Postprocessor | File | Mô tả |
|---------------|------|-------|
| `LLMRerank` | `llm_rerank.py` | LLM-based reranking |
| `SentenceTransformerRerank` | `sbert_rerank.py` | SBERT reranking |
| `CohereRerank` | (integration) | Cohere rerank API |
| `RankGPTRerank` | `rankGPT_rerank.py` | RankGPT algorithm |
| `StructuredLLMRerank` | `structured_llm_rerank.py` | Structured output reranking |
| `MetadataReplacementPostProcessor` | `metadata_replacement.py` | Replace with metadata |
| `LongContextReorder` | `node_recency.py` | Reorder for long context |
| `SimilarityPostprocessor` | `node.py` | Filter by similarity |
| `KeywordNodePostprocessor` | `node.py` | Filter by keywords |
| `PIINodePostprocessor` | `pii.py` | PII anonymization |

**Chi tiết**: Xem file `postprocessors.md`

---

## USAGE EXAMPLES

### Basic Query Engine
```python
from llama_index.core import VectorStoreIndex, SimpleDirectoryReader

# Load documents and create index
documents = SimpleDirectoryReader("data/").load_data()
index = VectorStoreIndex.from_documents(documents)

# Create query engine and query
query_engine = index.as_query_engine()
response = query_engine.query("What is the capital of France?")
```

### With Custom Settings
```python
query_engine = index.as_query_engine(
    similarity_top_k=5,
    response_mode="tree_summarize",
    node_postprocessors=[
        SimilarityPostprocessor(similarity_cutoff=0.7),
        LLMRerank(top_n=3)
    ]
)
```

### Router Query Engine
```python
from llama_index.core.query_engine import RouterQueryEngine
from llama_index.core.selectors import LLMSingleSelector

query_engine = RouterQueryEngine(
    selector=LLMSingleSelector.from_defaults(),
    query_engine_tools=[
        QueryEngineTool(
            query_engine=wiki_engine,
            metadata=ToolMetadata(description="Wikipedia search")
        ),
        QueryEngineTool(
            query_engine=arxiv_engine,
            metadata=ToolMetadata(description="ArXiv papers search")
        )
    ]
)
```

### Sub-Question Query Engine
```python
from llama_index.core.query_engine import SubQuestionQueryEngine
from llama_index.core.tools import QueryEngineTool

query_engine = SubQuestionQueryEngine.from_defaults(
    query_engine_tools=[
        QueryEngineTool(
            query_engine=sales_engine,
            metadata=ToolMetadata(name="sales", description="Sales data")
        ),
        QueryEngineTool(
            query_engine=hr_engine,
            metadata=ToolMetadata(name="hr", description="HR data")
        )
    ]
)

# Complex question decomposed automatically
response = query_engine.query(
    "Compare sales performance and employee satisfaction in Q1 vs Q2"
)
```

### Custom Retriever with Postprocessing
```python
from llama_index.core.retrievers import VectorIndexRetriever
from llama_index.core.query_engine import RetrieverQueryEngine
from llama_index.core.postprocessor import LLMRerank

retriever = VectorIndexRetriever(
    index=index,
    similarity_top_k=10
)

reranker = LLMRerank(
    choice_batch_size=5,
    top_n=3
)

query_engine = RetrieverQueryEngine(
    retriever=retriever,
    node_postprocessors=[reranker]
)
```

### Fusion Retriever
```python
from llama_index.core.retrievers import QueryFusionRetriever

retriever = QueryFusionRetriever(
    retrievers=[vector_retriever, keyword_retriever],
    retriever_weights=[0.7, 0.3],
    num_queries=4,  # Generate 4 query variations
    mode="reciprocal_rerank"  # Reciprocal Rank Fusion
)
```

---

## RESPONSE SYNTHESIS MODES COMPARISON

```
┌────────────────────────────────────────────────────────────────┐
│                        REFINE MODE                              │
│  Query + Node1 → Answer1                                        │
│  Query + Answer1 + Node2 → Answer2                              │
│  Query + Answer2 + Node3 → Final Answer                         │
│  Pros: Thorough | Cons: Slow, expensive                        │
└────────────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────────────┐
│                     TREE_SUMMARIZE MODE                         │
│           [Node1, Node2]      [Node3, Node4]                    │
│                 ↓                   ↓                           │
│            Summary1             Summary2                        │
│                 ↓                   ↓                           │
│                    Final Summary                                │
│  Pros: Good for many nodes | Cons: May lose detail             │
└────────────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────────────┐
│                      COMPACT MODE                               │
│  [Node1 + Node2 + Node3] → Compacted Context → Answer          │
│  Pros: Efficient | Cons: May exceed context window             │
└────────────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────────────┐
│                   SIMPLE_SUMMARIZE MODE                         │
│  [All Nodes] → Single LLM Call → Answer                        │
│  Pros: Fast, cheap | Cons: Limited by context window           │
└────────────────────────────────────────────────────────────────┘
```

---

## DESIGN PATTERNS

### 1. Pipeline Pattern
Query processing là một pipeline:
```
Query → Transform → Retrieve → Postprocess → Synthesize → Response
```

### 2. Strategy Pattern
Multiple implementations cho mỗi step:
- Query Engines: Router, Multistep, SubQuestion
- Synthesizers: Refine, TreeSummarize, Compact
- Postprocessors: LLMRerank, SBertRerank, Filter

### 3. Decorator Pattern
TransformQueryEngine wraps khác query engines:
```python
transformed_engine = TransformQueryEngine(
    query_engine=base_engine,
    query_transform=HyDEQueryTransform()
)
```

### 4. Composite Pattern
SubQuestionQueryEngine decomposes và aggregates:
```python
# Complex query → multiple sub-queries → combined answer
```

---

## COMPONENT RELATIONSHIPS

```
┌─────────────────────────────────────────────────────────────────┐
│                        User Query                                │
│                            │                                     │
│                            ▼                                     │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │                     QueryEngine                              │ │
│  │  ┌─────────────────────────────────────────────────────────┐ │ │
│  │  │ RetrieverQueryEngine │ RouterQueryEngine │ SubQuestion │ │ │
│  │  └─────────────────────────────────────────────────────────┘ │ │
│  └─────────────────────────────────────────────────────────────┘ │
│                            │                                     │
│              ┌─────────────┴─────────────┐                       │
│              ▼                           ▼                       │
│  ┌───────────────────────┐   ┌───────────────────────┐          │
│  │      Retriever        │   │   ResponseSynthesizer │          │
│  │  ┌────────────────┐   │   │  ┌─────────────────┐  │          │
│  │  │Vector│Keyword│ │   │   │  │Refine│Tree│... │  │          │
│  │  └────────────────┘   │   │  └─────────────────┘  │          │
│  └───────────────────────┘   └───────────────────────┘          │
│              │                           ▲                       │
│              ▼                           │                       │
│  ┌───────────────────────┐               │                       │
│  │   NodePostprocessors  │───────────────┘                       │
│  │  ┌─────────────────┐  │                                       │
│  │  │Rerank│Filter│...│  │                                       │
│  │  └─────────────────┘  │                                       │
│  └───────────────────────┘                                       │
└─────────────────────────────────────────────────────────────────┘
```

---

## FILES TRONG FOLDER NÀY

| File | Mô tả |
|------|-------|
| `README.md` | Tài liệu này |
| `query_engine.md` | Phân tích chi tiết các Query Engine |
| `retrievers.md` | Phân tích Retriever strategies |
| `response_synthesizers.md` | Phân tích Response modes |
| `postprocessors.md` | Phân tích Postprocessor types |
