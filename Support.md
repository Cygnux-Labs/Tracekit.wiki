# What's stable

Tracekit has a small stable core and a larger set of experimental surfaces. Both ship in the same package.

**Stable** means it is tested end to end on every push to main and every pull request, and hardened first.

**Experimental** means it works and is tested, but it may change between releases and gets less hardening. Each
experimental command or server prints one line to stderr when it starts, and its `--help` ends with that line. Anything not listed as stable is
experimental.

## Stable core

| Surface | What it covers |
|---|---|
| v2 signer, dev mode | `tracekit.instrument()`, `tracekit up/down/last`, `tracekit signer serve --dev`, file storage |
| v2 signer, system mode on Linux | `tracekit init --v2 --user AGENT` as root ([laptop system mode](Deploy#laptop-system-mode)): the signer as its own OS user, file storage, uid and token callers |
| Python SDK | `tracekit.sdk` (`RunHandle`) and `tracekit.instrument()` |
| Framework integrations | OpenAI Agents SDK, LangChain / LangGraph, Claude Agent SDK, MCP client wrapping: each runs the adapter contract against the pinned real library on every push to main and every pull request |
| Claude Code hooks (v2) | `tracekit init --dev --v2` and system mode's hooks |
| Policy v2 | the engine, `tracekit policy compile/lint`, the shipped packs (`tracekit/policy2/packs/`), `ask` approvals from the command line (`tracekit approvals`) |
| Bundles | `tracekit export --v2`, evidence format v2 |
| Verifiers | `tracekit verify` (v2, and v1 bundles with the frozen v1 verifier) and the TypeScript verifier (`sdk/typescript/src/verify/`) |
| `tracekit view` | the laptop viewer |
| `tracekit doctor` | setup checks |

## Experimental

| Surface | Docs |
|---|---|
| `tracekit why`: investigation, replay, signed findings | [why](Tracekit-Why) |
| `tracekit graph`: graph and report built from v2 bundles | [graph](Graph) |
| `tracekit report`: a week of a signer's store on one page, as text or JSON | [viewer](Viewer#weekly-report) |
| `tracekit audit`: the transcripts of the agents in [audit's readers table](Audit#what-it-reads) replayed through the policy, read-only and not a record | [audit](Audit) |
| `tracekit tips`: the viewer's TIPS page as text or JSON | [viewer](Viewer#tracekit-tips) |
| Model receipts: the coding-agent hooks' receipts of the weights files a call wrote, and `tracekit verify-model` | [coding agents](Coding-Agents#weights-files-a-call-wrote) |
| Detection and containment: sequences and limits, holds, quarantine, suspensions, incidents, the webhook outbox | [incidents](Incidents), [webhooks](Webhooks) |
| Argument provenance (`untrusted`, `from_untrusted`) | [policy](Policy#provenance-untrusted-and-from-untrusted) |
| Readable reasoning: what the model said, recorded by the transcript tailer, the coding-agent hooks, the framework integrations and the LLM gateway | [reasoning](Reasoning) |
| Live constraints: a limit the person's prompt states ("don't touch billing.py") held by the signer for the rest of the run (its grammar is tested against E20's phrase sets) | [policy](Policy#live-constraints) |
| Agent approvers, the reference reviewer (`tracekit reviewer`), Slack approvals, passkey (WebAuthn) approvals | [approvals](Approvals) |
| PCM 0.1, proof-carrying messages between agents: the four `pcm_*` RPCs, the Python verifier and SDK methods, `tracekit pcm verify` and `tracekit pcm demo` (no TypeScript verifier; the A2A gateway doesn't enforce them yet, a follow-up) | [PCM](Proof-Carrying-Messages) |
| The signer's HTTPS transport and its OIDC, Kubernetes service-account and mTLS identities | [identity](Identity), [remote clients](Remote-Ingest) |
| Postgres storage and multi-tenant signers | [deployment](Deploy) |
| LLM gateway, tool executor, MCP gateway, egress observer | [gateway](LLM-Gateway), [executor](Executor), [MCP gateway](MCP-Gateway), [egress](Egress) |
| The A2A gateway (`tracekit a2a-gateway`: `message/send`, `message/stream` and `tasks/get`, tested against an in-process A2A server, not a third-party one) and latent transfers (`run.transfer`, the C2C integration and `tracekit why transfer`, tested against a stand-in for C2C's `RosettaModel`, not C2C itself) | [A2A gateway](A2A), [latent transfers](C2C) |
| The egress observer's SOCKS5 listener for E2B's and microsandbox's outbound proxies (tested against E2B's API description and microsandbox's source, not either running) | [E2B](Integrations-E2B), [microsandbox](Integrations-microsandbox) |
| agentgateway: the `ext_mcp` processor (`tracekit ext-mcp`) and the import of its MCP spans (tested against the protocol and span attributes in agentgateway's source, not a running agentgateway) | [agentgateway](Integrations-agentgateway) |
| Wassette behind the MCP gateway (its policy rule is tested against a stand-in with Wassette's tool names, not against Wassette in CI) | [Wassette](Integrations-Wassette) |
| `tracekit follow` (agentsh's audit log) and the signer's `importers` | [agentsh](Integrations-agentsh) |
| Verified tool results (signer.yaml `verify_tool_results`) | [gateway](LLM-Gateway#verified-tool-results) |
| Tracekit Box's agent channel (signer.yaml `box_daemons`, `channel_open`, `ext.box` and verify's `boxed agent` line; tested against a stand-in daemon on the signer's Unix socket, not Tracekit Box itself) | [limits](Limits#tracekit-box-experimental) |
| The kernel sensor import (`tracekit sensor import`), Linux: checked against event lines shaped as Tetragon's and Falco's source writes them, not a live sensor | [Tetragon](Integrations-Tetragon), [Falco](Integrations-Falco) |
| Intent grants: `tracekit grant`, `tracekit approvals approve --grant`, the `grant_*` RPCs, signer.yaml `grants`, a rule's `approval: {grant: ...}` and verify's `intent grants` line | [intent grants](Intent-Grants) |
| OTLP import and export, the v1 OTLP receiver, ingest gateway and model proxy (these three need `--experimental`) | [OpenTelemetry](OpenTelemetry) |
| Witnesses, the public witness, Rekor and RFC 3161 anchors, `tracekit monitor`, the record-key issuer, external and KMS log keys, SLH-DSA hybrid checkpoints | [witnesses](Witnesses), [monitor](Monitor), [issuer](Issuer) |
| Cost, usage, coverage and findings (`tracekit cost`, `tracekit analyze`), and the intent, reasoning and action checks of v2 runs (`tracekit analyze --v2`, signed into a findings run with `review_finding`; `--review`, a reviewer model) | [findings](Findings) |
| Container image, Helm chart, compose stack (`tracekit deploy compose`) | [compose](Deploy-Compose), [Kubernetes](Deploy-Kubernetes), [container](Deploy-Container) |
| The signer outside a Kubernetes agent-sandbox `Sandbox` (tested end to end on a kind cluster with agent-sandbox v1.0.7; not with a gVisor or Kata RuntimeClass) | [agent-sandbox](Integrations-Agent-Sandbox) |
| System mode on macOS (`--experimental-macos`) | [platforms](Portability) |
| Harness binding and the transcript tailer | [quickstart](Quickstart#system-mode-linux-macos-experimental) |
| The Claude Code plugin (`plugin/`): the v2 Claude Code hooks through Claude Code's plugin system (its hook script is tested against the dev signer; loading inside a live Claude Code isn't) | [plugin](https://github.com/Cygnux-Labs/Tracekit/blob/v1.8.0/plugin/README.md) |
| The sandbox-runtime decider (`tracekit srt-decider`; tested against a stand-in that speaks srt-proxy's decider protocol, not a released srt-proxy) | [sandbox-runtime](Integrations-Sandbox-Runtime) |
| Codex CLI, Cursor, Gemini CLI and OpenCode 1.x hooks (checked against recorded hook payloads, OpenCode's written in its documented shape, not the live tools) | [coding agents](Coding-Agents) |
| GitHub Copilot CLI hooks (1.0.107 or later; run in live Copilot CLI 1.0.107 sessions on Linux with the one model the test plan offered, the tools Copilot gives other models mapped from its bundle; not on Windows, in the VS Code agent or the cloud agent) | [coding agents](Coding-Agents) |
| goose, Qwen Code, Factory Droid, Antigravity CLI, Crush and Devin hooks (written to each harness's published hook documentation and tested against payloads in that shape, not the live tools), and Kilo Code's plugin (OpenCode's, run with the Kilo CLI 7.8.18 on Linux, not in its VS Code extension) | [coding agents](Coding-Agents) |
| Kiro CLI hooks (checked against payloads recorded from Kiro CLI 3.3.0 on Windows 11) | [coding agents](Coding-Agents) |
| Cline hooks (checked against payloads recorded from Cline CLI 3.0.74 and the VS Code extension 4.1.26 on Linux, each driven by a scripted model) | [coding agents](Coding-Agents) |
| CodeBuddy Code hooks (written to its bundled code, 2.183.0, and tested against payloads derived from that code, not a live CodeBuddy session) | [coding agents](Coding-Agents) |
| jcode hooks (checked against hook payloads recorded from jcode v1.0.0-preview.424 on Linux, driven by a scripted model) | [coding agents](Coding-Agents) |
| Open Interpreter hooks (checked against payloads recorded from Open Interpreter 0.0.61 on Linux, driven by a scripted model) | [coding agents](Coding-Agents) |
| The gptme plugin (checked against hook payloads recorded from gptme 0.36.0 on WSL2, driven by a scripted model) | [coding agents](Coding-Agents) |
| OpenHands hooks (tested through the released CLI's SDK, 1.21.0: its `HookManager` with its real tools and Tracekit's installer) | [coding agents](Coding-Agents) |
| The Hermes Agent plugin (`integrations/hermes/`; tested against a stand-in for the sequential path of Hermes's agent loop and its plugin hook dispatch as v0.22.5's source defines them, not a running Hermes) | [Hermes Agent](Integrations-Hermes) |
| CrewAI (unit tests against a stand-in, and the example against real CrewAI 1.15.x in a CI job of its own; not yet run through `tests/adapter_contract.py`) | [CrewAI](Integrations-CrewAI) |
| Browser Use (its real-library contract runs nightly only) | [Browser Use](Integrations-Browser-Use) |
| Pydantic AI (tested against the real library; not yet run through `tests/adapter_contract.py`) | [Pydantic AI](Integrations-Pydantic-AI) |
| Google ADK (tested against the real library; not yet run through `tests/adapter_contract.py`) | [Google ADK](Integrations-Google-ADK) |
| Haystack (tested against the real library; not yet run through `tests/adapter_contract.py`) | [Haystack](Integrations-Haystack) |
| LlamaIndex agents: `FunctionAgent`, `ReActAgent`, `CodeActAgent`, `AgentWorkflow` (tested against the real library; not yet run through `tests/adapter_contract.py`) | [LlamaIndex](Integrations-LlamaIndex) |
| Microsoft Agent Framework (tested against the real library with a scripted chat client; not yet run through `tests/adapter_contract.py`; its MCP tools need `mcp` 1.x) | [Microsoft Agent Framework](Integrations-Microsoft-Agent-Framework) |
| Strands Agents (tested against the real library in a CI job of its own, as strands-agents needs `mcp` below 2.2; not yet run through `tests/adapter_contract.py`) | [Strands Agents](Integrations-Strands) |
| The NVIDIA OpenShell supervisor middleware, `tracekit openshell-middleware` (tested with a gRPC client playing OpenShell's supervisor, not a live OpenShell) | [OpenShell](Integrations-OpenShell) |
| The import of OpenShell's OCSF events into each sandbox's run (tested with log batches built as OpenShell's exporter writes them, not a live OpenShell) | [OpenShell](Integrations-OpenShell#openshells-ocsf-events) |
| The LiteLLM guardrail for LiteLLM's MCP gateway (tested against LiteLLM's guardrail interface as its source defines it, not a running proxy) | [LiteLLM](Integrations-LiteLLM) |
| Docker's MCP Gateway as an upstream of the MCP gateway (tested against a stand-in for `docker mcp gateway run`, not Docker's gateway itself) | [Docker MCP Gateway](Integrations-Docker-MCP-Gateway) |
| LangSmith's Tool Gateway as an upstream of the MCP gateway (tested against a stand-in kit endpoint, not LangSmith's gateway) | [LangSmith Tool Gateway](Integrations-Langsmith-Tool-Gateway) |
| The TypeScript SDK client and its Vercel AI SDK integration (`@cygnuxlabs/tracekit` on npm) | [TypeScript SDK](https://github.com/Cygnux-Labs/Tracekit/blob/v1.8.0/sdk/typescript/README.md), [Vercel AI SDK](Integrations-Vercel-AI) |
| `contrib/` packages | [contrib](https://github.com/Cygnux-Labs/Tracekit/tree/v1.8.0/contrib) |
| The v1 signer path: `tracekitd`, `tracekit init` without `--v2`, `tracekit observe`, v1 adapters. Verifying v1 bundles stays stable. | [coding agents](Coding-Agents), [signing](Signing) |
