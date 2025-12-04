# INTEGRATION LAYER

## Tổng quan

Integration Layer chứa 558+ packages tích hợp LlamaIndex với các external services và platforms. Đây là ecosystem mở rộng cho phép kết nối với mọi LLM provider, embedding service, vector database, và data source.

**Location**: `llama-index-integrations/`

---

## CẤU TRÚC THƯC MỤC

```
llama-index-integrations/
├── llms/                    # 100+ LLM providers
├── embeddings/              # 70+ embedding providers
├── vector_stores/           # Vector database integrations
├── graph_stores/            # Graph database integrations
├── storage/                 # Storage backends
├── readers/                 # Data loaders
├── tools/                   # External tool integrations
├── callbacks/               # Monitoring/observability
├── agent/                   # Agent framework integrations
├── retrievers/              # Custom retriever implementations
├── postprocessor/           # Custom postprocessors
├── evaluation/              # Evaluation frameworks
├── indices/                 # Specialized index implementations
├── multi_modal_llms/        # Vision-capable LLMs
├── output_parsers/          # Output parsing
├── question_gen/            # Question generation
├── response_synthesizers/   # Custom synthesizers
├── node_parser/             # Custom node parsers
├── extractors/              # Information extraction
├── ingestion/               # Ingestion pipeline extensions
├── program/                 # Program extensions
├── instrumentation/         # Observability
├── chat_stores/             # Chat history storage
├── memory/                  # Memory extensions
├── selectors/               # Selection strategies
└── packs/                   # (Empty - packs in separate dir)
```

---

## CORE INTEGRATION CATEGORIES

### 1. LLM Providers
**Directory**: `llms/`
**Count**: 100+ providers

#### Popular LLM Integrations

| Provider | Package | Import |
|----------|---------|--------|
| OpenAI | `llama-index-llms-openai` | `from llama_index.llms.openai import OpenAI` |
| Anthropic | `llama-index-llms-anthropic` | `from llama_index.llms.anthropic import Anthropic` |
| Google Gemini | `llama-index-llms-gemini` | `from llama_index.llms.gemini import Gemini` |
| Azure OpenAI | `llama-index-llms-azure-openai` | `from llama_index.llms.azure_openai import AzureOpenAI` |
| Ollama | `llama-index-llms-ollama` | `from llama_index.llms.ollama import Ollama` |
| Hugging Face | `llama-index-llms-huggingface` | `from llama_index.llms.huggingface import HuggingFaceLLM` |
| Cohere | `llama-index-llms-cohere` | `from llama_index.llms.cohere import Cohere` |
| Mistral | `llama-index-llms-mistralai` | `from llama_index.llms.mistralai import MistralAI` |
| AWS Bedrock | `llama-index-llms-bedrock` | `from llama_index.llms.bedrock import Bedrock` |
| vLLM | `llama-index-llms-vllm` | `from llama_index.llms.vllm import Vllm` |

#### Usage Example
```python
from llama_index.llms.openai import OpenAI
from llama_index.llms.anthropic import Anthropic

# OpenAI
llm = OpenAI(model="gpt-4", temperature=0.1)
response = llm.complete("Hello, world!")

# Anthropic Claude
llm = Anthropic(model="claude-3-opus-20240229")
response = llm.chat([ChatMessage(role="user", content="Hello!")])
```

---

### 2. Embedding Providers
**Directory**: `embeddings/`
**Count**: 70+ providers

#### Popular Embedding Integrations

| Provider | Package | Import |
|----------|---------|--------|
| OpenAI | `llama-index-embeddings-openai` | `from llama_index.embeddings.openai import OpenAIEmbedding` |
| Cohere | `llama-index-embeddings-cohere` | `from llama_index.embeddings.cohere import CohereEmbedding` |
| Hugging Face | `llama-index-embeddings-huggingface` | `from llama_index.embeddings.huggingface import HuggingFaceEmbedding` |
| Google | `llama-index-embeddings-google` | `from llama_index.embeddings.google import GooglePaLMEmbedding` |
| Azure OpenAI | `llama-index-embeddings-azure-openai` | `from llama_index.embeddings.azure_openai import AzureOpenAIEmbedding` |
| Voyage | `llama-index-embeddings-voyageai` | `from llama_index.embeddings.voyageai import VoyageEmbedding` |
| Ollama | `llama-index-embeddings-ollama` | `from llama_index.embeddings.ollama import OllamaEmbedding` |
| FastEmbed | `llama-index-embeddings-fastembed` | `from llama_index.embeddings.fastembed import FastEmbedEmbedding` |

#### Usage Example
```python
from llama_index.embeddings.openai import OpenAIEmbedding
from llama_index.core import Settings

embed_model = OpenAIEmbedding(model="text-embedding-3-small")
Settings.embed_model = embed_model

# Or use directly
embedding = embed_model.get_text_embedding("Hello, world!")
```

---

### 3. Vector Stores
**Directory**: `vector_stores/`

#### Popular Vector Store Integrations

| Provider | Package | Features |
|----------|---------|----------|
| Pinecone | `llama-index-vector-stores-pinecone` | Managed, scalable |
| Chroma | `llama-index-vector-stores-chroma` | Open source, local |
| Qdrant | `llama-index-vector-stores-qdrant` | High performance |
| Weaviate | `llama-index-vector-stores-weaviate` | GraphQL API |
| Milvus | `llama-index-vector-stores-milvus` | Distributed |
| PostgreSQL/pgvector | `llama-index-vector-stores-postgres` | SQL compatible |
| Redis | `llama-index-vector-stores-redis` | In-memory |
| Elasticsearch | `llama-index-vector-stores-elasticsearch` | Full-text + vector |
| MongoDB Atlas | `llama-index-vector-stores-mongodb` | Document DB |
| Supabase | `llama-index-vector-stores-supabase` | PostgreSQL based |

#### Usage Example
```python
from llama_index.vector_stores.pinecone import PineconeVectorStore
from llama_index.core import VectorStoreIndex, StorageContext
import pinecone

# Initialize Pinecone
pinecone.init(api_key="xxx", environment="xxx")
pinecone_index = pinecone.Index("my-index")

# Create vector store
vector_store = PineconeVectorStore(pinecone_index=pinecone_index)
storage_context = StorageContext.from_defaults(vector_store=vector_store)

# Create index
index = VectorStoreIndex.from_documents(
    documents,
    storage_context=storage_context
)
```

---

### 4. Graph Stores
**Directory**: `graph_stores/`

| Provider | Package | Type |
|----------|---------|------|
| Neo4j | `llama-index-graph-stores-neo4j` | Property Graph |
| Nebula | `llama-index-graph-stores-nebula` | Distributed Graph |
| Kuzu | `llama-index-graph-stores-kuzu` | Embedded Graph |
| FalkorDB | `llama-index-graph-stores-falkordb` | Redis-based |

#### Usage Example
```python
from llama_index.graph_stores.neo4j import Neo4jPropertyGraphStore

graph_store = Neo4jPropertyGraphStore(
    username="neo4j",
    password="password",
    url="bolt://localhost:7687",
    database="neo4j"
)

# Use with PropertyGraphIndex
index = PropertyGraphIndex.from_documents(
    documents,
    property_graph_store=graph_store
)
```

---

### 5. Data Readers
**Directory**: `readers/`

#### Document Format Readers

| Reader | Package | Formats |
|--------|---------|---------|
| PDF | `llama-index-readers-file` | PDF files |
| DOCX | `llama-index-readers-file` | Word documents |
| HTML | `llama-index-readers-file` | HTML pages |
| Markdown | `llama-index-readers-file` | Markdown files |
| JSON | `llama-index-readers-json` | JSON files |
| CSV | `llama-index-readers-file` | CSV files |
| Images | `llama-index-readers-file` | Image files |

#### Data Source Readers

| Reader | Package | Source |
|--------|---------|--------|
| Web | `llama-index-readers-web` | Web pages |
| GitHub | `llama-index-readers-github` | GitHub repos |
| Notion | `llama-index-readers-notion` | Notion pages |
| Slack | `llama-index-readers-slack` | Slack channels |
| Discord | `llama-index-readers-discord` | Discord servers |
| Google Docs | `llama-index-readers-google` | Google Docs |
| Database | `llama-index-readers-database` | SQL databases |
| S3 | `llama-index-readers-s3` | AWS S3 |

#### Usage Example
```python
from llama_index.readers.web import SimpleWebPageReader
from llama_index.readers.github import GithubRepositoryReader

# Web reader
web_reader = SimpleWebPageReader()
documents = web_reader.load_data(urls=["https://example.com"])

# GitHub reader
github_reader = GithubRepositoryReader(
    github_token="xxx",
    owner="run-llama",
    repo="llama_index"
)
documents = github_reader.load_data(branch="main")
```

---

### 6. Tools
**Directory**: `tools/`

| Tool | Package | Description |
|------|---------|-------------|
| Tavily | `llama-index-tools-tavily-research` | Web search |
| Google Search | `llama-index-tools-google` | Google search |
| Wikipedia | `llama-index-tools-wikipedia` | Wikipedia lookup |
| Wolfram Alpha | `llama-index-tools-wolfram-alpha` | Math/computation |
| Zapier | `llama-index-tools-zapier` | Workflow automation |
| Bing Search | `llama-index-tools-bing-search` | Bing search |

---

### 7. Callbacks/Observability
**Directory**: `callbacks/`

| Provider | Package | Features |
|----------|---------|----------|
| LangSmith | `llama-index-callbacks-langsmith` | LangChain tracing |
| Weights & Biases | `llama-index-callbacks-wandb` | Experiment tracking |
| Arize Phoenix | `llama-index-callbacks-arize-phoenix` | LLM observability |
| OpenLLMetry | `llama-index-callbacks-openllmetry` | OpenTelemetry |
| Honeyhive | `llama-index-callbacks-honeyhive` | Evaluation |
| Uptrain | `llama-index-callbacks-uptrain` | LLM monitoring |

#### Usage Example
```python
from llama_index.callbacks.wandb import WandbCallbackHandler
from llama_index.core import Settings

wandb_callback = WandbCallbackHandler(
    run_args={"project": "llama-index"}
)
Settings.callback_manager.add_handler(wandb_callback)
```

---

## NAMING CONVENTION

### Package Naming
```
llama-index-[category]-[provider]
```

Examples:
- `llama-index-llms-openai`
- `llama-index-embeddings-cohere`
- `llama-index-vector-stores-pinecone`

### Import Pattern
```python
# Without 'core' for integrations
from llama_index.llms.openai import OpenAI
from llama_index.embeddings.openai import OpenAIEmbedding
from llama_index.vector_stores.pinecone import PineconeVectorStore

# With 'core' for core components
from llama_index.core import VectorStoreIndex
from llama_index.core.llms import LLM
```

---

## INSTALLATION

### Individual Packages
```bash
# Install specific integrations
pip install llama-index-llms-openai
pip install llama-index-embeddings-openai
pip install llama-index-vector-stores-pinecone
```

### Starter Bundle
```bash
# Install core + popular integrations
pip install llama-index
```

### Minimal Installation
```bash
# Install only core (no integrations)
pip install llama-index-core
```

---

## CREATING CUSTOM INTEGRATIONS

### LLM Integration Template
```python
from llama_index.core.llms import LLM, LLMMetadata
from llama_index.core.base.llms.types import ChatResponse, CompletionResponse

class MyCustomLLM(LLM):
    @property
    def metadata(self) -> LLMMetadata:
        return LLMMetadata(
            model_name="my-model",
            context_window=4096,
            num_output=256
        )

    def complete(self, prompt: str, **kwargs) -> CompletionResponse:
        # Your implementation
        return CompletionResponse(text="response")

    def chat(self, messages, **kwargs) -> ChatResponse:
        # Your implementation
        return ChatResponse(message=ChatMessage(role="assistant", content="response"))
```

### Embedding Integration Template
```python
from llama_index.core.embeddings import BaseEmbedding

class MyCustomEmbedding(BaseEmbedding):
    def _get_text_embedding(self, text: str) -> list[float]:
        # Your implementation
        return [0.1, 0.2, 0.3, ...]

    def _get_query_embedding(self, query: str) -> list[float]:
        return self._get_text_embedding(query)
```

### Vector Store Integration Template
```python
from llama_index.core.vector_stores import BasePydanticVectorStore

class MyVectorStore(BasePydanticVectorStore):
    def add(self, nodes, **kwargs) -> list[str]:
        # Add nodes to store
        return [node.node_id for node in nodes]

    def delete(self, ref_doc_id: str, **kwargs) -> None:
        # Delete by doc ID
        pass

    def query(self, query, **kwargs) -> VectorStoreQueryResult:
        # Query store
        return VectorStoreQueryResult(nodes=[], similarities=[], ids=[])
```

---

## INTEGRATION ARCHITECTURE

```
┌─────────────────────────────────────────────────────────────────┐
│                      LlamaIndex Core                             │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │     BaseLLM    │   BaseEmbedding   │  BasePydanticVectorStore│ │
│  └─────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
                              │
                    Implements / Extends
                              │
┌─────────────────────────────────────────────────────────────────┐
│                    Integration Layer                             │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │    LLMs    │   Embeddings   │  Vector Stores  │   Readers   │ │
│  │ ┌────────┐ │ ┌────────────┐ │ ┌─────────────┐ │ ┌─────────┐ │ │
│  │ │ OpenAI │ │ │ OpenAI     │ │ │ Pinecone    │ │ │ Web     │ │ │
│  │ │Anthropic│ │ │ Cohere     │ │ │ Chroma      │ │ │ GitHub  │ │ │
│  │ │ Gemini │ │ │ HuggingFace│ │ │ Qdrant      │ │ │ Notion  │ │ │
│  │ │  ...   │ │ │ ...        │ │ │ ...         │ │ │ ...     │ │ │
│  │ └────────┘ │ └────────────┘ │ └─────────────┘ │ └─────────┘ │ │
│  └─────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
                              │
                      Uses / Connects
                              │
┌─────────────────────────────────────────────────────────────────┐
│                    External Services                             │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │  OpenAI API  │  AWS Bedrock  │  Pinecone  │  Neo4j  │  ...  │ │
│  └─────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

---

## FILES TRONG FOLDER NÀY

| File | Mô tả |
|------|-------|
| `README.md` | Tài liệu này |
| `llm_providers.md` | Chi tiết các LLM integrations |
| `embedding_providers.md` | Chi tiết các Embedding integrations |
| `vector_stores.md` | Chi tiết các Vector Store integrations |
| `data_readers.md` | Chi tiết các Data Reader integrations |
