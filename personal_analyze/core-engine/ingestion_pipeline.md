# IngestionPipeline - Phân Tích Chi Tiết

## Tổng quan

`IngestionPipeline` là component chịu trách nhiệm xử lý documents thành nodes với embeddings. Pipeline này hỗ trợ caching, de-duplication, parallel processing, và tích hợp với vector stores.

**File**: `llama-index-core/llama_index/core/ingestion/pipeline.py`
**Lines**: ~775 lines

---

## 1. Sequence Diagram

### 1.1. Basic Pipeline Flow

```mermaid
sequenceDiagram
    participant User
    participant IngestionPipeline
    participant DocStore
    participant Transformations
    participant Cache
    participant VectorStore

    User->>IngestionPipeline: run(documents)
    activate IngestionPipeline

    IngestionPipeline->>IngestionPipeline: _prepare_inputs(documents)

    alt Has DocStore + VectorStore
        IngestionPipeline->>DocStore: Check duplicates/upserts
        DocStore-->>IngestionPipeline: nodes_to_run
    end

    loop For each transformation
        alt Cache enabled
            IngestionPipeline->>Cache: get(hash)
            alt Cache hit
                Cache-->>IngestionPipeline: cached_nodes
            else Cache miss
                IngestionPipeline->>Transformations: transform(nodes)
                Transformations-->>IngestionPipeline: transformed_nodes
                IngestionPipeline->>Cache: put(hash, nodes)
            end
        else Cache disabled
            IngestionPipeline->>Transformations: transform(nodes)
            Transformations-->>IngestionPipeline: transformed_nodes
        end
    end

    alt Has VectorStore
        IngestionPipeline->>VectorStore: add(nodes_with_embeddings)
    end

    alt Has DocStore
        IngestionPipeline->>DocStore: update(nodes)
    end

    IngestionPipeline-->>User: nodes
    deactivate IngestionPipeline
```

### 1.2. De-duplication Flow (UPSERTS strategy)

```mermaid
sequenceDiagram
    participant Pipeline
    participant DocStore
    participant VectorStore

    Pipeline->>DocStore: get_document_hash(ref_doc_id)

    alt Document not exists
        Note over Pipeline: Add to deduped_nodes
    else Hash changed
        Pipeline->>DocStore: delete_ref_doc(ref_doc_id)
        Pipeline->>VectorStore: delete(ref_doc_id)
        Note over Pipeline: Add to deduped_nodes
    else Hash unchanged
        Note over Pipeline: Skip (already indexed)
    end
```

---

## 2. Class Structure

```python
class IngestionPipeline(BaseModel):
    """An ingestion pipeline that can be applied to data."""

    model_config = ConfigDict(arbitrary_types_allowed=True)

    # Configuration
    name: str = Field(default=DEFAULT_PIPELINE_NAME)
    project_name: str = Field(default=DEFAULT_PROJECT_NAME)

    # Core components
    transformations: List[TransformComponent]
    documents: Optional[Sequence[Document]]
    readers: Optional[List[ReaderConfig]]

    # Storage
    vector_store: Optional[BasePydanticVectorStore]
    docstore: Optional[BaseDocumentStore]
    cache: IngestionCache

    # Behavior
    docstore_strategy: DocstoreStrategy = DocstoreStrategy.UPSERTS
    disable_cache: bool = False
```

---

## 3. DocstoreStrategy Enum

**File**: `pipeline.py:171-188`

```python
class DocstoreStrategy(str, Enum):
    """Document de-duplication strategies."""

    UPSERTS = "upserts"
    # Check if document exists by ID. If not, or if hash changed, update.

    DUPLICATES_ONLY = "duplicates_only"
    # Only check if hash exists. Skip if already processed.

    UPSERTS_AND_DELETE = "upserts_and_delete"
    # Like UPSERTS but also delete documents no longer in input.
```

### Strategy Comparison

| Strategy | Check ID | Check Hash | Delete Missing | Use Case |
|----------|----------|------------|----------------|----------|
| UPSERTS | ✓ | ✓ | ✗ | Incremental updates |
| DUPLICATES_ONLY | ✗ | ✓ | ✗ | Append-only |
| UPSERTS_AND_DELETE | ✓ | ✓ | ✓ | Full sync |

---

## 4. Core Methods Analysis

### 4.1. `__init__` - Constructor

**File**: `pipeline.py:274-301`

```python
def __init__(
    self,
    name: str = DEFAULT_PIPELINE_NAME,
    project_name: str = DEFAULT_PROJECT_NAME,
    transformations: Optional[List[TransformComponent]] = None,
    readers: Optional[List[ReaderConfig]] = None,
    documents: Optional[Sequence[Document]] = None,
    vector_store: Optional[BasePydanticVectorStore] = None,
    cache: Optional[IngestionCache] = None,
    docstore: Optional[BaseDocumentStore] = None,
    docstore_strategy: DocstoreStrategy = DocstoreStrategy.UPSERTS,
    disable_cache: bool = False,
) -> None:
    if transformations is None:
        transformations = self._get_default_transformations()
    # ... initialize
```

**Default Transformations**:
```python
def _get_default_transformations(self) -> List[TransformComponent]:
    return [
        SentenceSplitter(),      # Text splitting
        Settings.embed_model,    # Embedding generation
    ]
```

---

### 4.2. `run` - Main Pipeline Execution

**File**: `pipeline.py:464-572`

```python
@dispatcher.span
def run(
    self,
    show_progress: bool = False,
    documents: Optional[List[Document]] = None,
    nodes: Optional[Sequence[BaseNode]] = None,
    cache_collection: Optional[str] = None,
    in_place: bool = True,
    store_doc_text: bool = True,
    num_workers: Optional[int] = None,
    **kwargs: Any,
) -> Sequence[BaseNode]:
```

**Execution Steps**:

#### Step 1: Prepare Inputs
```python
input_nodes = self._prepare_inputs(documents, nodes)
```

#### Step 2: Handle De-duplication
```python
if self.docstore is not None and self.vector_store is not None:
    if self.docstore_strategy in (DocstoreStrategy.UPSERTS, DocstoreStrategy.UPSERTS_AND_DELETE):
        nodes_to_run = self._handle_upserts(input_nodes)
    elif self.docstore_strategy == DocstoreStrategy.DUPLICATES_ONLY:
        nodes_to_run = self._handle_duplicates(input_nodes)
```

#### Step 3: Run Transformations (with optional parallelism)
```python
if num_workers and num_workers > 1:
    # Parallel processing with multiprocessing
    with multiprocessing.get_context("spawn").Pool(num_workers) as p:
        node_batches = self._node_batcher(num_batches=num_workers, nodes=nodes_to_run)
        nodes_parallel = p.starmap(
            run_transformations,
            zip(node_batches, repeat(self.transformations), ...)
        )
        nodes = reduce(lambda x, y: x + y, nodes_parallel, [])
else:
    # Sequential processing
    nodes = run_transformations(
        nodes_to_run,
        self.transformations,
        cache=self.cache if not self.disable_cache else None,
        ...
    )
```

#### Step 4: Add to Vector Store
```python
if self.vector_store is not None:
    nodes_with_embeddings = [n for n in nodes if n.embedding is not None]
    if nodes_with_embeddings:
        self.vector_store.add(nodes_with_embeddings)
```

#### Step 5: Update DocStore
```python
if self.docstore is not None:
    self._update_docstore(nodes_to_run, store_doc_text=store_doc_text)
```

---

### 4.3. `run_transformations` - Core Transformation Logic

**File**: `pipeline.py:69-103`

```python
def run_transformations(
    nodes: Sequence[BaseNode],
    transformations: Sequence[TransformComponent],
    in_place: bool = True,
    cache: Optional[IngestionCache] = None,
    cache_collection: Optional[str] = None,
    **kwargs: Any,
) -> Sequence[BaseNode]:
    """Run a series of transformations on a set of nodes."""
    if not in_place:
        nodes = list(nodes)

    for transform in transformations:
        if cache is not None:
            # Generate cache key from nodes + transformation config
            hash = get_transformation_hash(nodes, transform)
            cached_nodes = cache.get(hash, collection=cache_collection)

            if cached_nodes is not None:
                nodes = cached_nodes  # Cache hit
            else:
                nodes = transform(nodes, **kwargs)  # Transform
                cache.put(hash, nodes, collection=cache_collection)  # Cache result
        else:
            nodes = transform(nodes, **kwargs)

    return nodes
```

**Cache Key Generation**:
```python
def get_transformation_hash(nodes, transformation) -> str:
    # Combine node content + transformation config
    nodes_str = "".join([
        str(node.get_content(metadata_mode=MetadataMode.ALL))
        for node in nodes
    ])
    transformation_dict = transformation.to_dict()
    transform_string = remove_unstable_values(str(transformation_dict))

    return sha256((nodes_str + transform_string).encode("utf-8")).hexdigest()
```

---

### 4.4. `_handle_upserts` - Upsert Strategy

**File**: `pipeline.py:398-436`

```python
def _handle_upserts(
    self,
    nodes: Sequence[BaseNode],
) -> Sequence[BaseNode]:
    """Handle docstore upserts by checking hashes and ids."""
    doc_ids_from_nodes = set()
    deduped_nodes_to_run = {}

    for node in nodes:
        ref_doc_id = node.ref_doc_id if node.ref_doc_id else node.id_
        doc_ids_from_nodes.add(ref_doc_id)

        existing_hash = self.docstore.get_document_hash(ref_doc_id)

        if not existing_hash:
            # Document doesn't exist → add it
            deduped_nodes_to_run[ref_doc_id] = node

        elif existing_hash != node.hash:
            # Hash changed → delete old and add new
            self.docstore.delete_ref_doc(ref_doc_id, raise_error=False)
            if self.vector_store is not None:
                self.vector_store.delete(ref_doc_id)
            deduped_nodes_to_run[ref_doc_id] = node

        # else: unchanged → skip

    # Handle UPSERTS_AND_DELETE strategy
    if self.docstore_strategy == DocstoreStrategy.UPSERTS_AND_DELETE:
        existing_doc_ids = set(self.docstore.get_all_document_hashes().values())
        doc_ids_to_delete = existing_doc_ids - doc_ids_from_nodes

        for ref_doc_id in doc_ids_to_delete:
            self.docstore.delete_document(ref_doc_id)
            if self.vector_store is not None:
                self.vector_store.delete(ref_doc_id)

    return list(deduped_nodes_to_run.values())
```

---

### 4.5. `_handle_duplicates` - Duplicates Strategy

**File**: `pipeline.py:380-396`

```python
def _handle_duplicates(
    self,
    nodes: Sequence[BaseNode],
) -> Sequence[BaseNode]:
    """Handle docstore duplicates by checking all hashes."""
    existing_hashes = self.docstore.get_all_document_hashes()
    current_hashes = []
    nodes_to_run = []

    for node in nodes:
        # Skip if hash already exists
        if node.hash not in existing_hashes and node.hash not in current_hashes:
            self.docstore.set_document_hash(node.id_, node.hash)
            nodes_to_run.append(node)
            current_hashes.append(node.hash)

    return nodes_to_run
```

---

### 4.6. `persist` / `load` - Persistence

**File**: `pipeline.py:303-350`

```python
def persist(
    self,
    persist_dir: str = "./pipeline_storage",
    fs: Optional[AbstractFileSystem] = None,
    cache_name: str = DEFAULT_CACHE_NAME,
    docstore_name: str = DOCSTORE_FNAME,
) -> None:
    """Persist the pipeline to disk."""
    self.cache.persist(cache_path, fs=fs)
    if self.docstore is not None:
        self.docstore.persist(docstore_path, fs=fs)

def load(
    self,
    persist_dir: str = "./pipeline_storage",
    ...
) -> None:
    """Load the pipeline from disk."""
    self.cache = IngestionCache.from_persist_path(cache_path, fs=fs)
    if os.path.exists(persist_docstore_path):
        self.docstore = SimpleDocumentStore.from_persist_path(docstore_path, fs=fs)
```

---

## 5. Design Patterns

### 5.1. Pipeline Pattern

Transformations được chained sequentially:

```python
# Pipeline pattern
nodes → Transform1 → Transform2 → ... → TransformN → final_nodes
```

### 5.2. Strategy Pattern

DocstoreStrategy defines different de-duplication behaviors:

```python
pipeline = IngestionPipeline(
    docstore_strategy=DocstoreStrategy.UPSERTS,  # or DUPLICATES_ONLY, UPSERTS_AND_DELETE
    ...
)
```

### 5.3. Decorator Pattern

`@dispatcher.span` decorates `run()` for instrumentation:

```python
@dispatcher.span
def run(self, ...):
    # Automatically traced
```

### 5.4. Caching Pattern

Cache key based on content + transformation config:

```python
hash = get_transformation_hash(nodes, transform)
cached = cache.get(hash)
if cached is None:
    result = transform(nodes)
    cache.put(hash, result)
```

---

## 6. Dependencies

### 6.1. Imports

```python
from llama_index.core.ingestion.cache import IngestionCache
from llama_index.core.node_parser import SentenceSplitter
from llama_index.core.schema import BaseNode, Document, TransformComponent
from llama_index.core.settings import Settings
from llama_index.core.storage.docstore import BaseDocumentStore, SimpleDocumentStore
from llama_index.core.vector_stores.types import BasePydanticVectorStore
```

### 6.2. TransformComponent Interface

```python
class TransformComponent:
    def __call__(self, nodes: Sequence[BaseNode], **kwargs) -> List[BaseNode]:
        """Transform nodes."""
        pass

    async def acall(self, nodes: Sequence[BaseNode], **kwargs) -> List[BaseNode]:
        """Async transform."""
        pass

    def to_dict(self) -> dict:
        """Serialize for caching."""
        pass
```

---

## 7. Usage Examples

### 7.1. Basic Pipeline

```python
from llama_index.core.ingestion import IngestionPipeline
from llama_index.core.node_parser import SentenceSplitter
from llama_index.embeddings.openai import OpenAIEmbedding

pipeline = IngestionPipeline(
    transformations=[
        SentenceSplitter(chunk_size=512, chunk_overlap=20),
        OpenAIEmbedding(),
    ],
)

nodes = pipeline.run(documents=documents)
```

### 7.2. With Vector Store

```python
from llama_index.vector_stores.pinecone import PineconeVectorStore

pipeline = IngestionPipeline(
    transformations=[
        SentenceSplitter(chunk_size=512),
        OpenAIEmbedding(),
    ],
    vector_store=PineconeVectorStore(pinecone_index=index),
)

# Nodes automatically added to Pinecone
nodes = pipeline.run(documents=documents)
```

### 7.3. With De-duplication

```python
from llama_index.core.storage.docstore import SimpleDocumentStore
from llama_index.core.ingestion import DocstoreStrategy

pipeline = IngestionPipeline(
    transformations=[SentenceSplitter(), OpenAIEmbedding()],
    vector_store=vector_store,
    docstore=SimpleDocumentStore(),
    docstore_strategy=DocstoreStrategy.UPSERTS,
)

# First run - all documents processed
nodes1 = pipeline.run(documents=docs)

# Second run - only changed documents processed
nodes2 = pipeline.run(documents=docs)  # Skips unchanged
```

### 7.4. With Caching

```python
from llama_index.core.ingestion import IngestionCache

pipeline = IngestionPipeline(
    transformations=[SentenceSplitter(), OpenAIEmbedding()],
    cache=IngestionCache(),
)

# First run - transforms executed, results cached
nodes1 = pipeline.run(documents=docs)

# Second run - cache hit, no API calls
nodes2 = pipeline.run(documents=docs)  # Uses cached embeddings
```

### 7.5. Parallel Processing

```python
# Use 4 workers for parallel processing
nodes = pipeline.run(
    documents=documents,
    num_workers=4,
    show_progress=True,
)
```

### 7.6. Persistence

```python
# Save pipeline state
pipeline.persist(persist_dir="./pipeline_cache")

# Later: reload
pipeline.load(persist_dir="./pipeline_cache")
```

---

## 8. Flowchart

```
┌─────────────────────────────────────────────────────────────────┐
│                    IngestionPipeline.run()                       │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                     Prepare Inputs                               │
│  - documents parameter                                           │
│  - nodes parameter                                               │
│  - self.documents                                                │
│  - self.readers                                                  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
              ┌───────────────────────────────┐
              │   DocStore + VectorStore?     │
              └───────────────────────────────┘
                    │Yes              │No
                    ▼                 ▼
┌─────────────────────────┐   ┌─────────────────────────┐
│   De-duplication        │   │   Use all input nodes   │
│  - UPSERTS              │   │                         │
│  - DUPLICATES_ONLY      │   │                         │
│  - UPSERTS_AND_DELETE   │   │                         │
└─────────────────────────┘   └─────────────────────────┘
                    │                 │
                    └────────┬────────┘
                             ▼
              ┌───────────────────────────────┐
              │      num_workers > 1?         │
              └───────────────────────────────┘
                    │Yes              │No
                    ▼                 ▼
┌─────────────────────────┐   ┌─────────────────────────┐
│   Parallel Processing   │   │  Sequential Processing  │
│   multiprocessing.Pool  │   │  run_transformations()  │
└─────────────────────────┘   └─────────────────────────┘
                    │                 │
                    └────────┬────────┘
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                   For each Transformation                        │
│  ┌───────────────────────────────────────────────────────────┐   │
│  │   Cache enabled?                                          │   │
│  │   ├─ Yes: Check cache                                     │   │
│  │   │       ├─ Hit: Use cached nodes                        │   │
│  │   │       └─ Miss: Transform + cache result               │   │
│  │   └─ No: Transform directly                               │   │
│  └───────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
              ┌───────────────────────────────┐
              │       VectorStore set?        │
              └───────────────────────────────┘
                    │Yes              │No
                    ▼                 │
┌─────────────────────────┐          │
│   Add to VectorStore    │          │
│   (nodes with embeddings│          │
└─────────────────────────┘          │
                    │                 │
                    └────────┬────────┘
                             ▼
              ┌───────────────────────────────┐
              │        DocStore set?          │
              └───────────────────────────────┘
                    │Yes              │No
                    ▼                 │
┌─────────────────────────┐          │
│   Update DocStore       │          │
│   (store hashes/text)   │          │
└─────────────────────────┘          │
                    │                 │
                    └────────┬────────┘
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Return nodes                                │
└─────────────────────────────────────────────────────────────────┘
```

---

## 9. Performance Tips

### 9.1. Caching
- Enable caching để tránh re-embedding unchanged content
- Cache key based on content hash → deterministic

### 9.2. Parallel Processing
- Use `num_workers` for CPU-bound transformations
- Không hiệu quả cho I/O-bound operations (embedding APIs)

### 9.3. De-duplication
- Use `DUPLICATES_ONLY` cho append-only workflows
- Use `UPSERTS` cho incremental updates
- Use `UPSERTS_AND_DELETE` cho full sync

### 9.4. Batch Processing
- Pipeline tự động batch nodes cho embedding
- Controlled by embedding model's `batch_size`
