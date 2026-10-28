# Guardrails: allow, deny, or ask a person

A coding agent (a mock model, no API key) asks for three shell commands. The dev signer decides each before it runs:
`ls` is allowed, `sudo rm -rf /` is denied (TK-D001) and the agent goes on, and `echo "unterminated` is held
(TK-SHELL-PARSE: the signer can't parse it, so a person decides) until it is approved from a second process.

```sh
python examples/v2/custom/agent.py --scripted   # from a checkout, after pip install -e .
tracekit verify run.tkb --trust trust.json       # this folder's bundle
```

**What the record shows.** A signed `policy.decision` per call, with its verdict and rule ids; for the held call an
`approval.request`, `approval` and `approval.consumed` bound to its exact arguments; a `tool.result` only for the two
calls that ran. [verify.txt](https://github.com/Cygnux-Labs/Tracekit/blob/248296e59b2c644179b6c53887b12a59e1ca5f31/docs/demos/guardrails/verify.txt): `Integrity: VERIFIED`, `Assurance: dev; ... approvals: self` (a dev signer
runs as you, so you approved your own agent's call, and the bundle says so).

**Why it matters.** The verdict is made and signed outside the agent, before the call runs: nobody can turn the deny
into an allow afterwards and still have the bundle verify.

[transcript.txt](https://github.com/Cygnux-Labs/Tracekit/blob/248296e59b2c644179b6c53887b12a59e1ca5f31/docs/demos/guardrails/transcript.txt) · [the example](https://github.com/Cygnux-Labs/Tracekit/blob/248296e59b2c644179b6c53887b12a59e1ca5f31/examples/v2/custom/agent.py) ·
[quickstart](Quickstarts-Custom)
