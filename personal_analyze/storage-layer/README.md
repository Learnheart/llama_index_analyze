# STORAGE LAYER

## Tổng quan

Storage Layer quản lý persistence và truy xuất dữ liệu trong LlamaIndex. Layer này cung cấp abstraction cho nhiều loại storage backends khác nhau.

**Location**: `llama-index-core/llama_index/core/storage/`, `vector_stores/`, `graph_stores/`

---

## CORE COMPONENTS

### 1. StorageContext
**File**: `storage/storage_context.py`

Orchestrator chính cho tất cả storage types. Đây là entry point cho mọi storage operations.

```python
from llama_index.core import StorageContext

# Default in-memory storage
storage_context = StorageContext.from_defaults()

# Persistent storage
storage_context = StorageContext.from_defaults(persist_dir="./storage")

# Custom storage
storage_context = StorageContext.from_defaults(
    docstore=MyDocStore(),
    vector_store=MyVectorStore(),
    graph_store=MyGraphStore()
)
```

**Properties**:
| Property | Type | Mô tả |
|----------|------|-------|
| `docstore` | `BaseDocumentStore` | Lưu trữ nodes/documents |
| `index_store` | `BaseIndexStore` | Lưu trữ index metadata |
| `vector_stores` | `Dict[str, BasePydanticVectorStore]` | Vector embeddings |
| `graph_store` | `GraphStore` | Knowledge graphs |
| `property_graph_store` | `PropertyGraphStore` | Property graphs |

**Chi tiết**: Xem file `storage_context.md`

---

### 2. Document Store
**Directory**: `storage/docstore/`

Lưu trữ nodes và documents.

| Component | File | Mô tả |
|-----------|------|-------|
| `BaseDocumentStore` | `storage/docstore/types.py` | Abstract interface |
| `SimpleDocumentStore` | `storage/docstore/simple_docstore.py` | In-memory dict-based |
| `KeyvalDocumentStore` | `storage/docstore/keyval_docstore.py` | KV-store backed |

**Key Methods**:
```python
# Add documents
docstore.add_documents(docs, allow_update=True)

# Get document
doc = docstore.get_document(doc_id)

# Delete document
docstore.delete_document(doc_id)

# Check existence
exists = docstore.document_exists(doc_id)
```

---

### 3. Vector Store
**Directory**: `vector_stores/`

Lưu trữ và truy vấn vector embeddings.

| Component | File | Mô tả |
|-----------|------|-------|
| `BasePydanticVectorStore` | `vector_stores/types.py` | Abstract interface |
| `SimpleVectorStore` | `vector_stores/simple.py` | In-memory numpy-based |
| `VectorStoreQuery` | `vector_stores/types.py` | Query specification |
| `VectorStoreQueryResult` | `vector_stores/types.py` | Query results |

**Query Modes**:
| Mode | Mô tả |
|------|-------|
| `DEFAULT` | Semantic similarity |
| `SPARSE` | Keyword/BM25 search |
| `HYBRID` | Semantic + sparse combined |
| `TEXT_SEARCH` | Full-text search |
| `MMR` | Maximum Marginal Relevance |

**Key Methods**:
```python
# Add nodes with embeddings
node_ids = vector_store.add(nodes)

# Query by embedding
result = vector_store.query(
    query_embedding=[0.1, 0.2, ...],
    similarity_top_k=10,
    mode=VectorStoreQueryMode.DEFAULT
)

# Delete
vector_store.delete(node_id)
```

**Chi tiết**: Xem file `vector_stores.md`

---

### 4. Index Store
**Directory**: `storage/index_store/`

Lưu trữ metadata của indices.

| Component | File | Mô tả |
|-----------|------|-------|
| `BaseIndexStore` | `storage/index_store/types.py` | Abstract interface |
| `SimpleIndexStore` | `storage/index_store/simple_index_store.py` | In-memory storage |
| `KeyvalIndexStore` | `storage/index_store/keyval_index_store.py` | KV-store backed |

**Key Methods**:
```python
# Add index struct
index_store.add_index_struct(index_struct)

# Get index struct
struct = index_store.get_index_struct(struct_id)

# List all
structs = index_store.index_structs()
```

---

### 5. Graph Store
**Directory**: `graph_stores/`

Lưu trữ knowledge graphs.

| Component | File | Mô tả |
|-----------|------|-------|
| `GraphStore` | `graph_stores/types.py` | Abstract interface (triplets) |
| `PropertyGraphStore` | `graph_stores/types.py` | Labeled property graphs |
| `SimpleGraphStore` | `graph_stores/simple.py` | In-memory triplet store |
| `SimplePropertyGraphStore` | `graph_stores/simple_labelled.py` | In-memory property graph |

**GraphStore Methods** (triplet-based):
```python
# Add triplet (subject, relation, object)
graph_store.upsert_triplet(subj="Apple", rel="is_a", obj="Company")

# Get relations
relations = graph_store.get_rel_map(subjs=["Apple"])

# Delete
graph_store.delete(subj="Apple", rel="is_a", obj="Company")
```

**PropertyGraphStore Methods** (labeled property graph):
```python
# Add node with properties
graph_store.upsert_nodes([
    EntityNode(name="Apple", label="Company", properties={"industry": "Tech"})
])

# Add relation
graph_store.upsert_relations([
    Relation(source="Apple", target="iPhone", label="PRODUCES")
])

# Query with Cypher
result = graph_store.structured_query("MATCH (n:Company) RETURN n")
```

---

### 6. Chat Store
**Directory**: `storage/chat_store/`

Lưu trữ chat history.

| Component | File | Mô tả |
|-----------|------|-------|
| `BaseChatStore` | `storage/chat_store/base.py` | Abstract interface |
| `SimpleChatStore` | `storage/chat_store/simple_chat_store.py` | In-memory storage |

**Key Methods**:
```python
# Add messages
chat_store.add_message(key="session_1", message=ChatMessage(...))

# Get messages
messages = chat_store.get_messages(key="session_1")

# Delete
chat_store.delete_messages(key="session_1")
```

---

### 7. KV Store (Key-Value Store)
**Directory**: `storage/kvstore/`

Low-level key-value storage abstraction.

| Component | File | Mô tả |
|-----------|------|-------|
| `BaseKVStore` | `storage/kvstore/types.py` | Abstract interface |
| `SimpleKVStore` | `storage/kvstore/simple_kvstore.py` | In-memory dict |

---

## METADATA FILTERS

Hệ thống filter cho vector store queries.

### MetadataFilter
```python
from llama_index.core.vector_stores import (
    MetadataFilter,
    MetadataFilters,
    FilterOperator,
    FilterCondition
)

# Single filter
filter = MetadataFilter(
    key="author",
    value="John",
    operator=FilterOperator.EQ
)

# Combined filters
filters = MetadataFilters(
    filters=[
        MetadataFilter(key="author", value="John"),
        MetadataFilter(key="year", value=2023, operator=FilterOperator.GTE)
    ],
    condition=FilterCondition.AND
)
```

### Filter Operators
| Operator | Mô tả |
|----------|-------|
| `EQ` | Equal |
| `NE` | Not equal |
| `GT`, `LT` | Greater than, Less than |
| `GTE`, `LTE` | Greater/Less than or equal |
| `IN`, `NIN` | In list, Not in list |
| `CONTAINS` | Contains substring |
| `TEXT_MATCH` | Full-text match |
| `IS_EMPTY` | Field is empty |

---

## PERSISTENCE

### Save to Disk
```python
# Method 1: Via StorageContext
storage_context = StorageContext.from_defaults()
index = VectorStoreIndex.from_documents(docs, storage_context=storage_context)
storage_context.persist(persist_dir="./storage")

# Method 2: Via Index
index.storage_context.persist(persist_dir="./storage")
```

### Load from Disk
```python
from llama_index.core import load_index_from_storage

# Load storage
storage_context = StorageContext.from_defaults(persist_dir="./storage")

# Load index
index = load_index_from_storage(storage_context)
```

### Persisted Files
```
./storage/
├── docstore.json       # Document/node storage
├── index_store.json    # Index metadata
├── vector_store.json   # Vector embeddings
├── graph_store.json    # Knowledge graph (if used)
└── image__vector_store.json  # Image embeddings (if used)
```

---

## EXTERNAL INTEGRATIONS

Storage layer được mở rộng thông qua integration packages:

### Vector Stores
```python
# Pinecone
from llama_index.vector_stores.pinecone import PineconeVectorStore
vector_store = PineconeVectorStore(pinecone_index=pinecone_index)

# Chroma
from llama_index.vector_stores.chroma import ChromaVectorStore
vector_store = ChromaVectorStore(chroma_collection=collection)

# Qdrant
from llama_index.vector_stores.qdrant import QdrantVectorStore
vector_store = QdrantVectorStore(client=client, collection_name="my_collection")
```

### Graph Stores
```python
# Neo4j
from llama_index.graph_stores.neo4j import Neo4jPropertyGraphStore
graph_store = Neo4jPropertyGraphStore(
    username="neo4j",
    password="password",
    url="bolt://localhost:7687"
)
```

---

## DESIGN PATTERNS

### 1. Facade Pattern
`StorageContext` acts as facade cho multiple stores:
```python
# Single entry point
storage = StorageContext.from_defaults()

# Access individual stores
storage.docstore
storage.vector_stores["default"]
storage.graph_store
```

### 2. Factory Pattern
```python
StorageContext.from_defaults(
    persist_dir="./storage",  # Load from disk
    docstore=MyDocStore(),    # Or custom stores
)
```

### 3. Registry Pattern
Vector stores và index stores sử dụng registry cho serialization:
```python
# Type information preserved for deserialization
struct.type = IndexStructType.VECTOR_STORE
```

---

## COMPONENT RELATIONSHIPS

```
┌─────────────────────────────────────────────────────────────────┐
│                       StorageContext                             │
│  ┌───────────────────────────────────────────────────────────┐   │
│  │                    Facade / Orchestrator                   │   │
│  └───────────────────────────────────────────────────────────┘   │
│         │              │              │              │           │
│         ▼              ▼              ▼              ▼           │
│  ┌───────────┐  ┌───────────┐  ┌───────────┐  ┌───────────┐     │
│  │ DocStore  │  │IndexStore │  │VectorStore│  │GraphStore │     │
│  └───────────┘  └───────────┘  └───────────┘  └───────────┘     │
│         │              │              │              │           │
│         ▼              ▼              ▼              ▼           │
│  ┌───────────┐  ┌───────────┐  ┌───────────┐  ┌───────────┐     │
│  │  KVStore  │  │  KVStore  │  │   Numpy   │  │ In-memory │     │
│  │(backend)  │  │(backend)  │  │ /External │  │ /External │     │
│  └───────────┘  └───────────┘  └───────────┘  └───────────┘     │
└─────────────────────────────────────────────────────────────────┘
```

---

## FILES TRONG FOLDER NÀY

| File | Mô tả |
|------|-------|
| `README.md` | Tài liệu này |
| `storage_context.md` | Phân tích chi tiết StorageContext |
| `vector_stores.md` | Phân tích Vector Store types |
| `document_store.md` | Phân tích Document Store |
| `graph_stores.md` | Phân tích Graph Store types |
