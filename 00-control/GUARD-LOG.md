# GUARD LOG — the workstation's daily drift check

Every entry: what was checked, what the source said, the date. A drift is named here the day it is found.

## 2026-12-02 — first guard pass (sources: our verified live checks of 2 Dec 2026)
- Official MCP Registry: APEX PSI version 1.3.2 active, flagged latest, remotes point to the PUBLIC door. Status: CLEAN.
- Public endpoint: answers with no key, returns the five tools. Status: CLEAN.
- npm apex-psi-mcp: still on 1.3.1 while the Registry card says 1.3.2. Status: DRIFT — known, assigned to the laptop/Qoder session (the npm login lives on the laptop). The workstation does not hide this drift; it sits here until the publish lands and a re-check clears it.
- Docker MCP Registry: PR #8041 open, mergeable, awaiting Docker code-owner review. Nothing owed from our side.
- Cline MCP Marketplace: issue #4341 open, in their backlog. Nothing owed from our side.
- Glama: listing exists; tools list and install link need the owner's sign-in to fix. Owner's move, recorded, not chased.

## The rule
The guard runs before new wiring. A shelf that lies about us is fixed before a new tool is added.
