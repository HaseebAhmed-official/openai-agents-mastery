# 🎯 OpenAI Agents SDK - Complete Mastery Roadmap

[![Python](https://img.shields.io/badge/Python-3.9%2B-blue.svg)](https://www.python.org/downloads/)
[![OpenAI Agents SDK](https://img.shields.io/badge/OpenAI-Agents%20SDK-00A67E.svg)](https://github.com/openai/openai-agents-python)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Active-success.svg)]()

> **A meticulously crafted 25-week roadmap to master the OpenAI Agents Python SDK from foundations to production deployment**

---

## 📚 Table of Contents

- [Overview](#-overview)
- [Why This Roadmap?](#-why-this-roadmap)
- [Learning Path](#-learning-path)
- [Phase 1: Foundations & Architecture](#-phase-1-foundations--architecture-week-1-3)
- [Phase 2: Tools & Function Calling](#%EF%B8%8F-phase-2-tools--function-calling-week-4-6)
- [Phase 3: Multi-Agent Workflows](#-phase-3-multi-agent-workflows--handoffs-week-7-9)
- [Phase 4: Models & Configuration](#-phase-4-models--configuration-week-10-11)
- [Phase 5: Safety, Context & Guardrails](#-phase-5-safety-context--guardrails-week-12-13)
- [Phase 6: Voice & Realtime](#-phase-6-voice--realtime-week-14-16)
- [Phase 7: Sessions & State Management](#-phase-7-sessions--state-management-week-17-19)
- [Phase 8: Streaming & Results](#-phase-8-streaming--results-week-20)
- [Phase 9: Testing, Tracing & Debugging](#-phase-9-testing-tracing--debugging-week-21-22)
- [Phase 10: Advanced & Production](#-phase-10-advanced--production-week-23-24)
- [Capstone Project](#-capstone-project-week-25-28)
- [Mastery Checklist](#-complete-mastery-checklist)
- [Resources](#-resources)

---

## 🌟 Overview

This roadmap provides a **comprehensive, step-by-step guide** to mastering the OpenAI Agents Python SDK. Unlike superficial tutorials, this guide ensures you understand **what's happening behind every line of code**.

### 🎓 What You'll Master

- ✅ **Core Architecture**: Agent loop, Responses API vs Chat Completions API
- ✅ **Tools**: Function tools, MCP servers, built-in tools, approval flows
- ✅ **Multi-Agent Systems**: Handoffs, orchestration patterns, deterministic workflows
- ✅ **Models**: OpenAI, Claude, Gemini via LiteLLM, structured outputs
- ✅ **Safety**: Input/output guardrails, validation, content filtering
- ✅ **Voice**: Voice Pipelines AND Realtime Agents (two different systems!)
- ✅ **State Management**: 7+ session types, conversation branching, analytics
- ✅ **Production**: Tracing, monitoring, error handling, security, scalability
- ✅ **Advanced**: Temporal integration, custom providers, lifecycle hooks

### ⏱️ Time Commitment

- **Total Duration**: 25-28 weeks
- **Weekly Commitment**: 15-20 hours
- **Practice Projects**: 40+ hands-on projects
- **Outcome**: Production-ready expertise

---

## 💡 Why This Roadmap?

### ❌ What's Wrong With Other Resources

Most tutorials cover basic examples but skip:
- The difference between Responses API and Chat Completions API
- How the agent loop actually works (and infinite loop prevention)
- Advanced session types (AdvancedSQLiteSession, DaprSession)
- MCP approval flows and dynamic prompts
- Voice Pipeline vs Realtime Agents (completely different!)
- Production concerns (security, cost optimization, monitoring)

### ✅ What Makes This Different

- **100% Accurate**: Every feature validated via Context7
- **Comprehensive**: Covers ALL SDK capabilities, not just basics
- **Practical**: 40+ hands-on projects to solidify learning
- **Production-Ready**: Security, scalability, monitoring best practices
- **Internals**: Understand TraceProvider, agent loop, key derivation, etc.

---

## 🗺️ Learning Path

```mermaid
graph TD
    A[Phase 1: Foundations] --> B[Phase 2: Tools]
    B --> C[Phase 3: Multi-Agent]
    C --> D[Phase 4: Models]
    D --> E[Phase 5: Safety]
    E --> F[Phase 6: Voice]
    F --> G[Phase 7: Sessions]
    G --> H[Phase 8: Streaming]
    H --> I[Phase 9: Testing]
    I --> J[Phase 10: Production]
    J --> K[Capstone Project]
```

---

## 🏗️ Phase 1: Foundations & Architecture (Week 1-3)

### 📋 Learning Objectives

Master the fundamental architecture and understand exactly what happens when `Runner.run()` executes.

### 🎯 Topics Covered

#### 1.1 Environment Setup & Configuration

**Installation:**
```bash
pip install openai-agents
pip install "openai-agents[voice]"      # For voice support
pip install "openai-agents[litellm]"    # For multi-provider support
pip install "openai-agents[redis]"      # For Redis sessions
```

**Critical Configuration:**
```python
import os
from agents import set_default_openai_key, set_default_openai_api

# Set API key
os.environ["OPENAI_API_KEY"] = "sk-..."
# OR
set_default_openai_key("sk-...")

# CRITICAL: Choose API type
set_default_openai_api("responses")        # Default - OpenAI Responses API
set_default_openai_api("chat_completions") # For broader LLM support
```

**Key Concepts:**
- **Responses API** (default): OpenAI-specific, supports conversation_id, previous_response_id
- **Chat Completions API**: Broader LLM provider support, standard interface

---

#### 1.2 The Agent Loop - Deep Understanding

**What Happens When You Call `Runner.run()`:**

```
1. Call LLM with current agent, model settings, message history
2. LLM responds with one of:
   ├─ final_output → Loop ends, return result
   ├─ handoff → Switch to new agent, restart from step 1
   └─ tool_calls → Execute tools, append results, go to step 1
3. Repeat until final_output OR max_turns exceeded
```

**Critical Mechanisms:**
- `max_turns`: Prevents infinite loops
- `reset_tool_choice`: Automatically resets after tool calls (prevents infinite tool loops)
- Exception raised: `MaxTurnsExceeded` when limit hit

**Example:**
```python
from agents import Agent, Runner

agent = Agent(
    name="Assistant",
    instructions="You are helpful",
    tools=[get_weather]
)

# Limit loop iterations
result = await Runner.run(
    agent,
    "What's the weather in Tokyo?",
    max_turns=5  # Prevent runaway loops
)
```

---

#### 1.3 Agent Configuration - Complete Guide

**All Agent Parameters:**

```python
from agents import Agent, ModelSettings

agent = Agent(
    # Required
    name="MyAgent",                        # Unique identifier
    instructions="You are helpful",        # System prompt (static or dynamic)

    # Model Configuration
    model="gpt-5",                         # LLM selection
    model_settings=ModelSettings(
        temperature=0.7,                   # 0.0 to 2.0
        max_tokens=1000,
        top_p=0.9,
        tool_choice="auto"                 # auto/required/none/tool_name
    ),

    # Tools & Capabilities
    tools=[get_weather, calculate],        # Function tools
    handoffs=[specialist_agent],           # Agent delegation
    mcp_servers=[mcp_server],             # External tool servers

    # Behavior Control
    tool_use_behavior="run_llm_again",    # How to handle tool outputs
    reset_tool_choice=True,                # Prevent infinite loops

    # Safety
    input_guardrails=[safety_check],       # Input validation
    output_guardrails=[content_filter],    # Output validation

    # Advanced
    output_type=MyOutputModel,             # Structured outputs
    hooks=CustomHooks(),                   # Lifecycle events
    handoff_description="Specialist for X" # How handoff tool describes this agent
)
```

**Dynamic Instructions:**
```python
def dynamic_instructions(agent, context):
    return f"You are {agent.name}. User: {context.user.name}"

agent = Agent(
    name="Assistant",
    instructions=dynamic_instructions  # Function instead of string
)
```

---

#### 1.4 Development & Testing Tools

**Interactive Testing:**
```python
from agents import run_demo_loop

# Interactive REPL for testing
await run_demo_loop(agent)
```

**Visualization:**
```python
from agents.extensions.visualization import draw_graph

# Visualize agent graph
draw_graph(triage_agent, filename="agent_graph")
```

**Development Commands:**
```bash
make check          # Run all checks
make tests          # Run test suite
make mypy           # Type checking
make lint           # Code linting
make coverage       # Coverage report
```

---

### 🎨 Practice Project 1: Debug Agent System

**Objective:** Build an agent with comprehensive logging to understand the agent loop.

**Requirements:**
1. Create agent with multiple tools
2. Log every loop iteration
3. Track conversation history growth
4. Intentionally trigger `MaxTurnsExceeded`
5. Test with and without `reset_tool_choice`

**Success Criteria:**
- Clear understanding of agent loop mechanics
- Ability to prevent infinite loops
- Knowledge of when/how exceptions are raised

---

## 🛠️ Phase 2: Tools & Function Calling (Week 4-6)

### 📋 Learning Objectives

Master all tool types, behaviors, and advanced patterns including MCP integration.

### 🎯 Topics Covered

#### 2.1 Function Tools Basics

**Creating Function Tools:**

```python
from agents import function_tool
from typing import Annotated

@function_tool
def get_weather(
    city: Annotated[str, "The city name"],
    units: Annotated[str, "celsius or fahrenheit"] = "celsius"
) -> str:
    """Get current weather for a city."""
    # Tool implementation
    return f"Weather in {city}: 72°F, sunny"
```

**Key Points:**
- Docstring becomes tool description (visible to LLM)
- Type hints define parameters
- `Annotated` provides parameter descriptions
- Return value becomes tool output

**Error Handling:**
```python
def custom_error_handler(context, error):
    return f"Tool failed: {str(error)}"

@function_tool(failure_error_function=custom_error_handler)
def risky_tool(x: int) -> str:
    if x < 0:
        raise ValueError("Negative not allowed")
    return f"Result: {x}"
```

**Error Handling Options:**
- Default: Automatic error handling
- Custom function: Your error handler
- `None`: Re-raise exceptions (you handle them)

---

#### 2.2 Tool Behaviors - Complete Guide

**4 Tool Behavior Modes:**

**1. run_llm_again (Default)**
```python
agent = Agent(
    tools=[get_weather],
    tool_use_behavior="run_llm_again"  # LLM processes tool results
)
```

**2. stop_on_first_tool**
```python
agent = Agent(
    tools=[get_weather],
    tool_use_behavior="stop_on_first_tool"  # First tool output = final output
)
```

**3. StopAtTools (Selective Stopping)**
```python
from agents.agent import StopAtTools

agent = Agent(
    tools=[get_weather, calculate, search],
    tool_use_behavior=StopAtTools(
        stop_at_tool_names=["get_weather", "search"]
    )
)
```

**4. Custom ToolsToFinalOutputFunction**
```python
def custom_handler(context, tool_results):
    for result in tool_results:
        if "sunny" in result.output:
            return ToolsToFinalOutputResult(
                is_final_output=True,
                final_output=f"Great weather: {result.output}"
            )
    return ToolsToFinalOutputResult(is_final_output=False)

agent = Agent(
    tools=[get_weather],
    tool_use_behavior=custom_handler
)
```

---

#### 2.3 Advanced Tool Features

**Conditional Tool Enabling:**
```python
def is_premium_user(context, agent):
    return context.user.tier == "premium"

@function_tool(is_enabled=is_premium_user)
def premium_feature(query: str) -> str:
    return "Premium content"
```

**Forcing Tool Use:**
```python
from agents import ModelSettings

agent = Agent(
    tools=[search_tool],
    model_settings=ModelSettings(
        tool_choice="required"      # MUST use a tool
        # tool_choice="search_tool" # MUST use this specific tool
        # tool_choice="auto"        # LLM decides
        # tool_choice="none"        # NO tools
    )
)
```

**Structured Tool Outputs:**
```python
from pydantic import BaseModel, Field

class Weather(BaseModel):
    city: str
    temperature: int = Field(description="Temperature in Celsius")
    conditions: str

@function_tool
def get_weather(city: str) -> Weather:
    return Weather(
        city=city,
        temperature=22,
        conditions="Sunny"
    )
```

---

#### 2.4 Built-in Tools

**Shell Tools:**
```python
from agents import ShellTool, LocalShellTool, ApplyPatchTool
from pathlib import Path

# Custom shell executor with approval
class CustomShellExecutor:
    async def __call__(self, request):
        # Implement approval logic
        # Execute command
        # Return ShellResult
        pass

shell_agent = Agent(
    tools=[ShellTool(executor=CustomShellExecutor(Path.cwd()))]
)

# Simple local shell
local_agent = Agent(tools=[LocalShellTool()])

# File patching
patch_agent = Agent(tools=[ApplyPatchTool()])
```

**Search Tools:**
```python
from agents import WebSearchTool, FileSearchTool

agent = Agent(
    tools=[
        WebSearchTool(),
        FileSearchTool(
            max_num_results=5,
            vector_store_ids=["vs_123"]
        )
    ]
)
```

---

#### 2.5 MCP (Model Context Protocol) - Complete Guide

**What is MCP?**
Model Context Protocol allows agents to connect to external tool servers.

**MCP Server Types:**

**1. MCPServerStdio (Local Subprocess)**
```python
from agents.mcp import MCPServerStdio
from pathlib import Path

current_dir = Path(__file__).parent
samples_dir = current_dir / "sample_files"

async with MCPServerStdio(
    name="Filesystem Server",
    params={
        "command": "npx",
        "args": [
            "-y",
            "@modelcontextprotocol/server-filesystem",
            str(samples_dir)
        ]
    },
    cache_tools_list=True  # IMPORTANT: Cache for performance
) as server:
    agent = Agent(
        name="Assistant",
        mcp_servers=[server]
    )

    result = await Runner.run(agent, "List files")
```

**2. MCPServerStreamableHttp (HTTP)**
```python
from agents.mcp import MCPServerStreamableHttp
import os

async with MCPServerStreamableHttp(
    name="API Server",
    params={
        "url": "http://localhost:8000/mcp",
        "headers": {"Authorization": f"Bearer {os.getenv('TOKEN')}"},
        "timeout": 10
    },
    cache_tools_list=True,
    max_retry_attempts=3
) as server:
    # Use server with agent
    agent = Agent(mcp_servers=[server])

# Invalidate cache when needed
server.invalidate_tools_cache()
```

**3. MCPServerSse (Server-Sent Events)**
```python
from agents.mcp import MCPServerSse

async with MCPServerSse(
    name="SSE Server",
    params={
        "url": "http://localhost:8000/sse",
        "headers": {"X-Workspace": "workspace_id"}
    },
    cache_tools_list=True
) as server:
    agent = Agent(mcp_servers=[server])
```

**4. HostedMCPTool (OpenAI-Hosted)**
```python
from agents import HostedMCPTool

agent = Agent(
    tools=[
        HostedMCPTool(
            tool_config={
                "type": "mcp",
                "server_label": "gitmcp",
                "server_url": "https://gitmcp.io/openai/codex",
                "require_approval": "never"  # or "always"
            }
        )
    ]
)
```

---

#### 2.6 MCP Advanced Features

**Approval Flows:**
```python
from agents import MCPToolApprovalRequest, MCPToolApprovalFunctionResult

SAFE_TOOLS = {"read_file", "list_files"}

def approve_tool(request: MCPToolApprovalRequest) -> MCPToolApprovalFunctionResult:
    if request.data.name in SAFE_TOOLS:
        return {"approve": True}
    return {"approve": False, "reason": "Requires human review"}

agent = Agent(
    tools=[
        HostedMCPTool(
            tool_config={
                "type": "mcp",
                "server_label": "filesystem",
                "server_url": "...",
                "require_approval": "always"
            },
            on_approval_request=approve_tool  # Can be sync or async
        )
    ]
)
```

**Dynamic MCP Prompts:**
```python
# List available prompts
prompts = await server.list_prompts()

# Get dynamic instructions from server
prompt_result = await server.get_prompt(
    "generate_code_review_instructions",
    {"focus": "security", "language": "python"}
)
instructions = prompt_result.messages[0].content.text

# Use dynamic instructions
agent = Agent(
    name="Code Reviewer",
    instructions=instructions,
    mcp_servers=[server]
)
```

**Custom HTTP Clients:**
```python
import httpx

def custom_client_factory():
    return httpx.AsyncClient(
        verify="/path/to/cert.pem",
        timeout=30,
        proxies={"http://": "http://proxy:8080"}
    )

server = MCPServerStreamableHttp(
    params={"url": "..."},
    httpx_client_factory=custom_client_factory
)
```

**Tool Filtering:**
```python
from agents.mcp import ToolFilterContext

async def filter_dangerous(context: ToolFilterContext, tool):
    # Hide dangerous tools for certain agents
    if context.agent.name == "SafeAgent" and tool.name.startswith("delete_"):
        return False
    return True

server = MCPServerStdio(
    params={...},
    tool_filter=filter_dangerous
)
```

---

### 🎨 Practice Project 2: Advanced Tool System

**Objective:** Build a code analysis agent with all tool types.

**Requirements:**
1. Function tools for basic operations
2. ShellTool for file reading
3. MCP filesystem server integration
4. Approval flow for write operations
5. Tool filtering based on user permissions
6. Custom error handling
7. Conditional tool enabling

**Success Criteria:**
- Mix of all tool types working together
- Proper error handling
- Security through approval flows
- Performance through MCP caching

---

## 🔄 Phase 3: Multi-Agent Workflows & Handoffs (Week 7-9)

### 📋 Learning Objectives

Master agent delegation, orchestration patterns, and complex multi-agent systems.

### 🎯 Topics Covered

#### 3.1 Handoff Fundamentals

**Basic Handoffs:**
```python
from agents import Agent

billing_agent = Agent(
    name="Billing",
    instructions="Handle billing inquiries"
)

support_agent = Agent(
    name="Support",
    instructions="Handle technical support"
)

triage_agent = Agent(
    name="Triage",
    instructions="Route to appropriate specialist",
    handoffs=[billing_agent, support_agent]
)
```

**Recommended Prompts:**
```python
from agents.extensions.handoff_prompt import (
    RECOMMENDED_PROMPT_PREFIX,
    prompt_with_handoff_instructions
)

# Method 1: Manual prefix
agent = Agent(
    name="Agent",
    instructions=f"{RECOMMENDED_PROMPT_PREFIX}\nYour instructions here"
)

# Method 2: Helper function (recommended)
agent = Agent(
    name="Agent",
    instructions=prompt_with_handoff_instructions(
        "You are a helpful assistant."
    )
)
```

---

#### 3.2 Advanced Handoff Configuration

**Complete Handoff Customization:**
```python
from agents import handoff, Agent, RunContextWrapper
from pydantic import BaseModel

class EscalationData(BaseModel):
    reason: str
    priority: int

async def on_handoff_callback(ctx: RunContextWrapper, input_data: EscalationData):
    print(f"Escalating: {input_data.reason} (Priority: {input_data.priority})")
    # Pre-fetch data, log metrics, send notifications

async def filter_sensitive_info(input_data):
    # Remove PII or sensitive data before handoff
    filtered_items = [
        item for item in input_data.items
        if "password" not in str(item).lower()
    ]
    input_data.items = filtered_items
    return input_data

escalation_agent = Agent(name="Escalation")

handoff_obj = handoff(
    agent=escalation_agent,
    tool_name_override="escalate_to_supervisor",
    tool_description_override="Escalate complex issues to supervisor",
    on_handoff=on_handoff_callback,
    input_type=EscalationData,           # Structured input from LLM
    input_filter=filter_sensitive_info,   # Transform conversation history
    is_enabled=lambda ctx, ag: ctx.user.tier == "premium",  # Dynamic enable
    nest_handoff_history=True             # Collapse history into summary
)

agent = Agent(
    name="Agent",
    handoffs=[handoff_obj]
)
```

**Handoff Input Filters:**
```python
from agents.extensions import handoff_filters

# Remove all tool calls from history
handoff(
    agent=faq_agent,
    input_filter=handoff_filters.remove_all_tools
)

# Custom filter - keep only last 3 messages
def keep_recent(input_data):
    input_data.items = input_data.items[-3:]
    return input_data

handoff(agent=agent, input_filter=keep_recent)
```

**History Nesting Configuration:**
```python
from agents import RunConfig, set_conversation_history_wrappers

# Global configuration
set_conversation_history_wrappers(
    start="<PREVIOUS CONVERSATION>",
    end="</PREVIOUS CONVERSATION>"
)

# Per-run override
config = RunConfig(
    nest_handoff_history=True,
    handoff_history_mapper=custom_mapper
)

# Per-handoff override
handoff(agent=agent, nest_handoff_history=False)
```

---

#### 3.3 Orchestration Patterns

**Pattern 1: Manager (Centralized Control)**
```python
# Agents as tools - manager retains control
researcher = Agent(name="Researcher", instructions="Research topics")
writer = Agent(name="Writer", instructions="Write content")

manager = Agent(
    name="Manager",
    instructions="Coordinate research and writing",
    tools=[
        researcher.as_tool(
            tool_name="research",
            tool_description="Research a topic thoroughly"
        ),
        writer.as_tool(
            tool_name="write",
            tool_description="Write based on research"
        )
    ]
)
```

**Pattern 2: Handoffs (Decentralized)**
```python
# Peer delegation - agents pass control
researcher = Agent(name="Researcher", handoffs=[writer])
writer = Agent(name="Writer", handoffs=[editor])
editor = Agent(name="Editor")

# Start with researcher, flows through chain
result = await Runner.run(researcher, "Write article about AI")
```

**Pattern 3: Sequential Chain**
```python
async def sequential_pipeline(topic: str):
    # Step 1: Research
    research_result = await Runner.run(
        researcher,
        f"Research {topic}"
    )

    # Step 2: Outline
    outline_result = await Runner.run(
        outliner,
        f"Create outline from: {research_result.final_output}"
    )

    # Step 3: Write
    draft_result = await Runner.run(
        writer,
        f"Write based on: {outline_result.final_output}"
    )

    return draft_result.final_output
```

**Pattern 4: Parallel Execution**
```python
import asyncio

async def parallel_translations(text: str):
    results = await asyncio.gather(
        Runner.run(spanish_agent, text),
        Runner.run(french_agent, text),
        Runner.run(german_agent, text)
    )

    return {
        "spanish": results[0].final_output,
        "french": results[1].final_output,
        "german": results[2].final_output
    }
```

**Pattern 5: LLM-as-Judge (Iterative Refinement)**
```python
async def iterative_improvement(task: str, max_iterations: int = 3):
    current_output = None

    for i in range(max_iterations):
        # Generate
        result = await Runner.run(generator, task)
        current_output = result.final_output

        # Evaluate
        eval_result = await Runner.run(
            evaluator,
            f"Evaluate this output:\n{current_output}"
        )

        if "PASS" in eval_result.final_output:
            break

        # Improve based on feedback
        task = f"""Improve this based on feedback:
        Output: {current_output}
        Feedback: {eval_result.final_output}"""

    return current_output
```

**Pattern 6: Deterministic Routing with Structured Outputs**
```python
from pydantic import BaseModel
from typing import Literal

class RouteDecision(BaseModel):
    category: Literal["technical", "billing", "general"]
    confidence: float

router = Agent(
    name="Router",
    instructions="Categorize user query",
    output_type=RouteDecision
)

async def route_query(query: str):
    decision = await Runner.run(router, query)
    category = decision.final_output_as(RouteDecision).category

    if category == "technical":
        return await Runner.run(tech_agent, query)
    elif category == "billing":
        return await Runner.run(billing_agent, query)
    else:
        return await Runner.run(general_agent, query)
```

---

### 🎨 Practice Project 3: Content Creation Pipeline

**Objective:** Build a complete content creation system using all orchestration patterns.

**Requirements:**
1. Research agent → Outline agent → Writer agent → Critic agent → Editor agent
2. LLM-as-judge loop (minimum 3 iterations)
3. Parallel fact-checking during research phase
4. Deterministic routing for different content types
5. Manager agent for optional deep-dive research
6. Proper handoff configuration with input filtering

**Success Criteria:**
- All patterns working together
- Quality improvement through iteration
- Efficient parallel processing
- Clear separation of concerns

---

## 🧠 Phase 4: Models & Configuration (Week 10-11)

### 📋 Learning Objectives

Master model selection, configuration, and multi-provider support.

### 🎯 Topics Covered

#### 4.1 Model Selection & Settings

**Complete Model Configuration:**
```python
from agents import Agent, ModelSettings
from openai.types.shared import Reasoning

agent = Agent(
    name="Agent",
    model="gpt-5",  # or "gpt-4o", "gpt-5-nano", "gpt-5-mini"
    model_settings=ModelSettings(
        temperature=0.7,        # 0.0 to 2.0
        max_tokens=1000,
        top_p=0.9,
        tool_choice="auto",     # auto/required/none/tool_name
        extra_args={            # Provider-specific parameters
            "service_tier": "flex",
            "user": "user_123"
        }
    )
)

# GPT-5 specific settings
gpt5_agent = Agent(
    model="gpt-5",
    model_settings=ModelSettings(
        reasoning=Reasoning(effort="medium"),  # minimal/low/medium/high
        verbosity="low"                        # low/medium/high
    )
)
```

**Structured Outputs:**
```python
from pydantic import BaseModel, Field
from typing import Literal

class Analysis(BaseModel):
    sentiment: Literal["positive", "negative", "neutral"]
    confidence: float = Field(ge=0, le=1, description="Confidence score")
    key_points: list[str] = Field(description="Main points")

agent = Agent(
    name="Analyzer",
    instructions="Analyze text sentiment",
    output_type=Analysis
)

result = await Runner.run(agent, "This product is amazing!")
analysis = result.final_output_as(Analysis)
print(f"Sentiment: {analysis.sentiment}")
print(f"Confidence: {analysis.confidence}")
```

**Per-Agent Models:**
```python
# Different models for different tasks
triage = Agent(name="Triage", model="gpt-5-nano")     # Fast, cheap
analyzer = Agent(name="Analyzer", model="gpt-5")      # Powerful, expensive

# Mix in workflow
result = await Runner.run(triage, "Categorize this")
if result.final_output == "complex":
    result = await Runner.run(analyzer, "Deep analysis")
```

**Global Model Override:**
```python
from agents import RunConfig

config = RunConfig(
    model="gpt-5-mini",  # Override all agent models
    model_settings=ModelSettings(temperature=0.5)
)

result = await Runner.run(agent, "Query", config=config)
```

---

#### 4.2 Multi-Provider Support

**Method 1: LiteLLM**
```python
from agents.extensions.models.litellm_model import LitellmModel

# Anthropic Claude
claude_agent = Agent(
    model=LitellmModel(
        model="anthropic/claude-3-5-sonnet-20240620",
        api_key="sk-ant-..."
    ),
    model_settings=ModelSettings(include_usage=True)
)

# Google Gemini
gemini_agent = Agent(
    model=LitellmModel(
        model="gemini/gemini-2.0-flash",
        api_key="..."
    )
)

# Shorthand (if configured)
agent = Agent(model="litellm/anthropic/claude-3-5-sonnet-20240620")
```

**Method 2: Custom Model Providers**
```python
from agents import set_default_openai_client, set_default_openai_api
from openai import AsyncOpenAI

# For OpenAI-compatible endpoints
client = AsyncOpenAI(
    base_url="https://custom-llm-provider.com/v1",
    api_key="custom-key"
)
set_default_openai_client(client, use_for_tracing=True)
set_default_openai_api("chat_completions")  # Use Chat Completions API

# Now all agents use this client
agent = Agent(name="Agent", model="custom-model-name")
```

**Method 3: Explicit OpenAIChatCompletionsModel**
```python
from agents.models.openai_chatcompletions import OpenAIChatCompletionsModel
from openai import AsyncOpenAI

custom_client = AsyncOpenAI(base_url="...", api_key="...")

agent = Agent(
    model=OpenAIChatCompletionsModel(
        model="custom-model",
        openai_client=custom_client
    )
)
```

**Tracing with Non-OpenAI Models:**
```python
from agents import set_tracing_export_api_key, set_tracing_disabled

# Option 1: Use OpenAI key for tracing only
set_tracing_export_api_key("sk-openai-key-for-traces")

# Option 2: Disable tracing
set_tracing_disabled(True)

# Then use custom model
agent = Agent(model=LitellmModel(model="anthropic/..."))
```

---

### 🎨 Practice Project 4: Model Comparison Framework

**Objective:** Build a comprehensive model comparison system.

**Requirements:**
1. Same prompt to GPT-4o, GPT-5-nano, GPT-5, Claude, Gemini
2. Temperature experiments (0.0, 0.5, 1.0, 1.5)
3. Structured output validation
4. Cost/quality trade-off analysis
5. GPT-5 reasoning experiments
6. Performance benchmarking
7. Fallback chain (primary → backup → tertiary)

**Success Criteria:**
- Quantitative comparison across models
- Cost analysis per task type
- Recommendations for model selection

---

## 🔒 Phase 5: Safety, Context & Guardrails (Week 12-13)

### 📋 Learning Objectives

Master input/output validation, context management, and safety mechanisms.

### 🎯 Topics Covered

#### 5.1 Guardrails - Complete Implementation

**Input Guardrails:**
```python
from agents import (
    Agent, Runner, input_guardrail, GuardrailFunctionOutput,
    InputGuardrailTripwireTriggered, RunContextWrapper
)
from pydantic import BaseModel

class SafetyCheck(BaseModel):
    is_safe: bool
    reason: str
    confidence: float

safety_agent = Agent(
    name="Safety",
    instructions="Determine if input is safe",
    output_type=SafetyCheck
)

@input_guardrail
async def safety_check(
    ctx: RunContextWrapper,
    agent: Agent,
    input: str
) -> GuardrailFunctionOutput:
    result = await Runner.run(safety_agent, input, context=ctx.context)
    check = result.final_output_as(SafetyCheck)

    return GuardrailFunctionOutput(
        output_info=check,
        tripwire_triggered=not check.is_safe
    )

main_agent = Agent(
    name="Main",
    input_guardrails=[safety_check]
)

try:
    result = await Runner.run(main_agent, "user input")
except InputGuardrailTripwireTriggered as e:
    print(f"Input blocked: {e}")
```

**Guardrail Execution Modes:**
```python
from agents import InputGuardrail

# Blocking mode (DEFAULT) - Runs BEFORE agent
# Prevents token usage if guardrail trips
guardrail_blocking = InputGuardrail(
    guardrail_function=safety_check,
    run_in_parallel=False  # Block agent execution
)

# Parallel mode - Agent and guardrail run simultaneously
# Agent may start processing before guardrail completes
guardrail_parallel = InputGuardrail(
    guardrail_function=safety_check,
    run_in_parallel=True
)

agent = Agent(input_guardrails=[guardrail_blocking])
```

**Output Guardrails:**
```python
from agents import output_guardrail, OutputGuardrailTripwireTriggered

class ContentPolicy(BaseModel):
    has_pii: bool
    has_prohibited_content: bool

@output_guardrail
async def content_filter(
    ctx: RunContextWrapper,
    agent: Agent,
    output: str
) -> GuardrailFunctionOutput:
    result = await Runner.run(policy_agent, output, context=ctx.context)
    policy = result.final_output_as(ContentPolicy)

    return GuardrailFunctionOutput(
        output_info=policy,
        tripwire_triggered=policy.has_pii or policy.has_prohibited_content
    )

agent = Agent(output_guardrails=[content_filter])

try:
    result = await Runner.run(agent, "Generate response")
except OutputGuardrailTripwireTriggered:
    print("Output blocked by policy")
```

**Realtime Guardrails:**
```python
from agents.realtime import RealtimeAgent
from agents.guardrail import OutputGuardrail

def sensitive_data_check(context, agent, output):
    return GuardrailFunctionOutput(
        tripwire_triggered="password" in output.lower(),
        output_info=None
    )

realtime_agent = RealtimeAgent(
    name="Voice Agent",
    output_guardrails=[
        OutputGuardrail(guardrail_function=sensitive_data_check)
        # Runs periodically with 100-char debouncing
    ]
)
```

---

#### 5.2 Context Management - Deep Dive

**Basic Context:**
```python
from dataclasses import dataclass
from agents import Agent, RunContextWrapper, Runner, function_tool

@dataclass
class UserContext:
    user_id: str
    name: str
    tier: str
    preferences: dict

@function_tool
async def get_recommendations(
    ctx: RunContextWrapper[UserContext]
) -> list[str]:
    """Get personalized recommendations."""
    user = ctx.context
    return fetch_recommendations(user.user_id, user.preferences)

# Type-safe agent with generic context
agent = Agent[UserContext](
    name="Assistant",
    tools=[get_recommendations]
)

# Run with context
user_ctx = UserContext(
    user_id="123",
    name="Alice",
    tier="premium",
    preferences={"genre": "sci-fi"}
)

result = await Runner.run(agent, "Recommend books", context=user_ctx)
```

**Tool Context (Metadata Access):**
```python
from agents.tool_context import ToolContext

@function_tool
def debug_tool(ctx: ToolContext[UserContext], param: str) -> str:
    print(f"Tool: {ctx.tool_name}")
    print(f"Call ID: {ctx.tool_call_id}")
    print(f"Raw args: {ctx.tool_arguments}")
    print(f"User: {ctx.run_context.context.name}")
    return "Done"
```

**Dynamic Instructions with Context:**
```python
def dynamic_instructions(
    agent: Agent,
    context: RunContextWrapper[UserContext]
) -> str:
    user = context.context
    return f"""You are {agent.name}.
    User: {user.name} ({user.tier} tier)
    Preferences: {user.preferences}
    Provide personalized assistance."""

agent = Agent[UserContext](
    name="Assistant",
    instructions=dynamic_instructions
)
```

**Critical Constraint:**
> **LLMs ONLY see conversation history!** To make data available to the LLM, include it in:
> - Agent instructions (static or dynamic)
> - Message history
> - Tool call results

---

### 🎨 Practice Project 5: Secure Chatbot

**Objective:** Build a production-ready chatbot with comprehensive safety.

**Requirements:**
1. Input guardrails: Block jailbreak attempts, PII requests, harmful content
2. Output guardrails: Filter PII, secrets, inappropriate responses
3. Blocking vs parallel mode comparison
4. Context-based personalization
5. Dynamic instructions with user data
6. Realtime guardrails for voice version

**Success Criteria:**
- Robust safety across all inputs
- Context-aware responses
- No PII leakage
- Performance optimized (blocking when needed)

---

## 🎙️ Phase 6: Voice & Realtime (Week 14-16)

### 📋 Learning Objectives

Master BOTH voice systems: Voice Pipeline (STT→Agent→TTS) AND Realtime Agents (WebSocket).

### 🎯 Topics Covered

#### 6.1 Voice Pipeline (Speech → Agent → Speech)

**CRITICAL**: Voice Pipeline ≠ Realtime Agents!

**Voice Pipeline Architecture:**
```
Audio Input → Transcribe (STT) → Agent/Workflow → TTS → Audio Output
```

**Basic Setup:**
```python
import asyncio
import numpy as np
import sounddevice as sd
from agents import Agent, function_tool
from agents.voice import (
    VoicePipeline,
    SingleAgentVoiceWorkflow,
    AudioInput
)

@function_tool
def get_weather(city: str) -> str:
    return f"Weather in {city} is sunny"

agent = Agent(
    name="Assistant",
    tools=[get_weather],
    instructions="You are a voice assistant"
)

async def main():
    # Create pipeline
    pipeline = VoicePipeline(
        workflow=SingleAgentVoiceWorkflow(agent)
    )

    # Simulate 3 seconds of audio (24kHz mono PCM16)
    buffer = np.zeros(24000 * 3, dtype=np.int16)
    audio_input = AudioInput(buffer=buffer)

    # Run pipeline
    result = await pipeline.run(audio_input)

    # Play output audio
    player = sd.OutputStream(samplerate=24000, channels=1, dtype=np.int16)
    player.start()

    async for event in result.stream():
        if event.type == "voice_stream_event_audio":
            player.write(event.data)
        elif event.type == "voice_stream_event_lifecycle":
            print(f"Lifecycle: {event.event}")
        elif event.type == "voice_stream_event_error":
            print(f"Error: {event.error}")

asyncio.run(main())
```

**StreamedAudioInput (For Live Microphone):**
```python
from agents.voice import StreamedAudioInput

# For live microphone input
audio_input = StreamedAudioInput()

# Add audio chunks as they arrive
audio_input.add_chunk(audio_data)

# Signal end of input
audio_input.finish()

result = await pipeline.run(audio_input)
```

**VoicePipelineConfig:**
```python
from agents.voice import VoicePipelineConfig

config = VoicePipelineConfig(
    trace_include_sensitive_audio_data=False  # Disable audio in traces
)

pipeline = VoicePipeline(
    workflow=SingleAgentVoiceWorkflow(agent),
    config=config
)
```

---

#### 6.2 Realtime Agents (Low-Latency WebSocket)

**Realtime Architecture:**
```
User Speech ←→ WebSocket ←→ OpenAI Realtime API ←→ Agent
```

**Basic Setup:**
```python
import asyncio
from agents.realtime import RealtimeAgent, RealtimeRunner
from agents import function_tool

@function_tool
def book_appointment(date: str, time: str) -> str:
    return f"Booked for {date} at {time}"

agent = RealtimeAgent(
    name="Assistant",
    instructions="You are a voice assistant. Be conversational.",
    tools=[book_appointment]
)

async def main():
    runner = RealtimeRunner(
        starting_agent=agent,
        config={
            "model_settings": {
                "model_name": "gpt-realtime",
                "voice": "ash",  # alloy, echo, fable, onyx, nova, shimmer
                "modalities": ["audio"],  # or ["text", "audio"]
                "input_audio_format": "pcm16",
                "output_audio_format": "pcm16",
                "input_audio_transcription": {
                    "model": "gpt-4o-mini-transcribe"
                },
                "turn_detection": {
                    "type": "semantic_vad",
                    "interrupt_response": True
                }
            }
        }
    )

    session = await runner.run()

    async with session:
        async for event in session:
            if event.type == "agent_start":
                print(f"Agent started: {event.agent.name}")
            elif event.type == "tool_start":
                print(f"Tool: {event.tool.name}")
            elif event.type == "audio":
                # Stream to speaker
                pass
            elif event.type == "audio_interrupted":
                print("Interrupted!")
                # Flush audio buffer
            elif event.type == "error":
                print(f"Error: {event.error}")

asyncio.run(main())
```

**Realtime Handoffs:**
```python
from agents.realtime import RealtimeAgent, realtime_handoff

billing = RealtimeAgent(
    name="Billing",
    instructions="Handle billing inquiries"
)

support = RealtimeAgent(
    name="Support",
    instructions="Handle technical support"
)

main = RealtimeAgent(
    name="Main",
    instructions="Route to specialists",
    handoffs=[
        realtime_handoff(billing, tool_description="Transfer to billing"),
        realtime_handoff(support, tool_description="Transfer to support")
    ]
)
```

**SIP Integration (Phone Calls):**
```python
from agents.realtime import RealtimeRunner
from agents.realtime.openai_realtime import OpenAIRealtimeSIPModel

runner = RealtimeRunner(
    starting_agent=agent,
    model=OpenAIRealtimeSIPModel()
)

async with await runner.run(
    model_config={
        "call_id": call_id_from_webhook,
        "initial_model_settings": {
            "turn_detection": {
                "type": "semantic_vad",
                "interrupt_response": True
            }
        }
    }
) as session:
    async for event in session:
        # Process call events
        pass
```

---

### 🎨 Practice Project 6: Voice Systems

**Part A: Voice Pipeline Assistant**
- Microphone capture
- Agent with tools (weather, calendar)
- Speaker playback
- Event logging

**Part B: Realtime Phone Support**
- Main agent with handoffs
- SIP integration (simulated)
- Tool calls for account lookup
- Interruption handling

**Success Criteria:**
- Clear understanding of Voice Pipeline vs Realtime
- Both systems working independently
- Proper audio handling

---

## 💾 Phase 7: Sessions & State Management (Week 17-19)

### 📋 Learning Objectives

Master ALL 7+ session types and conversation state management strategies.

### 🎯 Topics Covered

#### 7.1 Session Types - Complete Guide

**1. SQLiteSession (Basic)**
```python
from agents import SQLiteSession

# In-memory (temporary)
session = SQLiteSession("user_123")

# File-based (persistent)
session = SQLiteSession("user_123", "conversations.db")

result = await Runner.run(agent, "Hello", session=session)
# History automatically saved and loaded
```

**2. AdvancedSQLiteSession (Branching + Analytics)**
```python
from agents.extensions.memory import AdvancedSQLiteSession

session = AdvancedSQLiteSession(
    session_id="user_123",
    db_path="advanced.db",
    create_tables=True
)

# Store usage data
result = await Runner.run(agent, "Query", session=session)
await session.store_run_usage(result)  # IMPORTANT!

# Create conversation branch from turn 2
branch_id = await session.create_branch_from_turn(
    turn_number=2,
    branch_name="alternate_path"
)

# Switch branches
await session.switch_to_branch("main")

# List all branches
branches = await session.list_branches()

# Query conversation
turns = await session.get_conversation_turns()
matching = await session.find_turns_by_content("weather")
by_turns = await session.get_conversation_by_turns()

# Usage analytics
usage = await session.get_total_usage()
print(f"Total tokens: {usage['total_tokens']}")
```

**3. RedisSession (Distributed)**
```python
from agents.extensions.memory import RedisSession

# From URL
session = RedisSession.from_url(
    session_id="user_123",
    url="redis://localhost:6379/0"
)

# With custom client
import redis.asyncio as redis
client = redis.Redis(host="...", port=6379, password="...")
session = RedisSession(session_id="user_123", redis_client=client)
```

**4. SQLAlchemySession (Database-agnostic)**
```python
from agents.extensions.memory import SQLAlchemySession
from sqlalchemy.ext.asyncio import create_async_engine

engine = create_async_engine("postgresql+asyncpg://user:pass@localhost/db")

session = SQLAlchemySession(
    session_id="user_123",
    engine=engine,
    create_tables=True
)
```

**5. DaprSession (Cloud-native)**
```python
from agents.extensions.memory import DaprSession

session = DaprSession.from_address(
    session_id="user_123",
    store_name="statestore",
    dapr_http_port=3500
)
```

**6. OpenAIConversationsSession (OpenAI-hosted)**
```python
from agents import OpenAIConversationsSession

# New conversation
session = OpenAIConversationsSession()

# Resume existing
session = OpenAIConversationsSession(conversation_id="conv_abc123")
```

**7. EncryptedSession (Wrapper)**
```python
from agents.extensions.memory import EncryptedSession
from agents import SQLiteSession

underlying = SQLiteSession("user_123", "db.sqlite")

session = EncryptedSession(
    session_id="user_123",
    underlying_session=underlying,
    encryption_key="secret-key-256-bit"  # Uses HKDF
)
```

---

#### 7.2 Server-Managed Conversations (Responses API Only)

**Method 1: conversation_id**
```python
from openai import AsyncOpenAI

client = AsyncOpenAI()

async def server_managed():
    # Create conversation on server
    conversation = await client.conversations.create()
    conv_id = conversation.id

    while True:
        user_input = input("You: ")
        result = await Runner.run(
            agent,
            user_input,
            conversation_id=conv_id  # Server manages history
        )
        print(f"Agent: {result.final_output}")
```

**Method 2: previous_response_id**
```python
async def response_chaining():
    previous_response_id = None

    while True:
        user_input = input("You: ")
        result = await Runner.run(
            agent,
            user_input,
            previous_response_id=previous_response_id,
            auto_previous_response_id=True
        )
        previous_response_id = result.last_response_id
        print(f"Agent: {result.final_output}")
```

---

#### 7.3 Custom Session Implementation

```python
from agents.memory.session import SessionABC
from typing import List

class MyCustomSession(SessionABC):
    def __init__(self, session_id: str):
        self.session_id = session_id
        self.storage = {}

    async def get_items(self, limit: int | None = None):
        items = self.storage.get(self.session_id, [])
        return items[-limit:] if limit else items

    async def add_items(self, items: List[dict]):
        if self.session_id not in self.storage:
            self.storage[self.session_id] = []
        self.storage[self.session_id].extend(items)

    async def pop_item(self):
        if self.session_id in self.storage and self.storage[self.session_id]:
            return self.storage[self.session_id].pop()
        return None

    async def clear_session(self):
        self.storage.pop(self.session_id, None)

# Use it
session = MyCustomSession("user_123")
result = await Runner.run(agent, "Hello", session=session)
```

---

### 🎨 Practice Project 7: Multi-Backend Session Manager

**Objective:** Build a session management system supporting multiple backends.

**Requirements:**
1. SQLite for local development
2. Redis for production
3. AdvancedSQLiteSession with branching for debugging
4. EncryptedSession for PII protection
5. Migration tool between backends
6. Session analytics dashboard
7. Custom MongoDB session implementation

**Success Criteria:**
- Seamless backend switching
- Conversation branching working
- Data encryption at rest
- Migration without data loss

---

## 📊 Phase 8: Streaming & Results (Week 20)

### 📋 Learning Objectives

Master streaming responses and result processing.

### 🎯 Topics Covered

#### 8.1 Streaming - Complete Guide

**Token-by-Token Streaming:**
```python
from openai.types.responses import ResponseTextDeltaEvent

result = Runner.run_streamed(agent, "Tell me a story")

async for event in result.stream_events():
    if event.type == "raw_response_event":
        if isinstance(event.data, ResponseTextDeltaEvent):
            print(event.data.delta, end="", flush=True)
```

**Item-Level Streaming:**
```python
from agents import ItemHelpers

result = Runner.run_streamed(agent, "What's the weather?")

async for event in result.stream_events():
    if event.type == "run_item_stream_event":
        if event.item.type == "message_output_item":
            text = ItemHelpers.text_message_output(event.item)
            print(f"Message: {text}")
        elif event.item.type == "tool_call_item":
            print(f"Calling tool: {event.item.name}")
        elif event.item.type == "tool_call_output_item":
            print(f"Tool result: {event.item.output}")
    elif event.type == "agent_updated_stream_event":
        print(f"Handed off to: {event.new_agent.name}")
```

---

#### 8.2 RunResult - Complete Understanding

```python
result = await Runner.run(agent, "Query")

# Final output
print(result.final_output)
typed = result.final_output_as(OutputType)

# Agent info
print(result.current_agent.name)
print(result.last_agent.name)

# Conversation history
input_list = result.to_input_list()

# New items from this run
for item in result.new_items:
    print(item)

# Usage metrics
usage = result.context_wrapper.usage
print(f"Requests: {usage.requests}")
print(f"Input tokens: {usage.input_tokens}")
print(f"Output tokens: {usage.output_tokens}")
print(f"Total tokens: {usage.total_tokens}")

# Response chaining
response_id = result.last_response_id
```

---

### 🎨 Practice Project 8: Streaming Dashboard

**Objective:** Build a real-time streaming UI.

**Requirements:**
1. Token-by-token display
2. Tool call progress indicators
3. Agent transition animations
4. Error handling mid-stream
5. Usage metrics live tracking
6. Export conversation to JSON/CSV

**Success Criteria:**
- Smooth streaming UX
- Real-time updates
- Proper error handling
- Analytics integration

---

## 🧪 Phase 9: Testing, Tracing & Debugging (Week 21-22)

### 📋 Learning Objectives

Master testing, tracing architecture, and production debugging.

### 🎯 Topics Covered

#### 9.1 Tracing Architecture

**Tracing Stack:**
```
Your Code
    ↓
TraceProvider (global)
    ↓
BatchTraceProcessor (batches spans)
    ↓
BackendSpanExporter (sends to OpenAI)
    ↓
OpenAI Traces Dashboard
```

**Configuration:**
```python
from agents import (
    trace,
    set_tracing_disabled,
    set_tracing_export_api_key,
    RunConfig
)

# Disable globally
set_tracing_disabled(True)

# Custom trace API key
set_tracing_export_api_key("sk-...")

# Per-run configuration
config = RunConfig(
    tracing_disabled=False,
    trace_include_sensitive_data=True,
    workflow_name="My Workflow",
    trace_id="custom-id",
    group_id="session-123",
    trace_metadata={"user": "alice"}
)
```

**Grouping Traces:**
```python
# Single trace for multiple runs
with trace("Multi-step Workflow") as my_trace:
    result1 = await Runner.run(agent1, "Step 1")
    result2 = await Runner.run(agent2, f"Step 2: {result1.final_output}")
```

---

#### 9.2 Testing Strategies

**Unit Testing:**
```python
import pytest
from agents import function_tool

@function_tool
def calculate(x: int, y: int) -> int:
    return x + y

@pytest.mark.asyncio
async def test_calculate():
    result = calculate.invoke_direct(5, 3)
    assert result == 8
```

**Integration Testing:**
```python
@pytest.mark.asyncio
async def test_agent():
    agent = Agent(name="Test", tools=[calculate])
    result = await Runner.run(agent, "What is 5 + 3?")
    assert "8" in result.final_output
```

**Exception Testing:**
```python
from agents.exceptions import MaxTurnsExceeded

@pytest.mark.asyncio
async def test_max_turns():
    with pytest.raises(MaxTurnsExceeded):
        await Runner.run(agent, "query", max_turns=1)
```

---

#### 9.3 Exception Hierarchy

```python
from agents.exceptions import (
    AgentsException,          # Base
    UserError,                # Your code error
    ModelBehaviorError,       # LLM error
    MaxTurnsExceeded,         # Loop limit
    InputGuardrailTripwireTriggered,
    OutputGuardrailTripwireTriggered
)

try:
    result = await Runner.run(agent, "Query", max_turns=5)
except MaxTurnsExceeded:
    # Handle loop limit
    pass
except InputGuardrailTripwireTriggered:
    # Handle blocked input
    pass
except ModelBehaviorError:
    # Handle LLM errors
    pass
```

---

### 🎨 Practice Project 9: Testing & Monitoring

**Objective:** Build comprehensive testing and monitoring.

**Requirements:**
1. Unit tests for all tools
2. Integration tests for agents
3. Snapshot tests for outputs
4. Exception handling tests
5. Comprehensive tracing setup
6. Debug logging analysis
7. Monitoring dashboard

**Success Criteria:**
- >90% test coverage
- All exceptions handled
- Production-ready tracing

---

## 🚀 Phase 10: Advanced & Production (Week 23-24)

### 📋 Learning Objectives

Master lifecycle hooks, production best practices, and advanced patterns.

### 🎯 Topics Covered

#### 10.1 Lifecycle Hooks

```python
from agents import AgentHooks, RunHooks

class CustomAgentHooks(AgentHooks):
    async def on_agent_start(self, context, agent):
        print(f"Starting: {agent.name}")

    async def on_agent_end(self, context, agent, output):
        print(f"Tokens: {context.usage.total_tokens}")

    async def on_tool_call(self, context, agent, tool_call):
        print(f"Calling: {tool_call.name}")

agent = Agent(name="Agent", hooks=CustomAgentHooks())
```

---

#### 10.2 Production Best Practices

**Security:**
```python
# Never commit API keys
api_key = os.getenv("OPENAI_API_KEY")

# Use encrypted sessions
session = EncryptedSession(...)

# Filter sensitive data
config = RunConfig(trace_include_sensitive_data=False)

# Disable tool logging
os.environ["OPENAI_AGENTS_DONT_LOG_TOOL_DATA"] = "1"
```

**Cost Optimization:**
```python
# Cheap models for triage
triage = Agent(model="gpt-5-nano")
analysis = Agent(model="gpt-5")

# Limit turns
await Runner.run(agent, "Query", max_turns=3)

# Track costs
cost = calculate_cost(usage.total_tokens, model="gpt-5")
```

**Scalability:**
```python
# Redis for distributed sessions
session = RedisSession.from_url(user_id, "redis://...")

# Parallel execution
results = await asyncio.gather(
    Runner.run(agent1, "Task 1"),
    Runner.run(agent2, "Task 2")
)
```

---

### 🎨 Practice Project 10: Production System

**Objective:** Deploy a production-ready agent system.

**Requirements:**
1. Security: API key management, encrypted sessions
2. Cost tracking and optimization
3. Redis for distributed sessions
4. Comprehensive monitoring
5. Error handling and retries
6. Load testing
7. CI/CD pipeline

**Success Criteria:**
- Production deployment
- Cost optimized
- Scalable architecture
- Monitoring in place

---

## 🎓 Capstone Project (Week 25-28)

### Enterprise AI Assistant Platform

**Full Requirements:**

1. **Multi-tenant Architecture**
   - User authentication and isolation
   - Encrypted session storage
   - Per-user usage tracking

2. **Multiple Specialized Agents**
   - Triage, sales, support, engineering, legal
   - Manager agents coordinating sub-agents
   - Dynamic routing with structured outputs

3. **Advanced Features**
   - Voice Pipeline AND Realtime interfaces
   - MCP integration (CRM, knowledge base, calendar)
   - Comprehensive guardrails
   - AdvancedSQLiteSession with branching

4. **Production Infrastructure**
   - Redis for distributed sessions
   - Full tracing and monitoring
   - Cost tracking and optimization
   - Temporal integration for approvals

5. **User Interface**
   - Web chat with streaming
   - Voice input/output
   - Conversation history
   - Admin dashboard

---

## ✅ Complete Mastery Checklist

### Foundations
- [ ] Understand Responses API vs Chat Completions API
- [ ] Master agent loop mechanics
- [ ] Configure all Agent parameters
- [ ] Use development tools (run_demo_loop, draw_graph)

### Tools
- [ ] Create function tools with error handling
- [ ] Implement all tool behaviors
- [ ] Use built-in tools (Shell, Search)
- [ ] Master MCP integration (approval flows, prompts)

### Multi-Agent
- [ ] Design handoff workflows
- [ ] Implement all orchestration patterns
- [ ] Use recommended prompts
- [ ] Configure input filters

### Models
- [ ] Use OpenAI models (GPT-4o, GPT-5)
- [ ] Integrate Claude, Gemini via LiteLLM
- [ ] Configure structured outputs
- [ ] Optimize model selection

### Safety
- [ ] Implement input guardrails (blocking/parallel)
- [ ] Implement output guardrails
- [ ] Master context management
- [ ] Use dynamic instructions

### Voice
- [ ] Build Voice Pipeline applications
- [ ] Build Realtime voice applications
- [ ] Understand Voice Pipeline vs Realtime
- [ ] Implement SIP integration

### Sessions
- [ ] Use SQLite, Advanced, Redis, Dapr, OpenAI sessions
- [ ] Implement conversation branching
- [ ] Use server-managed conversations
- [ ] Create custom session backends

### Streaming
- [ ] Stream token-by-token
- [ ] Stream item-level events
- [ ] Process RunResults
- [ ] Track usage metrics

### Testing
- [ ] Write comprehensive tests
- [ ] Configure tracing
- [ ] Handle all exceptions
- [ ] Use lifecycle hooks

### Production
- [ ] Deploy securely
- [ ] Optimize costs
- [ ] Scale with Redis
- [ ] Monitor in production

---

## 📚 Resources

### Official Documentation
- [OpenAI Agents SDK GitHub](https://github.com/openai/openai-agents-python)
- [OpenAI Platform Docs](https://platform.openai.com)
- [Traces Dashboard](https://platform.openai.com/traces)

### Community
- [GitHub Issues](https://github.com/openai/openai-agents-python/issues)
- [GitHub Discussions](https://github.com/openai/openai-agents-python/discussions)

### Tools
- [Context7](https://context7.com) - SDK Documentation Search
- [LiteLLM](https://litellm.ai) - Multi-provider Support

---

## 🤝 Contributing

This is a learning roadmap. If you find errors or have suggestions:

1. Open an issue
2. Submit a pull request
3. Share your progress

---

## 📝 License

MIT License - Feel free to use this roadmap for your learning journey.

---

## 🌟 Star This Repository

If this roadmap helps you master the OpenAI Agents SDK, please star the repository!

---

**Built with meticulous research and validation via Context7**

**Timeline**: 25-28 weeks | **Outcome**: Production-ready expertise

🎯 **Start your mastery journey today!**
