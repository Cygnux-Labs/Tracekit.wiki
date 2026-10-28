# Detection and containment

A coding agent reads `.env`, then posts a file to a paste site. Each call alone is allowed; together they complete
the sequence TK-Q001 (a secret read, then egress), which this policy enforces with a hold. In the same step as the
second decision the signer opens an incident and holds the run, and decides the upload again: `ask` (TK-HOLD). The
person at the terminal reviews the incident, rejects the upload and resumes the run; the next call runs.

```sh
python examples/v2/demos/containment.py   # POSIX
tracekit verify run.tkb --trust trust.json
```

**What the record shows.** `incident.opened` (trigger `sequence`, TK-Q001, `mode: enforce`, `actions: [hold]`,
citing both decisions), `run.held`, the upload's second `policy.decision` with the incident's id, the person's
`approval` (reject) and `run.resumed` naming who ended the hold. [verify.txt](https://github.com/Cygnux-Labs/Tracekit/blob/248296e59b2c644179b6c53887b12a59e1ca5f31/docs/demos/containment/verify.txt) recomputes the incident from
the bundle's records and policy snapshot: `1 checked against the bundle`.

**Why it matters.** Rules judge one call at a time; an exfiltration is often two harmless-looking calls. Detection
runs in the signer, so the hold lands before the second call can run, and an auditor can check it was honoured.

[transcript.txt](https://github.com/Cygnux-Labs/Tracekit/blob/248296e59b2c644179b6c53887b12a59e1ca5f31/docs/demos/containment/transcript.txt) · [the example](https://github.com/Cygnux-Labs/Tracekit/blob/248296e59b2c644179b6c53887b12a59e1ca5f31/examples/v2/demos/containment.py) ·
[incidents](Incidents)
