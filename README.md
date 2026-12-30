# Partial Progress on Erdős Problem #828 (a = 1)

Public research snapshot dated 30 December 2026, studying the positive unit shift `φ(n) | n + 1`.

**Scope and status:** This repository makes only partial progress on the special case `a = 1` of Erdős Problem #828. It does not solve the `a = 1` case or the general problem `φ(n) | n + a`. This is preliminary AI-assisted mathematical research. Neither Wall I nor Wall II is resolved; the proposed analytic counting result has written proofs and independent AI audits, but has not been independently peer reviewed or end-to-end formally verified.

## Main documents

- [Final global-bound article (PDF)](global-frontier-final.pdf) and [Markdown source](global-frontier-final.md)
- [Earlier main compendium (PDF)](main.pdf)
- [Side results and roadmap (PDF)](side-results.pdf)
- [Convergence paper (PDF)](convergence-paper.pdf)

## Reproduction files

- [Complete public research archive](Erdos828_Research_20261230_Public.zip) — 1,234 manifest-listed files, including papers, proof notes, numerical code, certificates and Lean source.
- [Lean v31 verified combined source](Erdos828_Lean_v31_Verified_Combined_Source.zip) — pinned Lean 4.37.1/Mathlib.
- [Detailed research README and contributor acknowledgments](FINAL_README.md)
- [Proof index](FINAL_PROOF_INDEX.md), [verification ledger](FINAL_VERIFICATION.md), [convergence roadmap](CONVERGENCE_ROADMAP.md)
- [Public release note](PUBLIC_RELEASE_NOTE.md) and [SHA-256 manifest](MANIFEST.sha256) for the contents after extracting the complete archive.

The archive's SHA-256 is `42a776b948a6fe9c1bb31ffa40df80d6217f51588906fce345117e5e662f5d5e`. The Lean archive is unchanged from the verified original; SHA-256 `3a590fe196ff4377f8992df63cec5de447a3c6c653fd0ae2f3ca9f2a8dd5088b`. All 10 new v31 theorem statements were also checked successfully in Lean Web, with standard axiom dependencies only. This does not constitute a formal verification of the full analytic theorem.

The historical contribution and verification records preserve attribution for the user and AI research collaborators. Feedback and independent mathematical scrutiny are welcome.
