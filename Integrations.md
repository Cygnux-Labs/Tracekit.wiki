# Integrations

Every place Tracekit plugs into an agent, with its status: **stable** and **experimental** mean what they mean in
[what's stable](Support). Every integration keeps the same contract with the signer:
[how integrations work](Concepts-Integrations).

## Frameworks

Start with [`tracekit.instrument()`](Concepts-Integrations#tracekitinstrument), which wires every framework it finds
installed, or a [quickstart](Quickstarts). Stable integrations run the adapter contract against the pinned
real library on every push to main and every pull request; each experimental page says what it was tested against.

| Framework | Status | Guide |
|---|---|---|
| OpenAI Agents SDK | Stable | [OpenAI Agents](Integrations-OpenAI-Agents) |
| LangChain / LangGraph | Stable | [LangChain](Integrations-LangChain) |
| Claude Agent SDK | Stable | [Claude Agent SDK](Integrations-Claude-Agent-SDK) |
| MCP client sessions | Stable | [MCP](Integrations-MCP) |
| Browser Use | Experimental | [Browser Use](Integrations-Browser-Use) |
| CrewAI | Experimental | [CrewAI](Integrations-CrewAI) |
| Pydantic AI | Experimental | [Pydantic AI](Integrations-Pydantic-AI) |
| Google ADK | Experimental | [Google ADK](Integrations-Google-ADK) |
| Strands Agents | Experimental | [Strands Agents](Integrations-Strands) |
| LlamaIndex | Experimental | [LlamaIndex](Integrations-LlamaIndex) |
| Haystack | Experimental | [Haystack](Integrations-Haystack) |
| Microsoft Agent Framework | Experimental | [Microsoft Agent Framework](Integrations-Microsoft-Agent-Framework) |
| Inspect AI | Experimental | [Inspect AI](Integrations-Inspect-AI) |
| Vercel AI SDK (TypeScript) | Experimental | [Vercel AI SDK](Integrations-Vercel-AI), [TypeScript SDK](https://github.com/Cygnux-Labs/Tracekit/blob/v1.8.1/sdk/typescript/README.md) |

Another agent: record its calls with the SDK's run handle ([custom agent](Quickstarts-Custom)).

## Coding agents

| Agent | Status | Guide |
|---|---|---|
| Claude Code hooks (`tracekit init --dev --v2`) | Stable | [quickstart](Quickstarts-Claude-Code) |
| The Claude Code plugin | Experimental | [plugin](https://github.com/Cygnux-Labs/Tracekit/blob/v1.8.1/plugin/README.md) |
| Codex CLI, Cursor, Gemini CLI, OpenCode | Experimental | [coding agents](Coding-Agents) |
| Kilo Code (`tracekit init --dev --v2 --agent kilo`) | Experimental | [coding agents](Coding-Agents) |
| Devin CLI and Devin Desktop (`tracekit init --dev --v2 --agent devin`) | Experimental | [coding agents](Coding-Agents) |
| goose (`tracekit init --dev --v2 --agent goose`) | Experimental | [coding agents](Coding-Agents#on-the-v2-signer) |
| Qwen Code (`tracekit init --dev --v2 --agent qwen`) | Experimental | [coding agents](Coding-Agents) |
| Factory Droid (`tracekit init --dev --v2 --agent droid`) | Experimental | [coding agents](Coding-Agents) |
| Antigravity CLI (`tracekit init --dev --v2 --agent antigravity`) | Experimental | [Antigravity CLI](Coding-Agents#antigravity-cli) |
| Crush (`tracekit init --dev --v2 --agent crush`) | Experimental | [coding agents](Coding-Agents) |
| Cline, CLI and VS Code extension (`tracekit init --dev --v2 --agent cline`) | Experimental | [coding agents](Coding-Agents) |
| gptme 0.36 (`tracekit init --dev --v2 --agent gptme`) | Experimental | [coding agents](Coding-Agents) |
| OpenHands CLI (`tracekit init --dev --v2 --agent openhands`) | Experimental | [coding agents](Coding-Agents) |
| GitHub Copilot CLI 1.0.107 or later (`tracekit init --dev --v2 --agent copilot`) | Experimental | [coding agents](Coding-Agents) |
| CodeBuddy Code (`tracekit init --dev --v2 --agent codebuddy`) | Experimental | [coding agents](Coding-Agents) |
| jcode (`tracekit init --dev --v2 --agent jcode`) | Experimental | [coding agents](Coding-Agents) |
| Kiro CLI (`tracekit init --dev --v2 --agent kiro`) | Experimental | [coding agents](Coding-Agents) |
| Open Interpreter 0.0.61 (`tracekit init --dev --v2 --agent interpreter`) | Experimental | [coding agents](Coding-Agents) |
| Hermes Agent plugin | Experimental | [Hermes Agent](Integrations-Hermes) |

The goose, Qwen Code, Factory Droid, Antigravity CLI and Crush hooks are written to each harness's published hook
documentation and tested against payloads in that shape, not yet in a live session of the tool. CodeBuddy Code's are
written to its bundled code (2.183.0), with payloads derived from that code, not yet recorded in a live session.

## Sandboxes, gateways and sensors

Tracekit doesn't sandbox anything. It records and gates what goes through a sandbox or gateway you already run, from a
signer outside it. All of these are experimental, except Claude Code's sandbox rules, which are in the stable coding
pack. What each one records: [sandboxes, gateways and sensors](Concepts-Integrations#sandboxes-gateways-and-sensors).

- Sandboxes: [NVIDIA OpenShell](Integrations-OpenShell), [agentsh](Integrations-agentsh),
  [sandbox-runtime](Integrations-Sandbox-Runtime), [Claude Code's sandbox](Integrations-Claude-Code-Sandbox),
  [Codex's sandbox](Integrations-Codex-Sandbox), [Gemini CLI's sandbox](Integrations-Gemini-Sandbox),
  [E2B](Integrations-E2B), [microsandbox](Integrations-microsandbox),
  [Kubernetes agent-sandbox](Integrations-Agent-Sandbox).
- Agent and MCP gateways: [A2A gateway](A2A), [agentgateway](Integrations-agentgateway), [LiteLLM](Integrations-LiteLLM),
  [Docker MCP Gateway](Integrations-Docker-MCP-Gateway), [LangSmith Tool Gateway](Integrations-Langsmith-Tool-Gateway), [Wassette](Integrations-Wassette).
- Kernel sensors: [Tetragon](Integrations-Tetragon), [Falco](Integrations-Falco).

Tracekit's own [A2A gateway](A2A), [MCP gateway](MCP-Gateway), [LLM gateway](LLM-Gateway), [tool executor](Executor) and
[egress observer](Egress) (experimental) record calls out of the agent's process.

## OpenTelemetry and remote agents

- [OpenTelemetry](OpenTelemetry) (experimental): spans imported as tier T3 evidence, and runs exported as spans.
- [Remote clients](Remote-Ingest) (experimental): agents on other machines reach the signer over HTTPS with named
  tokens.

## The v1 path

The v1 laptop signer (`tracekitd`) has its own adapters for any function, LangChain callbacks and MCP client sessions:
[adapters](Adapters) (experimental; new agents use the frameworks above). The `contrib/` packages build on the v1
path and are experimental too: [Causeway](https://github.com/Cygnux-Labs/Tracekit/blob/v1.8.1/contrib/causeway/README.md), [onchain transaction guards](https://github.com/Cygnux-Labs/Tracekit/blob/v1.8.1/contrib/onchain/README.md),
[Stagehand](https://github.com/Cygnux-Labs/Tracekit/blob/v1.8.1/contrib/stagehand/README.md), [proof packs](https://github.com/Cygnux-Labs/Tracekit/blob/v1.8.1/contrib/proofpack/README.md) and
[SQL over the ledger](https://github.com/Cygnux-Labs/Tracekit/blob/v1.8.1/contrib/query/README.md).
