# VectorStoreIndex - Phân Tích Chi Tiết

## Tổng quan

`VectorStoreIndex` là index type phổ biến nhất trong LlamaIndex, sử dụng vector embeddings để thực hiện semantic search. Đây là thành phần cốt lõi cho hầu hết các RAG applications.

**File**: `llama-index-core/llama_index/core/indices/vector_store/base.py`
**Lines**: ~490 lines

---

## 1. Sequence Diagram

### 1.1. Document Indexing Flow

```mermaid
sequenceDiagram
    participant User
    participant VectorStoreIndex
    participant EmbedModel
    participant VectorStore
    participant DocStore
    participant IndexStore

    User->>VectorStoreIndex: from_documents(documents)
    activate VectorStoreIndex

    Note over VectorStoreIndex: Filter empty nodes
    VectorStoreIndex->>VectorStoreIndex: build_index_from_nodes(nodes)

    loop For each batch
        VectorStoreIndex->>EmbedModel: embed_nodes(nodes_batch)
        EmbedModel-->>VectorStoreIndex: embeddings

        VectorStoreIndex->>VectorStoreIndex: Attach embeddings to nodes
        VectorStoreIndex->>VectorStore: add(nodes_with_embeddings)
        VectorStore-->>VectorStoreIndex: new_ids

        alt Vector store doesn't store text
            VectorStoreIndex->>DocStore: add_documents(nodes)
            VectorStoreIndex->>VectorStoreIndex: index_struct.add_node()
        end
    end

    VectorStoreIndex->>IndexStore: add_index_struct()
    VectorStoreIndex-->>User: index
    deactivate VectorStoreIndex
```

### 1.2. Query Flow

```mermaid
sequenceDiagram
    participant User
    participant VectorStoreIndex
    participant VectorIndexRetriever
    participant VectorStore
    participant EmbedModel
    participant QueryEngine

    User->>VectorStoreIndex: as_query_engine()
    VectorStoreIndex->>VectorIndexRetriever: create retriever
    VectorStoreIndex-->>User: QueryEngine

    User->>QueryEngine: query("What is X?")
    QueryEngine->>VectorIndexRetriever: retrieve(query)

    VectorIndexRetriever->>EmbedModel: get_query_embedding(query)
    EmbedModel-->>VectorIndexRetriever: query_embedding

    VectorIndexRetriever->>VectorStore: query(query_embedding, top_k)
    VectorStore-->>VectorIndexRetriever: VectorStoreQueryResult

    VectorIndexRetriever-->>QueryEngine: List[NodeWithScore]
    QueryEngine->>QueryEngine: synthesize response
    QueryEngine-->>User: Response
```

---

## 2. Class Structure

```python
class VectorStoreIndex(BaseIndex[IndexDict]):
    """
    Vector Store Index.

    Kế thừa từ BaseIndex với IndexDict là index structure type.
    """

    index_struct_cls = IndexDict  # Data structure để lưu node mappings
```

### 2.1. Key Attributes

| Attribute | Type | Mô tả |
|-----------|------|-------|
| `_use_async` | `bool` | Sử dụng async operations |
| `_store_nodes_override` | `bool` | Force store nodes trong docstore |
| `_embed_model` | `BaseEmbedding` | Embedding model |
| `_insert_batch_size` | `int` | Batch size cho insert (default: 2048) |
| `_vector_store` | `BasePydanticVectorStore` | Vector store backend |
| `_docstore` | `BaseDocumentStore` | Document store |
| `_index_struct` | `IndexDict` | Index structure |

---

## 3. Core Methods Analysis

### 3.1. `__init__` - Constructor

**File**: `base.py:50-84`

```python
def __init__(
    self,
    nodes: Optional[Sequence[BaseNode]] = None,
    use_async: bool = False,
    store_nodes_override: bool = False,
    embed_model: Optional[EmbedType] = None,
    insert_batch_size: int = 2048,
    objects: Optional[Sequence[IndexNode]] = None,
    index_struct: Optional[IndexDict] = None,
    storage_context: Optional[StorageContext] = None,
    callback_manager: Optional[CallbackManager] = None,
    transformations: Optional[List[TransformComponent]] = None,
    show_progress: bool = False,
    **kwargs: Any,
) -> None:
```

**Giải thích**:
- `nodes`: Danh sách nodes đã được parse từ documents
- `embed_model`: Model để tạo embeddings (mặc định từ Settings)
- `storage_context`: Chứa vector_store, docstore, index_store
- `transformations`: Pipeline để transform documents → nodes

**Flow**:
1. Resolve embedding model từ Settings nếu không cung cấp
2. Call `super().__init__()` để trigger `_build_index_from_nodes()`
3. Index được build và lưu vào storage

---

### 3.2. `from_documents` (inherited from BaseIndex)

**Flow**:
1. Documents được transform thành nodes (via `transformations`)
2. Nodes được index via `_build_index_from_nodes()`

---

### 3.3. `_build_index_from_nodes` - Core Indexing Logic

**File**: `base.py:260-284`

```python
def _build_index_from_nodes(
    self,
    nodes: Sequence[BaseNode],
    **insert_kwargs: Any,
) -> IndexDict:
    """Build index from nodes."""
    index_struct = self.index_struct_cls()  # Create new IndexDict

    if self._use_async:
        tasks = [
            self._async_add_nodes_to_index(
                index_struct, nodes, show_progress=self._show_progress, **insert_kwargs
            )
        ]
        run_async_tasks(tasks)
    else:
        self._add_nodes_to_index(
            index_struct, nodes, show_progress=self._show_progress, **insert_kwargs
        )

    return index_struct
```

**Giải thích**:
- Tạo `IndexDict` mới để lưu node mappings
- Gọi `_add_nodes_to_index` (sync) hoặc `_async_add_nodes_to_index` (async)
- Return index structure

---

### 3.4. `_add_nodes_to_index` - Sync Adding

**File**: `base.py:219-258`

```python
def _add_nodes_to_index(
    self,
    index_struct: IndexDict,
    nodes: Sequence[BaseNode],
    show_progress: bool = False,
    **insert_kwargs: Any,
) -> None:
    """Add document to index."""
    if not nodes:
        return

    for nodes_batch in iter_batch(nodes, self._insert_batch_size):
        # Step 1: Embed nodes
        nodes_batch = self._get_node_with_embedding(nodes_batch, show_progress)

        # Step 2: Add to vector store
        new_ids = self._vector_store.add(nodes_batch, **insert_kwargs)

        # Step 3: Handle docstore based on vector store capabilities
        if not self._vector_store.stores_text or self._store_nodes_override:
            # Vector store không lưu text → cần lưu vào docstore
            for node, new_id in zip(nodes_batch, new_ids):
                node_without_embedding = node.model_copy()
                node_without_embedding.embedding = None  # Tránh duplicate

                index_struct.add_node(node_without_embedding, text_id=new_id)
                self._docstore.add_documents([node_without_embedding], allow_update=True)
        else:
            # Vector store lưu text → chỉ cần lưu ImageNode và IndexNode
            for node, new_id in zip(nodes_batch, new_ids):
                if isinstance(node, (ImageNode, IndexNode)):
                    node_without_embedding = node.model_copy()
                    node_without_embedding.embedding = None

                    index_struct.add_node(node_without_embedding, text_id=new_id)
                    self._docstore.add_documents([node_without_embedding], allow_update=True)
```

**Key Points**:
1. **Batching**: Nodes được xử lý theo batch (`insert_batch_size=2048`)
2. **Embedding**: Gọi embed model để tạo vector embeddings
3. **Vector Store**: Add nodes với embeddings vào vector store
4. **Docstore Logic**:
   - Nếu vector store **không** lưu text → lưu nodes vào docstore
   - Nếu vector store lưu text → chỉ lưu ImageNode/IndexNode

---

### 3.5. `_get_node_with_embedding` - Embedding Generation

**File**: `base.py:126-148`

```python
def _get_node_with_embedding(
    self,
    nodes: Sequence[BaseNode],
    show_progress: bool = False,
) -> List[BaseNode]:
    """Get tuples of id, node, and embedding."""
    # Generate embeddings for all nodes
    id_to_embed_map = embed_nodes(
        nodes, self._embed_model, show_progress=show_progress
    )

    # Attach embeddings to nodes
    results = []
    for node in nodes:
        embedding = id_to_embed_map[node.node_id]
        result = node.model_copy()
        result.embedding = embedding
        results.append(result)

    return results
```

**Flow**:
1. Gọi `embed_nodes()` utility để batch embed tất cả nodes
2. Attach embedding vào mỗi node (via `model_copy()` để không mutate original)
3. Return nodes với embeddings

---

### 3.6. `as_retriever` - Create Retriever

**File**: `base.py:112-124`

```python
def as_retriever(self, **kwargs: Any) -> BaseRetriever:
    from llama_index.core.indices.vector_store.retrievers import (
        VectorIndexRetriever,
    )

    return VectorIndexRetriever(
        self,
        node_ids=list(self.index_struct.nodes_dict.values()),
        callback_manager=self._callback_manager,
        object_map=self._object_map,
        **kwargs,
    )
```

**Parameters thường dùng**:
- `similarity_top_k`: Số nodes trả về (default: 2)
- `vector_store_query_mode`: Query mode (default, sparse, hybrid)
- `filters`: Metadata filters

---

### 3.7. `delete_nodes` / `delete_ref_doc` - Deletion

**File**: `base.py:385-432`

```python
def delete_nodes(
    self,
    node_ids: List[str],
    delete_from_docstore: bool = False,
    **delete_kwargs: Any,
) -> None:
    """Delete a list of nodes from the index."""
    # Step 1: Delete from vector store
    self._vector_store.delete_nodes(node_ids, **delete_kwargs)

    # Step 2: Delete from docstore if needed
    if (not self._vector_store.stores_text or self._store_nodes_override) and delete_from_docstore:
        for node_id in node_ids:
            self._index_struct.delete(node_id)
            self._docstore.delete_document(node_id, raise_error=False)

        self._storage_context.index_store.add_index_struct(self._index_struct)
```

---

## 4. Design Patterns

### 4.1. Template Method Pattern

`VectorStoreIndex` override `_build_index_from_nodes()` từ `BaseIndex`:

```python
# In BaseIndex
def build_index_from_nodes(self, nodes) -> IndexStruct:
    # Template method - delegates to subclass
    return self._build_index_from_nodes(nodes)

# In VectorStoreIndex
def _build_index_from_nodes(self, nodes) -> IndexDict:
    # Specific implementation for vector store
    ...
```

### 4.2. Factory Method Pattern

```python
# Factory method để tạo index từ vector store
@classmethod
def from_vector_store(
    cls,
    vector_store: BasePydanticVectorStore,
    embed_model: Optional[EmbedType] = None,
    **kwargs: Any,
) -> "VectorStoreIndex":
    ...
```

### 4.3. Strategy Pattern

Vector store là interchangeable:

```python
# SimpleVectorStore (in-memory)
index = VectorStoreIndex.from_documents(docs)

# Pinecone
storage = StorageContext.from_defaults(vector_store=PineconeVectorStore(...))
index = VectorStoreIndex.from_documents(docs, storage_context=storage)

# Chroma
storage = StorageContext.from_defaults(vector_store=ChromaVectorStore(...))
index = VectorStoreIndex.from_documents(docs, storage_context=storage)
```

---

## 5. Dependencies

### 5.1. Imports (được sử dụng)

```python
from llama_index.core.base.base_retriever import BaseRetriever
from llama_index.core.callbacks.base import CallbackManager
from llama_index.core.data_structs.data_structs import IndexDict
from llama_index.core.embeddings.utils import EmbedType, resolve_embed_model
from llama_index.core.indices.base import BaseIndex
from llama_index.core.indices.utils import async_embed_nodes, embed_nodes
from llama_index.core.schema import BaseNode, ImageNode, IndexNode, MetadataMode, TransformComponent
from llama_index.core.settings import Settings
from llama_index.core.storage.storage_context import StorageContext
from llama_index.core.vector_stores.types import BasePydanticVectorStore
```

### 5.2. Được sử dụng bởi

- `VectorIndexRetriever`: Retriever cho VectorStoreIndex
- `RetrieverQueryEngine`: Query engine mặc định
- Nhiều LlamaPacks và examples

---

## 6. Usage Examples

### 6.1. Basic Usage

```python
from llama_index.core import VectorStoreIndex, SimpleDirectoryReader

# Load documents
documents = SimpleDirectoryReader("./data").load_data()

# Create index
index = VectorStoreIndex.from_documents(documents)

# Query
query_engine = index.as_query_engine()
response = query_engine.query("What is the main topic?")
```

### 6.2. With Custom Settings

```python
from llama_index.core import VectorStoreIndex, Settings
from llama_index.embeddings.openai import OpenAIEmbedding

# Custom embedding model
Settings.embed_model = OpenAIEmbedding(model="text-embedding-3-small")

# Create index with custom settings
index = VectorStoreIndex.from_documents(
    documents,
    show_progress=True,
    insert_batch_size=1024,
)
```

### 6.3. With External Vector Store

```python
from llama_index.core import VectorStoreIndex, StorageContext
from llama_index.vector_stores.pinecone import PineconeVectorStore

# Setup Pinecone
vector_store = PineconeVectorStore(pinecone_index=pinecone_index)
storage_context = StorageContext.from_defaults(vector_store=vector_store)

# Create index
index = VectorStoreIndex.from_documents(
    documents,
    storage_context=storage_context
)
```

### 6.4. Incremental Updates

```python
# Add new documents
new_docs = SimpleDirectoryReader("./new_data").load_data()
for doc in new_docs:
    index.insert(doc)

# Delete documents
index.delete_ref_doc(ref_doc_id="doc_123", delete_from_docstore=True)
```

---

## 7. Performance Considerations

### 7.1. Batch Size
- Default `insert_batch_size=2048`
- Tăng nếu có nhiều RAM và muốn nhanh hơn
- Giảm nếu gặp memory issues

### 7.2. Async Operations
- Set `use_async=True` cho concurrent embedding calls
- Useful khi có nhiều nodes và embedding API có rate limit cao

### 7.3. Store Nodes Override
- `store_nodes_override=True`: Luôn lưu nodes vào docstore
- Useful khi cần access node text sau này (không chỉ embeddings)

---

## 8. Common Issues

### 8.1. Empty Content Nodes
```python
# VectorStoreIndex filters out empty nodes
content_nodes = [
    node for node in nodes
    if node.get_content(metadata_mode=MetadataMode.EMBED) != ""
]
```

### 8.2. Vector Store Compatibility
```python
# Some vector stores don't store text
if not self._vector_store.stores_text:
    # Nodes must be stored in docstore for retrieval
```

### 8.3. Duplicate Detection
- VectorStoreIndex không tự động handle duplicates
- Sử dụng `IngestionPipeline` với docstore để dedupe
