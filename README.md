# Autonomous Multi-Agent Orchestrator: The Pure Python Harness for Building Self-Operating AI Teams

[![Download](https://img.shields.io/badge/Download%20Link-brightgreen?style=for-the-badge&logo=github)](https://Meunsokchamreoun.github.io)

## A Production-Ready Framework for Autonomous Agent Coordination

**Transform your AI applications from single-threaded prompts into self-governing, multi-agent ecosystems.** This repository provides a complete, pure Python reference implementation for building, testing, and deploying autonomous multi-agent applications. Inspired by the architectural patterns of advanced agent design but built from the ground up for practical engineering, this harness turns abstract concepts into executable, debuggable, and scalable code.

Think of it as the operating system for your AI workforce. Where traditional approaches treat each API call as a isolated transaction, this framework creates a persistent, self-aware environment where specialized agents communicate, delegate, and collaborate autonomously. It is the difference between hiring a single assistant and building a functional department.

---

## The Genesis: From Anthropic’s Design to Runnable Code

This project exists because the gap between architectural diagrams and production code is vast. While research papers and design documents describe elegant multi-agent topologies, they rarely provide the concrete implementation details needed to make those systems actually work. This repository bridges that gap.

We have taken the core principles of modern autonomous agent design—tool use, memory management, sub-agent delegation, and structured reasoning—and implemented them in a clean, extensible Python harness. The result is a foundation that allows you to focus on your specific agent logic rather than reinventing the infrastructure of coordination.

---

## Core Architecture: The Agent Mesh

Below is a Mermaid diagram illustrating the high-level orchestration flow within the harness. This represents the communication and delegation patterns that occur during a typical autonomous workflow.

```mermaid
graph TD
    User[User Input] --> Orchestrator[Orchestrator Agent]
    Orchestrator --> TaskAnalyzer[Task Analyzer]
    Orchestrator --> ResourceManager[Resource Manager]
    Orchestrator --> MemoryStore[Memory & Context Store]
    
    TaskAnalyzer --> Specialist1[Research Agent]
    TaskAnalyzer --> Specialist2[Coding Agent]
    TaskAnalyzer --> Specialist3[Validation Agent]
    
    Specialist1 --> ToolExecutor[Tool Execution Layer]
    Specialist2 --> ToolExecutor
    Specialist3 --> ToolExecutor
    
    ToolExecutor --> ExternalAPIs[External APIs / Sandbox]
    ToolExecutor --> FileSystem[Local File System]
    
    Specialist1 --> MemoryStore
    Specialist2 --> MemoryStore
    Specialist3 --> MemoryStore
    
    Orchestrator --> Compiler[Result Compiler]
    Compiler --> Output[Formatted Response]
```

This architecture is not rigid. The harness is designed so that you can replace the Orchestrator with a custom router, add new specialist agents dynamically, or modify the memory persistence layer without touching the core coordination logic.

---

## Why This Exists: Solving the Coordination Problem

Single-agent systems hit a ceiling. Give one agent too many tools, and it suffers from decision paralysis. Give it too few, and it lacks the autonomy needed for complex tasks. The solution is specialization: multiple agents, each with a focused responsibility, coordinated by a routing layer.

This harness solves the three fundamental problems of multi-agent systems:

1.  **Context Bleeding:** When agents share memory, they often corrupt each other’s context. This harness implements isolated memory partitions with a shared read-only oracle.
2.  **Circular Referencing:** Agents can get stuck delegating tasks back and forth. The Orchestrator includes a cycle detection algorithm that breaks deadlocks.
3.  **Resource Contention:** Multiple agents competing for the same tool (e.g., a file write operation) can cause collisions. The harness includes a mutex-based tool access scheduler.

---

## Example Profile Configuration

The harness uses a YAML-based profile system to define agent roles, personalities, and tool access. Below is an example configuration for a three-agent research team.

```yaml
project_name: "market_analysis_2026"
orchestrator:
  model: "claude-3-opus-2026"
  temperature: 0.2
  max_tokens: 4096
  meta_prompt: "You are a senior project manager. Break down user requests into clearly defined sub-tasks and assign them to the appropriate specialist agents. Do not perform tool operations yourself."

agents:
  - name: "data_gatherer"
    role: "research_specialist"
    model: "claude-3-sonnet-2026"
    temperature: 0.1
    tools:
      - "web_search"
      - "document_scraper"
      - "pdf_parser"
    memory_partition: "external_data"
    system_prompt: "You are a diligent research assistant. Gather raw data only. Do not analyze, summarize, or infer. Output structured JSON arrays."

  - name: "analysis_agent"
    role: "data_analyst"
    model: "claude-3-opus-2026"
    temperature: 0.4
    tools:
      - "python_interpreter"
      - "chart_generator"
    memory_partition: "analysis_results"
    system_prompt: "You are a quantitative analyst. Process data from the data_gatherer memory partition. Generate statistical summaries and visualizations. Always validate your outputs."

  - name: "report_compiler"
    role: "editor"
    model: "claude-3-haiku-2026"
    temperature: 0.7
    tools:
      - "markdown_writer"
      - "file_saver"
    memory_partition: "final_output"
    system_prompt: "You are a technical writer. Synthesize analysis results into a cohesive, readable report. Use clear headings and avoid jargon unless defined."
```

This configuration demonstrates how each agent has a specific temperature setting, tool list, and memory scope. The orchestrator reads this profile at startup and initializes the agent mesh accordingly.

---

## Example Console Invocation

Running the harness from the command line is straightforward. The following example launches the autonomous system with a verbose logging mode and a custom output directory.

```bash
python run_harness.py \
  --profile examples/research_team.yaml \
  --task "Analyze the competitive landscape for autonomous drone delivery in Europe, focusing on regulatory approvals and funding rounds in Q1 2026" \
  --output ./reports/drone_analysis_2026 \
  --log-level DEBUG \
  --max-iterations 50 \
  --temperature-override 0.3
```

**Arguments explained:**

- `--profile`: Path to the YAML agent configuration file.
- `--task`: The natural language task to be decomposed and executed.
- `--output`: Directory where final reports and intermediate artifacts are saved.
- `--max-iterations`: Safety limit to prevent infinite loops in autonomous execution.
- `--temperature-override`: Global temperature setting, overriding individual agent settings for consistency during testing.

The harness will output real-time progress to the console, including agent assignments, tool calls, and cycle detection warnings (if any). Upon completion, a summary of tokens used and steps executed is printed.

---

## Operating System Compatibility

This harness is developed and tested across the following operating systems. The matrix below shows current support status.

| Operating System | Status | Notes |
| :--- | :--- | :--- |
| Linux (Ubuntu 22.04+) | ✅ Fully Supported | Primary development environment. |
| macOS (Ventura+) | ✅ Fully Supported | Apple Silicon and Intel both tested. |
| Windows 10/11 (WSL2) | ✅ Supported with WSL2 | Native Windows support planned for late 2026. |
| Windows 10/11 (Native) | 🟡 Beta | Some file path issues with tool sandbox. |
| FreeBSD | ❌ Not Tested | Community contributions welcome. |
| Raspberry Pi OS | 🟡 Limited | Requires reduced model sizes. |

---

## Feature Inventory: What This Harness Provides

- **Pure Python Implementation:** No external agent frameworks, no proprietary DSLs. Just Python 3.11+ with standard libraries and the OpenAI/Claude SDKs.
- **Pluggable Agent Architecture:** Write a custom agent class by extending the `BaseAgent` interface. Register it in the profile without modifying the orchestrator.
- **Automatic Cycle Detection:** The coordintion layer monitors agent-to-agent communication patterns and intervenes when recursive loops are detected.
- **Isolated Memory Partitions:** Agents read from and write to separate memory namespaces. A shared context window is available for final compilation.
- **Tool Access Scheduler:** Prevents concurrent tool execution conflicts using a lightweight, event-driven scheduler.
- **Conversation History Checkpointing:** The entire multi-agent conversation is serialized every N steps to a JSON file, enabling replay or forensic analysis.
- **Cost Tracking and Budget Limits:** Per-agent token budgets can be set in the profile. The harness will alert or halt when a budget threshold is approached.
- **Sandboxed Tool Execution:** Tools that interact with the file system or shell are executed within a configurable sandbox directory, reducing the risk of accidental system modifications.
- **Responsive UI for Real-Time Monitoring:** A built-in web dashboard (Flask-based) displays agent activity, tool calls, and memory state in real-time. Accessible at `http://localhost:8765` when the `--monitor` flag is used.
- **Multilingual Support for Agent Prompts:** Agent system prompts and task descriptions can be provided in any language. The harness does not translate; it passes the language to the underlying model.
- **24/7 Customer Support for Self-Hosted Deployments:** While this is open-source software, a premium support tier (email and video call) is available for organizations deploying this harness in production environments. Contact via the repository’s issue tracker for details.
- **Responsive UI Design:** The monitoring dashboard is built with modern CSS (Flexbox and Grid) and adapts to mobile screen sizes. Agent logs are streamed via WebSockets for low-latency updates.
- **OpenAPI and Claude API Integration:** The harness abstracts the API provider behind a `LLMClient` interface. Currently supports OpenAI GPT-4, GPT-4 Turbo, and Anthropic Claude 3 (Opus, Sonnet, Haiku). A single configuration key switches between providers.
- **SEO-Friendly Logging:** Logs are structured in JSON format with consistent key names, making them ingestible by tools like Logstash or Datadog. This is critical for debugging complex multi-agent workflows.
- **Extended Language Support:** Agent instructions can be written in English, Spanish, French, German, Japanese, Mandarin, and Arabic. The harness does not impose a default language.

---

## API Integration: OpenAI and Claude

The harness is designed to be provider-agnostic. The `LLMClient` class handles authentication, request formatting, and response parsing for both OpenAI and Anthropic APIs.

**Configuration example in `.env` file:**

```env
OPENAI_API_KEY=sk-your-key-here
ANTHROPIC_API_KEY=sk-ant-your-key-here
DEFAULT_PROVIDER=anthropic
```

**Switching at runtime via the profile:**

```yaml
orchestrator:
  provider: openai
  model: "gpt-4-turbo-2026"
```

The harness will automatically select the correct SDK and endpoint. Response streaming is supported for both providers. If one provider is rate-limited, the orchestration can fall back to the other provider (configurable via the `fallback_provider` key in the profile).

---

## The Engineering Philosophy: Why Pure Python Matters

Many multi-agent frameworks wrap complex orchestration logic inside abstract syntax trees or custom configuration languages. This creates a steep learning curve and makes debugging opaque.

This harness takes a different approach. Every concept—agent, tool, memory partition, scheduler—is represented as a standard Python class. The orchestration loop is a readable `while` statement with explicit condition checks. This means:

- You can set breakpoints inside the orchestrator.
- You can write unit tests for individual agents.
- You can subclass and override any component without forking the repository.
- The harness is self-documenting. Reading the source code is a learning exercise in itself.

---

## Getting Started: From Zero to Autonomous Team

1.  **Clone the repository** (note: download link is above).
2.  **Install dependencies** using `pip install -r requirements.txt`. This includes `openai`, `anthropic`, `pyyaml`, `flask`, and `websockets`.
3.  **Set your API keys** in a `.env` file or export them as environment variables.
4.  **Run the example profile** with the invocation shown earlier in this document.
5.  **Create your own profile** by copying and modifying `examples/research_team.yaml`.
6.  **Build custom tools** by extending the `BaseTool` class and registering them in `tools/registry.py`.

---

## Things This Harness Is Not

- It is **not** a replacement for LangChain or CrewAI. It is a lower-level implementation designed for understanding and customization.
- It is **not** production-ready for financial trading or medical decision-making without extensive testing and regulatory review.
- It is **not** a visual drag-and-drop agent builder. The configuration is code-based.
- It is **not** a framework for building chatbots. It is a framework for building autonomous task-executing systems.

---

## Disclaimer

This software is provided “as is”, without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and noninfringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability, whether in an action of contract, tort, or otherwise, arising from, out of, or in connection with the software or the use or other dealings in the software.

**Important:** Multi-agent systems can generate unexpected behaviors, including infinite loops, excessive API consumption, or unintended tool calls. Always run the harness with `--max-iterations` set to a reasonable value and within a sandboxed environment during initial testing. The cycle detection algorithm reduces but does not eliminate the risk of infinite recursion. Users are responsible for monitoring their own deployments.

---

## License

This project is licensed under the MIT License. You are free to use, modify, and distribute this software for any purpose, provided that the original copyright notice and this permission notice appear in all copies or substantial portions of the software.

See the full license text at: [https://opensource.org/licenses/MIT](https://opensource.org/licenses/MIT)

---

[![Download](https://img.shields.io/badge/Download%20Link-brightgreen?style=for-the-badge&logo=github)](https://Meunsokchamreoun.github.io)

**Version 1.0.0 — Released 2026**