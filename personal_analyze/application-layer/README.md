# APPLICATION LAYER

## Tổng quan

Application Layer cung cấp CLI tools và pre-built solutions (LlamaPacks) cho các use cases phổ biến. Layer này giúp developers nhanh chóng bắt đầu với LlamaIndex.

**Location**: `llama-index-cli/`, `llama-index-packs/`, `llama-dev/`

---

## CORE COMPONENTS

### 1. LlamaIndex CLI
**Directory**: `llama-index-cli/`

Command-line interface cho các LlamaIndex operations phổ biến.

#### Installation
```bash
pip install llama-index-cli
# or
pip install llama-index  # includes CLI
```

#### Available Commands

| Command | Mô tả |
|---------|-------|
| `llamaindex-cli rag` | Quick RAG với documents |
| `llamaindex-cli download-llamapack` | Download LlamaPacks |
| `llamaindex-cli download-llamadataset` | Download datasets |
| `llamaindex-cli upgrade` | Upgrade code/notebooks |
| `llamaindex-cli new-package` | Create new integration package |

#### RAG Command
```bash
# Ask questions against local documents
llamaindex-cli rag --question "What is the main topic?" --files ./docs

# With specific model
llamaindex-cli rag \
    --question "Summarize this" \
    --files ./docs \
    --model gpt-4
```

#### Download Commands
```bash
# Download a LlamaPack
llamaindex-cli download-llamapack ReActAgentPack

# Download a dataset
llamaindex-cli download-llamadataset PaulGrahamEssayDataset
```

#### Upgrade Command
```bash
# Upgrade old LlamaIndex code to new API
llamaindex-cli upgrade ./my_project/

# Upgrade Jupyter notebooks
llamaindex-cli upgrade ./notebooks/ --notebook
```

---

### 2. LlamaPacks
**Directory**: `llama-index-packs/`

Pre-built, downloadable templates cho các use cases cụ thể.

#### What is a LlamaPack?

LlamaPack là một module chứa:
- Pre-configured LlamaIndex pipeline
- Ready-to-use code
- Best practices cho specific use case

#### Popular LlamaPacks

| Pack | Package | Use Case |
|------|---------|----------|
| **RAG** | `llama-index-packs-rag` | Basic RAG setup |
| **Agent Search** | `llama-index-packs-agent-search-retriever` | Agent with search |
| **Fusion Retriever** | `llama-index-packs-fusion-retriever` | Hybrid retrieval |
| **Auto-Merging** | `llama-index-packs-auto-merging-retriever` | Hierarchical nodes |
| **Sentence Window** | `llama-index-packs-sentence-window-retriever` | Context window |
| **Neo4j Query** | `llama-index-packs-neo4j-query-engine` | Graph database |
| **Multi-Tenancy** | `llama-index-packs-multi-tenancy-rag` | Multi-tenant RAG |
| **Resume Screener** | `llama-index-packs-resume-screener` | Resume analysis |
| **SEC Insights** | `llama-index-packs-sec-insights` | SEC filing analysis |
| **Chat with Gmail** | `llama-index-packs-gmail-openai-agent` | Gmail integration |

#### Using LlamaPacks

**Method 1: Download and Use**
```python
from llama_index.core.llama_pack import download_llama_pack

# Download pack
ReActAgentPack = download_llama_pack(
    "ReActAgentPack",
    "./react_agent_pack"
)

# Use pack
pack = ReActAgentPack(tools=[...], llm=llm)
response = pack.run("What is 2+2?")
```

**Method 2: Install as Package**
```bash
pip install llama-index-packs-rag
```

```python
from llama_index.packs.rag import RAGPack

pack = RAGPack(documents=documents)
response = pack.run("What is the main topic?")
```

#### LlamaPack Structure
```python
class MyPack(BaseLlamaPack):
    def __init__(self, documents, **kwargs):
        # Initialize components
        self.index = VectorStoreIndex.from_documents(documents)
        self.query_engine = self.index.as_query_engine()

    def get_modules(self) -> dict:
        """Return internal modules for customization"""
        return {
            "index": self.index,
            "query_engine": self.query_engine
        }

    def run(self, query: str) -> str:
        """Main entry point"""
        return self.query_engine.query(query)
```

---

### 3. LlamaDev CLI
**Directory**: `llama-dev/`

Development automation cho LlamaIndex monorepo.

#### Commands

| Command | Mô tả |
|---------|-------|
| `llama-dev info` | Package information |
| `llama-dev test` | Run tests (smart detection) |
| `llama-dev coverage` | Coverage analysis |
| `llama-dev run` | Run command across packages |

#### Usage
```bash
# Get package info
llama-dev info llama-index-llms-openai

# Run tests for changed packages only
llama-dev test --changed

# Run command across all packages
llama-dev run "ruff check ."
```

---

### 4. LlamaDatasets
**Directory**: `llama-datasets/`

Curated datasets cho evaluation và benchmarking.

#### Available Datasets

| Dataset | Description |
|---------|-------------|
| `paul_graham_essay` | Paul Graham's essays |
| `mini_covidqa` | COVID-19 Q&A |
| `mini_esg_bench` | ESG benchmarks |
| `llama2_paper` | Llama 2 research paper |
| `blockchain_solana` | Blockchain documentation |
| `origin_of_covid19` | COVID origins |
| `patronus_financebench` | Finance benchmark |
| `mt_bench_human_judgement` | MT-Bench judgements |

#### Using Datasets
```python
from llama_index.core.llama_dataset import download_llama_dataset

# Download dataset
rag_dataset, documents = download_llama_dataset(
    "PaulGrahamEssayDataset",
    "./data"
)

# Use for evaluation
from llama_index.core.evaluation import BatchEvalRunner

runner = BatchEvalRunner(
    evaluators=[relevancy_evaluator, faithfulness_evaluator],
    workers=4
)

eval_results = await runner.aevaluate_queries(
    query_engine,
    queries=rag_dataset.queries
)
```

---

## LLAMA PACK CATEGORIES

### RAG Packs
Các pack liên quan đến Retrieval-Augmented Generation:

```
┌─────────────────────────────────────────────────────────────────┐
│                         RAG Packs                                │
│  ┌──────────────────┐  ┌──────────────────┐  ┌────────────────┐ │
│  │ Basic RAG Pack   │  │ Fusion Retriever │  │ Auto-Merging   │ │
│  │ (Simple setup)   │  │ (Hybrid search)  │  │ (Hierarchical) │ │
│  └──────────────────┘  └──────────────────┘  └────────────────┘ │
│  ┌──────────────────┐  ┌──────────────────┐  ┌────────────────┐ │
│  │ Sentence Window  │  │ Multi-Doc Agent  │  │ Self-RAG       │ │
│  │ (Context aware)  │  │ (Multi-source)   │  │ (Reflection)   │ │
│  └──────────────────┘  └──────────────────┘  └────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

### Agent Packs
Các pack cho autonomous agents:

```
┌─────────────────────────────────────────────────────────────────┐
│                        Agent Packs                               │
│  ┌──────────────────┐  ┌──────────────────┐  ┌────────────────┐ │
│  │ ReAct Agent      │  │ OpenAI Agent     │  │ Anthropic Agent│ │
│  │ (Reason + Act)   │  │ (Function call)  │  │ (Claude)       │ │
│  └──────────────────┘  └──────────────────┘  └────────────────┘ │
│  ┌──────────────────┐  ┌──────────────────┐  ┌────────────────┐ │
│  │ Multi-Agent      │  │ Gmail Agent      │  │ Code Generator │ │
│  │ (Orchestration)  │  │ (Email)          │  │ (CodeAct)      │ │
│  └──────────────────┘  └──────────────────┘  └────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

### Specialized Packs
Các pack cho domains cụ thể:

| Pack | Domain |
|------|--------|
| SEC Insights | Finance/SEC filings |
| Resume Screener | HR/Recruiting |
| Tables Pack | Structured data |
| Dense X Retrieval | Research |
| Corrective RAG | Error correction |

---

## CREATING CUSTOM LLAMA PACKS

### Pack Template
```python
from llama_index.core.llama_pack import BaseLlamaPack
from llama_index.core import VectorStoreIndex, SimpleDirectoryReader

class MyCustomPack(BaseLlamaPack):
    """My custom LlamaPack for specific use case."""

    def __init__(
        self,
        documents=None,
        llm=None,
        embed_model=None,
        **kwargs
    ):
        """Initialize the pack."""
        self.llm = llm or Settings.llm
        self.embed_model = embed_model or Settings.embed_model

        if documents:
            self.index = VectorStoreIndex.from_documents(
                documents,
                embed_model=self.embed_model
            )
            self.query_engine = self.index.as_query_engine(llm=self.llm)
        else:
            self.index = None
            self.query_engine = None

    def get_modules(self) -> dict:
        """Return modules for customization."""
        return {
            "llm": self.llm,
            "embed_model": self.embed_model,
            "index": self.index,
            "query_engine": self.query_engine
        }

    def run(self, query: str, **kwargs) -> str:
        """Run the pack with a query."""
        if not self.query_engine:
            raise ValueError("No documents loaded")
        response = self.query_engine.query(query)
        return str(response)
```

### Publishing a Pack
```bash
# Create package structure
llamaindex-cli new-package my-custom-pack --kind pack

# Edit setup.py and code
# ...

# Publish to PyPI
python -m build
twine upload dist/*
```

---

## CLI ARCHITECTURE

```
┌─────────────────────────────────────────────────────────────────┐
│                    CLI Entry Points                              │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │  llamaindex-cli  │  llama-dev  │  Custom CLI scripts        │ │
│  └─────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    CLI Commands                                  │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │  rag  │  download  │  upgrade  │  new-package  │  info     │ │
│  └─────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    LlamaIndex Core                               │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │  Indices  │  Query Engines  │  Readers  │  LlamaPacks      │ │
│  └─────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

---

## QUICK START EXAMPLES

### 1. Quick RAG with CLI
```bash
# Ask questions about documents
llamaindex-cli rag --files ./docs --question "What is this about?"
```

### 2. Download and Use a Pack
```python
from llama_index.core.llama_pack import download_llama_pack

# Download
FusionRetrieverPack = download_llama_pack(
    "FusionRetrieverPack",
    "./fusion_pack"
)

# Initialize
from llama_index.core import SimpleDirectoryReader
documents = SimpleDirectoryReader("./data").load_data()
pack = FusionRetrieverPack(documents)

# Use
response = pack.run("What are the key findings?")
```

### 3. Customize a Pack
```python
# Get internal modules
modules = pack.get_modules()

# Customize retriever
custom_retriever = modules["retriever"]
custom_retriever.similarity_top_k = 10

# Customize query engine
custom_engine = modules["query_engine"]
custom_engine.response_mode = "tree_summarize"
```

---

## FILES TRONG FOLDER NÀY

| File | Mô tả |
|------|-------|
| `README.md` | Tài liệu này |
| `cli_commands.md` | Chi tiết các CLI commands |
| `llama_packs.md` | Danh sách và hướng dẫn LlamaPacks |
| `llama_datasets.md` | Danh sách datasets và cách sử dụng |
