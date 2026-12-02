# APEX Scientist — our own 24-hour research agent (design, ours)

Decision (owner, 2 Dec 2026): we do not borrow SakanaAI's AI Scientist — its licence is restricted.
We build our own scientist from parts whose licences we have already read and cleared.

## The loop (never sleeps)
1. QUESTION — a research question enters the queue (from the owner, the Morning Ledger, or the scientist's own open-threads list).
2. READ — intake through Docling (MIT, cleared): papers, filings and pages become structured data. Nothing is believed on arrival; every source is logged.
3. HYPOTHESIS — the scientist states what it expects to find, BEFORE it looks. The expectation is sealed first, so it can never quietly rewrite what it predicted.
4. EXPERIMENT — runs inside the sovereign sandbox (Wasmtime/Firecracker layer), on the Autoresearch pattern (modify, test, keep or discard, repeat — Karpathy's repos are MIT, cleared).
5. SEAL — every run, result and dead end is sealed with an APEX PSI receipt at the moment it happens. The lab notebook cannot be edited backwards.
6. REPORT — findings land in the Morning Ledger as inputs, stated plainly: what held, what failed, what is still open. Failures are reported, never buried.

## The body
- Durable execution: Temporal (MIT, cleared) — the loop survives failures and restarts without losing its place.
- Memory: Graphiti (Apache-2.0, cleared) — it remembers when each fact was true, so yesterday's finding is never silently overwritten.
- Compute: the 01-compute layer when it comes online; until then, the loop runs in bounded batches on the machines we already have.

## The law of the lab
- It reads and experiments; it does not publish, send, spend or speak in the owner's name. Anything outward queues for the owner's tap.
- Every claim it makes carries its source and date, or it is labelled a guess.
- A result it cannot reproduce is marked NOT REPRODUCED, in the open.

## Status
DESIGN COMMITTED, 2 Dec 2026. Build order: queue + seal-first notebook first (the proof spine), then the experiment loop, then the report feed into the Morning Ledger.
