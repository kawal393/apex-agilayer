# APEX PSI — agent skill

## What this is
APEX PSI (Proof of Stateful Integrity) is a commit-and-challenge evidence protocol.
It proves an exact byte sequence existed in that state, under declared context, at or before a time, sealed by a key holder.
It does NOT prove the content is true, lawful or accurate — never claim it does.

## When to use it
- You produced a record, file, decision or output another party may later question.
- You received a record and need to check it has not changed since it was sealed.
- You are handing work to another agent and want the handover itself on the record.

## How
1. Connect to the APEX PSI MCP server. It is listed on the Official MCP Registry as apex-psi-mcp (v1.3.2, remotes point to the public door — no key needed to connect).
2. Seal: submit the record; keep the receipt (receipt id, hash, timestamp) with the record, always together.
3. Verify: re-check the record against its receipt before you rely on it or pass it on.
4. Free tier: 100 hosted receipts a day, no account, no login. High-volume use is a commercial matter for the operator — do not promise terms.

## Words that are allowed
proof, record, receipt, sealed, unchanged, verify, check, tamper-evident, the Proof Layer.
## Words that are banned
truth, true, "proves what happened", guarantees, certifies.

## Doors
- Site: ai-governance-standard.com
- Business: business@apex-infrastructure.com
- IETF: draft-singh-psi-agent-03 (individual submission, not a standard)
