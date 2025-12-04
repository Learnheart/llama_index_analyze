# RetrieverQueryEngine - Phân Tích Chi Tiết

## Tổng quan

`RetrieverQueryEngine` là query engine phổ biến nhất trong LlamaIndex. Nó kết hợp một Retriever (để lấy relevant nodes) với một Response Synthesizer (để tổng hợp câu trả lời từ context).

**File**: `llama-index-core/llama_index/core/query_engine/retriever_query_engine.py`
**Lines**: ~226 lines

---

## 1. Sequence Diagram

### 1.1. Query Flow

```mermaid
sequenceDiagram
    participant User
    participant RetrieverQueryEngine
    participant Retriever
    participant NodePostprocessors
    participant ResponseSynthesizer
    participant LLM

    User->>RetrieverQueryEngine: query("What is X?")
    activate RetrieverQueryEngine

    Note over RetrieverQueryEngine: Wrap in callback event

    RetrieverQueryEngine->>Retriever: retrieve(query_bundle)
    activate Retriever
    Retriever->>Retriever: Search index
    Retriever-->>RetrieverQueryEngine: List[NodeWithScore]
    deactivate Retriever

    loop For each postprocessor
        RetrieverQueryEngine->>NodePostprocessors: postprocess_nodes(nodes)
        NodePostprocessors-->>RetrieverQueryEngine: filtered/reranked nodes
    end

    RetrieverQueryEngine->>ResponseSynthesizer: synthesize(query, nodes)
    activate ResponseSynthesizer
    ResponseSynthesizer->>LLM: chat/complete(prompt + context)
    LLM-->>ResponseSynthesizer: response text
    ResponseSynthesizer-->>RetrieverQueryEngine: Response
    deactivate ResponseSynthesizer

    RetrieverQueryEngine-->>User: Response
    deactivate RetrieverQueryEngine
```

---

## 2. Class Structure

```python
class RetrieverQueryEngine(BaseQueryEngine):
    """
    Retriever query engine.

    Kế thừa từ BaseQueryEngine, implements PromptMixin.
    """
```

### 2.1. Key Attributes

| Attribute | Type | Mô tả |
|-----------|------|-------|
| `_retriever` | `BaseRetriever` | Retriever để lấy relevant nodes |
| `_response_synthesizer` | `BaseSynthesizer` | Synthesizer để tạo response |
| `_node_postprocessors` | `List[BaseNodePostprocessor]` | Postprocessors để filter/rerank |
| `callback_manager` | `CallbackManager` | Event handling |

---

## 3. Core Methods Analysis

### 3.1. `__init__` - Constructor

**File**: `retriever_query_engine.py:37-56`

```python
def __init__(
    self,
    retriever: BaseRetriever,
    response_synthesizer: Optional[BaseSynthesizer] = None,
    node_postprocessors: Optional[List[BaseNodePostprocessor]] = None,
    callback_manager: Optional[CallbackManager] = None,
) -> None:
    self._retriever = retriever

    # Default response synthesizer if not provided
    self._response_synthesizer = response_synthesizer or get_response_synthesizer(
        llm=Settings.llm,
        callback_manager=callback_manager or Settings.callback_manager,
    )

    self._node_postprocessors = node_postprocessors or []

    # Propagate callback manager to postprocessors
    for node_postprocessor in self._node_postprocessors:
        node_postprocessor.callback_manager = callback_manager

    super().__init__(callback_manager=callback_manager)
```

**Key Points**:
- Retriever là required parameter
- Response synthesizer có default (COMPACT mode)
- Postprocessors là optional list
- Callback manager được propagate đến tất cả components

---

### 3.2. `from_args` - Factory Method

**File**: `retriever_query_engine.py:62-128`

```python
@classmethod
def from_args(
    cls,
    retriever: BaseRetriever,
    llm: Optional[LLM] = None,
    response_synthesizer: Optional[BaseSynthesizer] = None,
    node_postprocessors: Optional[List[BaseNodePostprocessor]] = None,
    callback_manager: Optional[CallbackManager] = None,
    # response synthesizer args
    response_mode: ResponseMode = ResponseMode.COMPACT,
    text_qa_template: Optional[BasePromptTemplate] = None,
    refine_template: Optional[BasePromptTemplate] = None,
    summary_template: Optional[BasePromptTemplate] = None,
    simple_template: Optional[BasePromptTemplate] = None,
    output_cls: Optional[Type[BaseModel]] = None,
    use_async: bool = False,
    streaming: bool = False,
    verbose: bool = False,
    **kwargs: Any,
) -> "RetrieverQueryEngine":
```

**Usage**:
```python
query_engine = RetrieverQueryEngine.from_args(
    retriever=index.as_retriever(),
    response_mode=ResponseMode.TREE_SUMMARIZE,
    streaming=True,
)
```

---

### 3.3. `_query` - Core Query Logic

**File**: `retriever_query_engine.py:190-203`

```python
@dispatcher.span
def _query(self, query_bundle: QueryBundle) -> RESPONSE_TYPE:
    """Answer a query."""
    # Step 1: Wrap in callback event
    with self.callback_manager.event(
        CBEventType.QUERY, payload={EventPayload.QUERY_STR: query_bundle.query_str}
    ) as query_event:

        # Step 2: Retrieve relevant nodes
        nodes = self.retrieve(query_bundle)

        # Step 3: Synthesize response
        response = self._response_synthesizer.synthesize(
            query=query_bundle,
            nodes=nodes,
        )

        # Step 4: End callback event
        query_event.on_end(payload={EventPayload.RESPONSE: response})

    return response
```

**Execution Flow**:
1. **Callback Event Start**: Track query for observability
2. **Retrieve**: Call retriever + postprocessors
3. **Synthesize**: Generate response from context
4. **Callback Event End**: Record response

---

### 3.4. `retrieve` - Retrieval with Postprocessing

**File**: `retriever_query_engine.py:148-150`

```python
def retrieve(self, query_bundle: QueryBundle) -> List[NodeWithScore]:
    # Step 1: Retrieve from index
    nodes = self._retriever.retrieve(query_bundle)

    # Step 2: Apply postprocessors
    return self._apply_node_postprocessors(nodes, query_bundle=query_bundle)
```

### 3.5. `_apply_node_postprocessors` - Postprocessing Chain

**File**: `retriever_query_engine.py:130-137`

```python
def _apply_node_postprocessors(
    self, nodes: List[NodeWithScore], query_bundle: QueryBundle
) -> List[NodeWithScore]:
    for node_postprocessor in self._node_postprocessors:
        nodes = node_postprocessor.postprocess_nodes(
            nodes, query_bundle=query_bundle
        )
    return nodes
```

**Postprocessors are chained**:
```
nodes → Postprocessor1 → Postprocessor2 → ... → final_nodes
```

---

### 3.6. `synthesize` - Direct Synthesis Access

**File**: `retriever_query_engine.py:166-176`

```python
def synthesize(
    self,
    query_bundle: QueryBundle,
    nodes: List[NodeWithScore],
    additional_source_nodes: Optional[Sequence[NodeWithScore]] = None,
) -> RESPONSE_TYPE:
    return self._response_synthesizer.synthesize(
        query=query_bundle,
        nodes=nodes,
        additional_source_nodes=additional_source_nodes,
    )
```

**Use Case**: Khi muốn tách retrieval và synthesis
```python
# Custom retrieval
nodes = custom_retrieve(query)

# Use query engine's synthesizer
response = query_engine.synthesize(query_bundle, nodes)
```

---

### 3.7. `with_retriever` - Create New Engine with Different Retriever

**File**: `retriever_query_engine.py:158-164`

```python
def with_retriever(self, retriever: BaseRetriever) -> "RetrieverQueryEngine":
    return RetrieverQueryEngine(
        retriever=retriever,
        response_synthesizer=self._response_synthesizer,
        callback_manager=self.callback_manager,
        node_postprocessors=self._node_postprocessors,
    )
```

**Use Case**: Swap retriever while keeping other settings
```python
# Original engine
engine1 = index1.as_query_engine()

# Same config, different retriever
engine2 = engine1.with_retriever(index2.as_retriever())
```

---

## 4. Design Patterns

### 4.1. Composition Pattern

RetrieverQueryEngine composes:
- Retriever (retrieval strategy)
- ResponseSynthesizer (synthesis strategy)
- NodePostprocessors (filtering/reranking)

```python
query_engine = RetrieverQueryEngine(
    retriever=VectorIndexRetriever(...),
    response_synthesizer=TreeSummarizeResponseBuilder(...),
    node_postprocessors=[LLMRerank(...), SimilarityPostprocessor(...)],
)
```

### 4.2. Chain of Responsibility

Postprocessors form a chain:
```python
nodes = retriever.retrieve(query)
for processor in postprocessors:
    nodes = processor.postprocess_nodes(nodes, query)
```

### 4.3. Template Method Pattern

BaseQueryEngine defines template, RetrieverQueryEngine implements:
```python
# In BaseQueryEngine
def query(self, str_or_query_bundle) -> RESPONSE_TYPE:
    query_bundle = self._normalize_query(str_or_query_bundle)
    return self._query(query_bundle)  # Template method

# In RetrieverQueryEngine
def _query(self, query_bundle) -> RESPONSE_TYPE:
    # Specific implementation
    nodes = self.retrieve(query_bundle)
    return self.synthesize(query_bundle, nodes)
```

### 4.4. Factory Method Pattern

`from_args()` provides flexible construction:
```python
engine = RetrieverQueryEngine.from_args(
    retriever=retriever,
    response_mode=ResponseMode.REFINE,
    streaming=True,
)
```

---

## 5. Dependencies

### 5.1. Imports

```python
from llama_index.core.base.base_query_engine import BaseQueryEngine
from llama_index.core.base.base_retriever import BaseRetriever
from llama_index.core.callbacks.base import CallbackManager
from llama_index.core.llms.llm import LLM
from llama_index.core.postprocessor.types import BaseNodePostprocessor
from llama_index.core.response_synthesizers import BaseSynthesizer, get_response_synthesizer
from llama_index.core.schema import NodeWithScore, QueryBundle
from llama_index.core.settings import Settings
```

### 5.2. Component Interfaces

```python
# Retriever interface
class BaseRetriever:
    def retrieve(self, query_bundle: QueryBundle) -> List[NodeWithScore]:
        pass

# Synthesizer interface
class BaseSynthesizer:
    def synthesize(self, query: QueryBundle, nodes: List[NodeWithScore]) -> Response:
        pass

# Postprocessor interface
class BaseNodePostprocessor:
    def postprocess_nodes(self, nodes: List[NodeWithScore], query_bundle: QueryBundle) -> List[NodeWithScore]:
        pass
```

---

## 6. Usage Examples

### 6.1. Basic Usage (via Index)

```python
from llama_index.core import VectorStoreIndex

index = VectorStoreIndex.from_documents(documents)
query_engine = index.as_query_engine()

response = query_engine.query("What is the main topic?")
```

### 6.2. Custom Configuration

```python
query_engine = index.as_query_engine(
    similarity_top_k=10,
    response_mode="tree_summarize",
    streaming=True,
)
```

### 6.3. With Postprocessors

```python
from llama_index.core.postprocessor import SimilarityPostprocessor, LLMRerank

query_engine = index.as_query_engine(
    node_postprocessors=[
        SimilarityPostprocessor(similarity_cutoff=0.7),
        LLMRerank(choice_batch_size=5, top_n=3),
    ]
)
```

### 6.4. Direct Construction

```python
from llama_index.core.query_engine import RetrieverQueryEngine
from llama_index.core.response_synthesizers import get_response_synthesizer

# Custom retriever
retriever = index.as_retriever(similarity_top_k=10)

# Custom synthesizer
synthesizer = get_response_synthesizer(
    response_mode="refine",
    streaming=True,
)

# Assemble
query_engine = RetrieverQueryEngine(
    retriever=retriever,
    response_synthesizer=synthesizer,
    node_postprocessors=[LLMRerank(top_n=3)],
)
```

### 6.5. Async Usage

```python
response = await query_engine.aquery("What is X?")
```

### 6.6. Streaming

```python
query_engine = index.as_query_engine(streaming=True)
response = query_engine.query("Explain this topic")

# Stream response
for text in response.response_gen:
    print(text, end="", flush=True)
```

---

## 7. Flowchart

```
┌─────────────────────────────────────────────────────────────────┐
│                         User Query                               │
│                    "What is the topic?"                         │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    RetrieverQueryEngine                          │
│                                                                  │
│  ┌───────────────────────────────────────────────────────────┐   │
│  │                   Callback Event Start                     │   │
│  │                    CBEventType.QUERY                       │   │
│  └───────────────────────────────────────────────────────────┘   │
│                              │                                    │
│                              ▼                                    │
│  ┌───────────────────────────────────────────────────────────┐   │
│  │                        Retriever                           │   │
│  │  ┌────────────────────────────────────────────────────┐    │   │
│  │  │  VectorIndexRetriever / KeywordRetriever / etc.    │    │   │
│  │  │                                                     │    │   │
│  │  │  1. Embed query (for vector retrieval)              │    │   │
│  │  │  2. Search index                                    │    │   │
│  │  │  3. Return top_k nodes with scores                  │    │   │
│  │  └────────────────────────────────────────────────────┘    │   │
│  └───────────────────────────────────────────────────────────┘   │
│                              │                                    │
│                    List[NodeWithScore]                           │
│                              │                                    │
│                              ▼                                    │
│  ┌───────────────────────────────────────────────────────────┐   │
│  │                   Node Postprocessors                      │   │
│  │  ┌──────────────────┐  ┌──────────────────┐                │   │
│  │  │ SimilarityCutoff │→│   LLMRerank      │→ ...           │   │
│  │  │ (filter < 0.7)   │  │   (top 3)       │                 │   │
│  │  └──────────────────┘  └──────────────────┘                │   │
│  └───────────────────────────────────────────────────────────┘   │
│                              │                                    │
│                    Filtered List[NodeWithScore]                  │
│                              │                                    │
│                              ▼                                    │
│  ┌───────────────────────────────────────────────────────────┐   │
│  │                  Response Synthesizer                      │   │
│  │  ┌────────────────────────────────────────────────────┐    │   │
│  │  │  ResponseMode: COMPACT / REFINE / TREE_SUMMARIZE   │    │   │
│  │  │                                                     │    │   │
│  │  │  1. Format prompt with query + context             │    │   │
│  │  │  2. Call LLM                                       │    │   │
│  │  │  3. Return Response                                │    │   │
│  │  └────────────────────────────────────────────────────┘    │   │
│  └───────────────────────────────────────────────────────────┘   │
│                              │                                    │
│  ┌───────────────────────────────────────────────────────────┐   │
│  │                   Callback Event End                       │   │
│  └───────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                          Response                                │
│  - response_text: str                                           │
│  - source_nodes: List[NodeWithScore]                            │
│  - metadata: dict                                               │
└─────────────────────────────────────────────────────────────────┘
```

---

## 8. Response Modes Comparison

| Mode | Strategy | LLM Calls | Best For |
|------|----------|-----------|----------|
| `COMPACT` | Stuff context + refine | 1-2 | Default, balanced |
| `REFINE` | Iterative refinement | N (per node) | High accuracy |
| `TREE_SUMMARIZE` | Hierarchical summary | log(N) | Many nodes |
| `SIMPLE_SUMMARIZE` | Single stuff | 1 | Few nodes |
| `ACCUMULATE` | Stuff all | 1 | Within context |
| `NO_TEXT` | Return nodes only | 0 | Custom synthesis |

---

## 9. Performance Tips

### 9.1. Retrieval Optimization
- Adjust `similarity_top_k` based on context window
- Use hybrid retrieval (vector + keyword)

### 9.2. Postprocessor Efficiency
- Order postprocessors: filters before rerankers
- Use `SimilarityPostprocessor` to reduce LLMRerank input

### 9.3. Synthesis Optimization
- Use `COMPACT` for most cases
- Use `TREE_SUMMARIZE` for many nodes
- Enable `streaming` for better UX

### 9.4. Async
- Use `aquery()` for concurrent queries
- Better throughput in web applications
