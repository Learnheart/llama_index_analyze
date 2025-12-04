# AGENT & WORKFLOW LAYER

## Tổng quan

Agent & Workflow Layer cung cấp khả năng autonomous reasoning và task orchestration. Đây là layer cho phép LlamaIndex thực hiện các tác vụ phức tạp, multi-step reasoning, và tool calling.

**Location**: `llama-index-core/llama_index/core/agent/`, `workflow/`, `tools/`

---

## CORE CONCEPTS

### Agent vs Workflow

| Aspect | Agent | Workflow |
|--------|-------|----------|
| **Control Flow** | LLM-driven (ReAct loop) | Developer-defined steps |
| **Flexibility** | High - LLM decides actions | Structured - predefined flow |
| **Predictability** | Lower | Higher |
| **Use Case** | Open-ended tasks | Well-defined pipelines |

---

## CORE COMPONENTS

### 1. ReAct Agent
**Directory**: `agent/react/`

ReAct (Reason + Act) agent sử dụng LLM để reason và thực hiện actions.

#### ReAct Loop
```
┌─────────────────────────────────────────────────────────────────┐
│                         ReAct Loop                               │
│                                                                  │
│  ┌───────────┐    ┌───────────┐    ┌───────────┐    ┌────────┐  │
│  │  Thought  │ →  │  Action   │ →  │Observation│ →  │Thought │  │
│  │ (Reason)  │    │ (Tool Use)│    │ (Result)  │    │  ...   │  │
│  └───────────┘    └───────────┘    └───────────┘    └────────┘  │
│                                                                  │
│  Loop continues until: Final Answer or Max Iterations           │
└─────────────────────────────────────────────────────────────────┘
```

#### Components

| Component | File | Mô tả |
|-----------|------|-------|
| `ReActAgent` | `agent/react/` | Main ReAct implementation |
| `ReActPrompts` | `agent/react/prompts.py` | ReAct prompt templates |
| `ReActOutputParser` | `agent/react/output_parser.py` | Parse LLM output |
| `ReActFormatter` | `agent/react/formatter.py` | Format messages |

#### Usage
```python
from llama_index.core.agent import ReActAgent
from llama_index.core.tools import FunctionTool

def multiply(a: int, b: int) -> int:
    """Multiply two numbers"""
    return a * b

def add(a: int, b: int) -> int:
    """Add two numbers"""
    return a + b

tools = [
    FunctionTool.from_defaults(fn=multiply),
    FunctionTool.from_defaults(fn=add)
]

agent = ReActAgent.from_tools(tools, llm=llm, verbose=True)
response = agent.chat("What is 3 * 4 + 5?")
```

**Chi tiết**: Xem file `react_agent.md`

---

### 2. Workflow System
**Directory**: `workflow/`

Event-driven workflow orchestration cho complex pipelines.

#### Core Classes

| Component | File | Mô tả |
|-----------|------|-------|
| `Workflow` | `workflow/workflow.py` | Main workflow class |
| `Context` | `workflow/context.py` | Execution context |
| `Event` | `workflow/events.py` | Event definitions |
| `step` | `workflow/decorators.py` | Step decorator |
| `StepConfig` | `workflow/decorators.py` | Step configuration |
| `RetryPolicy` | `workflow/retry_policy.py` | Retry handling |

#### Workflow Architecture
```mermaid
graph TD
    A[StartEvent] --> B[Step 1]
    B --> C{Condition}
    C -->|Yes| D[Step 2A]
    C -->|No| E[Step 2B]
    D --> F[Step 3]
    E --> F
    F --> G[StopEvent]
```

#### Usage
```python
from llama_index.core.workflow import (
    Workflow,
    Context,
    StartEvent,
    StopEvent,
    step
)

class MyWorkflow(Workflow):
    @step
    async def step1(self, ctx: Context, ev: StartEvent) -> MyEvent:
        # Process and emit next event
        return MyEvent(data=ev.data.upper())

    @step
    async def step2(self, ctx: Context, ev: MyEvent) -> StopEvent:
        # Final processing
        return StopEvent(result=f"Processed: {ev.data}")

workflow = MyWorkflow()
result = await workflow.run(data="hello")
```

**Chi tiết**: Xem file `workflow.md`

---

### 3. Function Calling Agent
**Directory**: `agent/workflow/`

Agent sử dụng LLM function calling capabilities.

```python
from llama_index.core.agent.workflow import FunctionAgent

agent = FunctionAgent(
    tools=tools,
    llm=llm,
    system_prompt="You are a helpful assistant"
)

response = await agent.run("Calculate 2 + 2")
```

---

### 4. Multi-Agent Workflow
**File**: `agent/workflow/multi_agent_workflow.py`

Orchestrate multiple agents working together.

```python
from llama_index.core.agent.workflow import MultiAgentWorkflow

workflow = MultiAgentWorkflow(
    agents=[researcher_agent, writer_agent, reviewer_agent],
    orchestrator_llm=llm
)

result = await workflow.run(
    task="Research and write an article about AI"
)
```

---

### 5. CodeAct Agent
**File**: `agent/workflow/codeact_agent.py`

Agent that generates and executes code.

```python
from llama_index.core.agent.workflow import CodeActAgent

agent = CodeActAgent(
    llm=llm,
    code_execute_fn=execute_python_code
)

response = await agent.run("Create a plot of sin(x)")
```

---

### 6. Tools
**Directory**: `tools/`

Tool abstraction cho agent actions.

#### Tool Types

| Tool | File | Mô tả |
|------|------|-------|
| `BaseTool` | `tools/types.py` | Abstract tool interface |
| `FunctionTool` | `tools/function_tool.py` | Wrap Python functions |
| `QueryEngineTool` | `tools/query_engine.py` | Wrap query engines |
| `RetrieverTool` | `tools/retriever_tool.py` | Wrap retrievers |
| `OnDemandLoaderTool` | `tools/ondemand_loader_tool.py` | Dynamic loading |

#### FunctionTool
```python
from llama_index.core.tools import FunctionTool

def get_weather(city: str) -> str:
    """Get weather for a city"""
    return f"Weather in {city}: Sunny, 25°C"

tool = FunctionTool.from_defaults(
    fn=get_weather,
    name="get_weather",
    description="Get current weather for a city"
)
```

#### QueryEngineTool
```python
from llama_index.core.tools import QueryEngineTool

tool = QueryEngineTool.from_defaults(
    query_engine=index.as_query_engine(),
    name="search_documents",
    description="Search through company documents"
)
```

---

## WORKFLOW EVENTS

### Built-in Events

| Event | Mô tả |
|-------|-------|
| `StartEvent` | Workflow start trigger |
| `StopEvent` | Workflow completion |
| `InputRequiredEvent` | Request user input |
| `HumanResponseEvent` | User input response |

### Custom Events
```python
from llama_index.core.workflow import Event

class ProcessedEvent(Event):
    text: str
    score: float

class ValidationEvent(Event):
    is_valid: bool
    errors: list[str]
```

---

## WORKFLOW CONTEXT

Context cho sharing state between steps.

```python
from llama_index.core.workflow import Context

class MyWorkflow(Workflow):
    @step
    async def step1(self, ctx: Context, ev: StartEvent) -> NextEvent:
        # Store data in context
        await ctx.set("user_data", {"name": "John"})
        return NextEvent()

    @step
    async def step2(self, ctx: Context, ev: NextEvent) -> StopEvent:
        # Retrieve data from context
        user_data = await ctx.get("user_data")
        return StopEvent(result=user_data["name"])
```

---

## AGENT MEMORY

Agents có thể sử dụng memory cho conversations.

```python
from llama_index.core.memory import ChatMemoryBuffer

memory = ChatMemoryBuffer.from_defaults(token_limit=3000)

agent = ReActAgent.from_tools(
    tools=tools,
    llm=llm,
    memory=memory
)

# Multi-turn conversation
agent.chat("My name is John")
agent.chat("What's my name?")  # Agent remembers: "John"
```

---

## DESIGN PATTERNS

### 1. State Machine Pattern
Workflow steps define state transitions:
```
StartEvent → ProcessingEvent → ValidationEvent → StopEvent
```

### 2. Observer Pattern
Event-driven architecture:
```python
# Steps subscribe to specific event types
@step
async def handle_validation(self, ctx: Context, ev: ValidationEvent):
    pass
```

### 3. Command Pattern
Tools encapsulate actions:
```python
tool.call(input="query")  # Execute encapsulated action
```

### 4. Strategy Pattern
Different agent implementations:
- ReActAgent: Reason + Act loop
- FunctionAgent: Direct function calling
- CodeActAgent: Code generation

---

## REACT AGENT FLOW

```mermaid
sequenceDiagram
    participant User
    participant Agent
    participant LLM
    participant Tools

    User->>Agent: chat("Calculate 2+2*3")
    Agent->>LLM: Prompt with tools
    LLM-->>Agent: Thought: Need to calculate
    LLM-->>Agent: Action: multiply(2, 3)
    Agent->>Tools: Execute multiply(2, 3)
    Tools-->>Agent: Observation: 6
    Agent->>LLM: Add observation
    LLM-->>Agent: Thought: Now add 2
    LLM-->>Agent: Action: add(2, 6)
    Agent->>Tools: Execute add(2, 6)
    Tools-->>Agent: Observation: 8
    Agent->>LLM: Add observation
    LLM-->>Agent: Final Answer: 8
    Agent-->>User: Response: 8
```

---

## WORKFLOW EXAMPLE: RAG Pipeline

```python
from llama_index.core.workflow import Workflow, step, Context, StartEvent, StopEvent
from llama_index.core.schema import NodeWithScore

class QueryEvent(Event):
    query: str

class RetrievalEvent(Event):
    nodes: list[NodeWithScore]

class RAGWorkflow(Workflow):
    @step
    async def parse_query(self, ctx: Context, ev: StartEvent) -> QueryEvent:
        """Parse and validate user query"""
        query = ev.query.strip()
        await ctx.set("original_query", query)
        return QueryEvent(query=query)

    @step
    async def retrieve(self, ctx: Context, ev: QueryEvent) -> RetrievalEvent:
        """Retrieve relevant nodes"""
        retriever = await ctx.get("retriever")
        nodes = await retriever.aretrieve(ev.query)
        return RetrievalEvent(nodes=nodes)

    @step
    async def synthesize(self, ctx: Context, ev: RetrievalEvent) -> StopEvent:
        """Generate response from nodes"""
        synthesizer = await ctx.get("synthesizer")
        query = await ctx.get("original_query")
        response = await synthesizer.asynthesize(query, ev.nodes)
        return StopEvent(result=response)

# Usage
workflow = RAGWorkflow()
result = await workflow.run(
    query="What is LlamaIndex?",
    retriever=index.as_retriever(),
    synthesizer=get_response_synthesizer()
)
```

---

## COMPONENT RELATIONSHIPS

```
┌─────────────────────────────────────────────────────────────────┐
│                       Agent Layer                                │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │     ReActAgent      │    FunctionAgent    │   CodeActAgent  │ │
│  └─────────────────────────────────────────────────────────────┘ │
│                              │                                    │
│              ┌───────────────┴───────────────┐                   │
│              ▼                               ▼                   │
│  ┌───────────────────────┐       ┌───────────────────────┐       │
│  │        Tools          │       │        Memory         │       │
│  │  ┌────────────────┐   │       │  ┌────────────────┐   │       │
│  │  │FunctionTool    │   │       │  │ChatMemoryBuffer│   │       │
│  │  │QueryEngineTool │   │       │  │VectorMemory    │   │       │
│  │  │RetrieverTool   │   │       │  └────────────────┘   │       │
│  │  └────────────────┘   │       └───────────────────────┘       │
│  └───────────────────────┘                                       │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Workflow Layer                              │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │  StartEvent → Step1 → Step2 → ... → StopEvent              │ │
│  └─────────────────────────────────────────────────────────────┘ │
│                              │                                    │
│              ┌───────────────┴───────────────┐                   │
│              ▼                               ▼                   │
│  ┌───────────────────────┐       ┌───────────────────────┐       │
│  │       Context         │       │     RetryPolicy       │       │
│  │  (Shared State)       │       │  (Error Handling)     │       │
│  └───────────────────────┘       └───────────────────────┘       │
└─────────────────────────────────────────────────────────────────┘
```

---

## FILES TRONG FOLDER NÀY

| File | Mô tả |
|------|-------|
| `README.md` | Tài liệu này |
| `react_agent.md` | Phân tích chi tiết ReAct Agent |
| `workflow.md` | Phân tích Workflow system |
| `tools.md` | Phân tích Tool types |
| `multi_agent.md` | Phân tích Multi-agent patterns |
