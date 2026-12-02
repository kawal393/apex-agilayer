# 06-trust-neighbours — Trust neighbours

Proof neighbours that sit BESIDE PSI, never above it. None of them is a general commit-and-challenge protocol over arbitrary state.

## Tools in this layer
- Rekor — public transparency log, inclusion proof only (Tier 2)
- Minder — secure-software proof platform, supply chain only (Tier 1)
- OpenSSF Scorecard — security heuristics 0-10, projects only (Tier 1)
- Cosign — signing (Tier 3 candidate)
- in-toto — process attestation (Tier 3 candidate)

## Entry rule
A tool is wired in only after its licence is read and its code passes our check. Tier labels are in MANIFEST.md; a candidate is never presented as verified.
