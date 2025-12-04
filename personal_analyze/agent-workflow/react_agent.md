# ReAct Agent - Phân Tích Chi Tiết

## Tổng quan

**ReAct (Reason + Act)** là một agent pattern sử dụng LLM để thực hiện reasoning loop. Agent sẽ liên tục suy nghĩ (Thought), thực hiện hành động (Action), và quan sát kết quả (Observation) cho đến khi đạt được câu trả lời cuối cùng.

**Files chính**:
- `llama-index-core/llama_index/core/agent/workflow/react_agent.py` - ReAct Agent implementation
- `llama-index-core/llama_index/core/agent/react/types.py` - Reasoning step types
- `llama-index-core/llama_index/core/agent/react/output_parser.py` - Output parser
- `llama-index-core/llama_index/core/agent/react/formatter.py` - Chat formatter
- `llama-index-core/llama_index/core/agent/react/prompts.py` - ReAct prompts

---

## 1. ReAct Loop

### 1.1. Conceptual Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                        ReAct Loop                                │
│                                                                  │
│   ┌─────────┐     ┌─────────┐     ┌───────────┐                 │
│   │ Thought │ ──▶ │ Action  │ ──▶ │Observation│ ──┐             │
│   │(Reason) │     │(Tool)   │     │ (Result)  │   │             │
│   └─────────┘     └─────────┘     └───────────┘   │             │
│        ▲                                          │             │
│        │                                          │             │
│        └──────────────────────────────────────────┘             │
│                                                                  │
│   Loop tiếp tục cho đến khi:                                     │
│   - Agent đưa ra Answer (câu trả lời cuối cùng)                 │
│   - Đạt max iterations                                          │
│   - Gặp lỗi không recover được                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 1.2. Sequence Diagram

```mermaid
sequenceDiagram
    participant User
    participant ReActAgent
    participant LLM
    participant OutputParser
    participant Tools
    participant Memory

    User->>ReActAgent: chat("Calculate 2 * 3 + 5")
    activate ReActAgent

    loop ReAct Loop
        ReActAgent->>ReActAgent: Format prompt with tools + history
        ReActAgent->>LLM: Generate thought/action
        LLM-->>ReActAgent: Response text

        ReActAgent->>OutputParser: Parse response
        OutputParser-->>ReActAgent: ReasoningStep

        alt ActionReasoningStep
            Note over ReActAgent: Action detected
            ReActAgent->>Tools: Execute action
            Tools-->>ReActAgent: Observation
            ReActAgent->>ReActAgent: Add ObservationStep
        else ResponseReasoningStep
            Note over ReActAgent: Answer detected
            ReActAgent->>Memory: Store reasoning
            ReActAgent-->>User: Final Answer
        end
    end

    deactivate ReActAgent
```

---

## 2. Reasoning Step Types

### 2.1. BaseReasoningStep (Abstract)

**File**: `types.py:9-19`

```python
class BaseReasoningStep(BaseModel):
    """Reasoning step."""

    @abstractmethod
    def get_content(self) -> str:
        """Get content for display/logging."""

    @property
    @abstractmethod
    def is_done(self) -> bool:
        """Is this the final step?"""
```

### 2.2. ActionReasoningStep

**File**: `types.py:22-39`

```python
class ActionReasoningStep(BaseReasoningStep):
    """Action Reasoning step - Agent wants to use a tool."""

    thought: str       # Agent's reasoning
    action: str        # Tool name to call
    action_input: Dict # Tool arguments

    def get_content(self) -> str:
        return (
            f"Thought: {self.thought}\n"
            f"Action: {self.action}\n"
            f"Action Input: {self.action_input}"
        )

    @property
    def is_done(self) -> bool:
        return False  # Not done, need to execute action
```

**Example**:
```
Thought: I need to multiply 2 and 3 first
Action: multiply
Action Input: {"a": 2, "b": 3}
```

### 2.3. ObservationReasoningStep

**File**: `types.py:42-55`

```python
class ObservationReasoningStep(BaseReasoningStep):
    """Observation reasoning step - Tool result."""

    observation: str        # Tool output
    return_direct: bool = False  # Return observation as final answer?

    def get_content(self) -> str:
        return f"Observation: {self.observation}"

    @property
    def is_done(self) -> bool:
        return self.return_direct
```

**Example**:
```
Observation: 6
```

### 2.4. ResponseReasoningStep

**File**: `types.py:58-75`

```python
class ResponseReasoningStep(BaseReasoningStep):
    """Response reasoning step - Final answer."""

    thought: str
    response: str
    is_streaming: bool = False

    def get_content(self) -> str:
        if self.is_streaming:
            return f"Thought: {self.thought}\nAnswer (Starts With): {self.response} ..."
        else:
            return f"Thought: {self.thought}\nAnswer: {self.response}"

    @property
    def is_done(self) -> bool:
        return True  # This is the final step
```

**Example**:
```
Thought: I have calculated 2 * 3 = 6, now add 5. 6 + 5 = 11
Answer: The result is 11
```

---

## 3. ReActAgent Class

### 3.1. Class Definition

**File**: `react_agent.py:36-62`

```python
class ReActAgent(BaseWorkflowAgent):
    """React agent implementation."""

    reasoning_key: str = "current_reasoning"  # Context key for storing reasoning

    output_parser: ReActOutputParser = Field(
        default_factory=ReActOutputParser,
        description="The react output parser"
    )

    formatter: ReActChatFormatter = Field(
        default_factory=default_formatter,
        description="The react chat formatter"
    )
```

### 3.2. Key Attributes

| Attribute | Type | Mô tả |
|-----------|------|-------|
| `reasoning_key` | `str` | Key để lưu reasoning steps trong context |
| `output_parser` | `ReActOutputParser` | Parse LLM output thành reasoning steps |
| `formatter` | `ReActChatFormatter` | Format chat history + reasoning cho LLM |
| `llm` | `LLM` | Language model (inherited) |
| `tools` | `List[BaseTool]` | Available tools (inherited) |
| `streaming` | `bool` | Enable streaming (inherited) |

---

## 4. Core Methods Analysis

### 4.1. `take_step` - Single ReAct Step

**File**: `react_agent.py:116-232`

```python
async def take_step(
    self,
    ctx: Context,
    llm_input: List[ChatMessage],
    tools: Sequence[AsyncBaseTool],
    memory: BaseMemory,
) -> AgentOutput:
    """Take a single step with the React agent."""

    # Step 1: Extract system prompt
    if llm_input[0].role == "system":
        system_prompt = llm_input[0].content or ""
        llm_input = llm_input[1:]

    # Step 2: Get current reasoning from context
    current_reasoning: list[BaseReasoningStep] = await ctx.store.get(
        self.reasoning_key, default=[]
    )

    # Step 3: Format input with tools + history + reasoning
    input_chat = react_chat_formatter.format(
        tools,
        chat_history=llm_input,
        current_reasoning=current_reasoning,
    )

    # Step 4: Call LLM
    if self.streaming:
        last_chat_response = await self._get_streaming_response(ctx, input_chat)
    else:
        last_chat_response = await self._get_response(input_chat)

    # Step 5: Parse LLM output
    message_content = last_chat_response.message.content
    try:
        reasoning_step = output_parser.parse(message_content, is_streaming=False)
    except ValueError as e:
        # Return with retry messages for LLM to fix
        return AgentOutput(
            response=...,
            retry_messages=[last_chat_response.message, ChatMessage(role="user", content=error_msg)],
        )

    # Step 6: Add reasoning step to context
    current_reasoning.append(reasoning_step)
    await ctx.store.set(self.reasoning_key, current_reasoning)

    # Step 7: Check if done
    if reasoning_step.is_done:
        return AgentOutput(response=last_chat_response.message)

    # Step 8: Create tool call for action step
    reasoning_step = cast(ActionReasoningStep, reasoning_step)
    tool_calls = [
        ToolSelection(
            tool_id=str(uuid.uuid4()),
            tool_name=reasoning_step.action,
            tool_kwargs=reasoning_step.action_input,
        )
    ]

    return AgentOutput(
        response=last_chat_response.message,
        tool_calls=tool_calls,
    )
```

**Flow Summary**:
1. Extract system prompt từ input
2. Lấy reasoning history từ context
3. Format prompt với tools + history + reasoning
4. Call LLM để generate next step
5. Parse output thành reasoning step
6. Nếu có error parsing → return retry message
7. Add step to reasoning history
8. Nếu `is_done` → return final answer
9. Nếu action step → return tool calls

---

### 4.2. `handle_tool_call_results` - Process Tool Results

**File**: `react_agent.py:234-261`

```python
async def handle_tool_call_results(
    self, ctx: Context, results: List[ToolCallResult], memory: BaseMemory
) -> None:
    """Handle tool call results for React agent."""

    # Get current reasoning
    current_reasoning: list[BaseReasoningStep] = await ctx.store.get(
        self.reasoning_key, default=[]
    )

    for tool_call_result in results:
        # Create observation step
        obs_step = ObservationReasoningStep(
            observation=str(tool_call_result.tool_output.content),
            return_direct=tool_call_result.return_direct,
        )
        current_reasoning.append(obs_step)

        # If tool says return_direct, create final response
        if tool_call_result.return_direct and tool_call_result.tool_name != "handoff":
            current_reasoning.append(
                ResponseReasoningStep(
                    thought=obs_step.observation,
                    response=obs_step.observation,
                    is_streaming=False,
                )
            )
            break

    await ctx.store.set(self.reasoning_key, current_reasoning)
```

---

### 4.3. `finalize` - Clean Up After Completion

**File**: `react_agent.py:263-300`

```python
async def finalize(
    self, ctx: Context, output: AgentOutput, memory: BaseMemory
) -> AgentOutput:
    """Finalize the React agent."""

    current_reasoning: list[BaseReasoningStep] = await ctx.store.get(
        self.reasoning_key, default=[]
    )

    if len(current_reasoning) > 0 and isinstance(
        current_reasoning[-1], ResponseReasoningStep
    ):
        # Format reasoning as string
        reasoning_str = "\n".join([x.get_content() for x in current_reasoning])

        if reasoning_str:
            # Store reasoning in memory
            reasoning_msg = ChatMessage(role="assistant", content=reasoning_str)
            await memory.aput(reasoning_msg)

            # Clear reasoning for next query
            await ctx.store.set(self.reasoning_key, [])

        # Remove "Answer:" prefix from response
        if text_block and "Answer:" in text_block.text:
            start_idx = text_block.text.find("Answer:")
            text_block.text = text_block.text[start_idx + len("Answer:"):].strip()

    return output
```

---

## 5. ReAct Prompt Format

### 5.1. System Header

```
You are designed to help with a variety of tasks, from answering questions to providing summaries to other types of analyses.

## Tools

You have access to a wide variety of tools. You are responsible for using the tools in any sequence you deem appropriate to complete the task at hand.

## Output Format

Please answer in the same language as the question and use the following format:

```
Thought: The current language of the user is: (user's language). I need to use a tool to help me answer the question.
Action: tool name (one of {tool_names}) if using a tool.
Action Input: the input to the tool, in a JSON format representing the kwargs (e.g. {{"input": "hello world", "num_beams": 5}})
```

Please ALWAYS start with a Thought.

Please use a valid JSON format for the Action Input. Do NOT do this {{'input': 'hello world', 'num_beams': 5}}.

If this format is used, the user will respond in the following format:

```
Observation: tool response
```

You should keep repeating the above format till you have enough information to answer the question without using any more tools. At that point, you MUST respond in the one of the following two formats:

```
Thought: I can answer without using any more tools. I'll use the user's language to answer
Answer: [your answer here (In the same language as the user's question)]
```

```
Thought: I cannot answer the question with the provided tools.
Answer: [your answer here (In the same language as the user's question)]
```
```

---

## 6. Design Patterns

### 6.1. State Machine Pattern

Agent transitions between states:

```
┌──────────────────────────────────────────────────────────────┐
│                      ReAct State Machine                      │
│                                                              │
│   ┌─────────┐                                                │
│   │  START  │                                                │
│   └────┬────┘                                                │
│        │                                                     │
│        ▼                                                     │
│   ┌─────────┐     ActionStep      ┌───────────────┐         │
│   │THINKING │────────────────────▶│EXECUTING_TOOL │         │
│   └────┬────┘                     └───────┬───────┘         │
│        │                                  │                  │
│        │ ResponseStep                     │ Tool Result      │
│        ▼                                  ▼                  │
│   ┌─────────┐                     ┌───────────────┐         │
│   │  DONE   │◀────────────────────│  OBSERVING    │         │
│   └─────────┘     ResponseStep    └───────────────┘         │
│                                           │                  │
│                                           │ Continue         │
│                                           ▼                  │
│                                   ┌───────────────┐         │
│                                   │   THINKING    │         │
│                                   └───────────────┘         │
└──────────────────────────────────────────────────────────────┘
```

### 6.2. Chain of Responsibility

Reasoning steps form a chain:
```
Thought → Action → Observation → Thought → ... → Answer
```

### 6.3. Strategy Pattern

Different formatters and parsers can be swapped:
```python
agent = ReActAgent(
    output_parser=CustomOutputParser(),
    formatter=CustomFormatter(),
)
```

---

## 7. Usage Examples

### 7.1. Basic Usage

```python
from llama_index.core.agent.workflow import ReActAgent
from llama_index.core.tools import FunctionTool

def multiply(a: int, b: int) -> int:
    """Multiply two numbers."""
    return a * b

def add(a: int, b: int) -> int:
    """Add two numbers."""
    return a + b

tools = [
    FunctionTool.from_defaults(fn=multiply),
    FunctionTool.from_defaults(fn=add),
]

agent = ReActAgent(
    tools=tools,
    llm=llm,
    verbose=True,
)

response = await agent.run("What is 3 * 4 + 5?")
print(response)  # 17
```

### 7.2. With System Prompt

```python
agent = ReActAgent(
    tools=tools,
    llm=llm,
    system_prompt="You are a helpful math assistant.",
)
```

### 7.3. With Query Engine Tool

```python
from llama_index.core.tools import QueryEngineTool

query_tool = QueryEngineTool.from_defaults(
    query_engine=index.as_query_engine(),
    name="search_docs",
    description="Search through documents for information",
)

agent = ReActAgent(
    tools=[query_tool],
    llm=llm,
)

response = await agent.run("What does the document say about AI?")
```

### 7.4. Streaming

```python
agent = ReActAgent(
    tools=tools,
    llm=llm,
    streaming=True,
)

async for event in agent.stream("Calculate 2 + 2"):
    if isinstance(event, AgentStream):
        print(event.delta, end="", flush=True)
```

### 7.5. With Memory

```python
from llama_index.core.memory import ChatMemoryBuffer

memory = ChatMemoryBuffer.from_defaults(token_limit=3000)

agent = ReActAgent(
    tools=tools,
    llm=llm,
)

# Multi-turn conversation
response1 = await agent.run("My name is John", memory=memory)
response2 = await agent.run("What's my name?", memory=memory)  # "Your name is John"
```

---

## 8. Example Execution Trace

**Query**: "What is 3 * 4 + 5?"

```
Step 1:
┌────────────────────────────────────────────────────────────┐
│ Thought: I need to calculate 3 * 4 first, then add 5.     │
│ Action: multiply                                           │
│ Action Input: {"a": 3, "b": 4}                             │
└────────────────────────────────────────────────────────────┘

Step 2:
┌────────────────────────────────────────────────────────────┐
│ Observation: 12                                            │
└────────────────────────────────────────────────────────────┘

Step 3:
┌────────────────────────────────────────────────────────────┐
│ Thought: Now I need to add 5 to 12.                        │
│ Action: add                                                │
│ Action Input: {"a": 12, "b": 5}                            │
└────────────────────────────────────────────────────────────┘

Step 4:
┌────────────────────────────────────────────────────────────┐
│ Observation: 17                                            │
└────────────────────────────────────────────────────────────┘

Step 5:
┌────────────────────────────────────────────────────────────┐
│ Thought: I have the final answer: 3 * 4 + 5 = 17           │
│ Answer: The result of 3 * 4 + 5 is 17.                     │
└────────────────────────────────────────────────────────────┘
```

---

## 9. Comparison: ReAct vs Function Calling

| Aspect | ReAct Agent | Function Calling Agent |
|--------|-------------|------------------------|
| **Control Flow** | Text-based (Thought/Action/Observation) | Native API (tool_calls) |
| **LLM Support** | Any LLM | Requires function calling API |
| **Transparency** | High (reasoning visible) | Lower (internal) |
| **Reliability** | May need parsing retries | More reliable parsing |
| **Flexibility** | High (custom prompts) | API-constrained |
| **Speed** | Slower (more tokens) | Faster |

---

## 10. Error Handling

### 10.1. Parsing Errors

```python
try:
    reasoning_step = output_parser.parse(message_content)
except ValueError as e:
    # Return retry message to LLM
    return AgentOutput(
        retry_messages=[
            last_response.message,
            ChatMessage(role="user", content=error_msg),
        ],
    )
```

### 10.2. Tool Execution Errors

```python
# Tool errors become observations
obs_step = ObservationReasoningStep(
    observation=f"Error: {str(error)}",
    return_direct=False,  # Let agent handle error
)
```

### 10.3. Max Iterations

```python
# In workflow, max_iterations limits the loop
workflow = AgentWorkflow(
    agent=agent,
    max_iterations=10,  # Prevent infinite loops
)
```
