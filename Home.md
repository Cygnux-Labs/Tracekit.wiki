# Tracekit

Tracekit records what an AI agent does as evidence that people who weren't there can check.
A signer the agent can't control decides each tool call against your policy, then signs the call, the decision and the
result into a hash-chained log that independent witnesses cosign.
Each run exports as one `.tkb` bundle that anyone can verify offline, against keys they chose to trust.

## Start here

- [Use cases](Use-Cases): the problems teams bring to Tracekit, and how to see each one
- [Quickstart: the v2 signer](Quickstart): a signed, verified run in a few minutes
- [Coding agents other than Claude Code](Coding-Agents): Codex, Cursor and Gemini CLI; Claude Code is in the quickstart
- [How Tracekit works](How-Tracekit-Works): the design, one concept per page, in reading order
- [Integrations](Integrations): frameworks, sandboxes and gateways
- [Reading a v2 verify report](Verdicts): what each line of `tracekit verify` means
- [Event Horizon](Horizon): the map of where your agents went, and how we know
- [Deploying the signer](Deploy): a signer the agent can't reach
- [FAQ and limits](FAQ): what a verified run proves, and what it doesn't
