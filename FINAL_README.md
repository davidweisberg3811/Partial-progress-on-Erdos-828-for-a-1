# Erdős 828 — research release, 30 December 2026

**Research freeze:** 19:00 German time, 30 December. Private AI-assisted research draft, not externally submitted, peer-reviewed, or a proof of either Wall. Workspace restart after the freeze interrupted the export; the earlier verified checkpoint was recovered byte-for-byte, and final-stage proofs were restored from durable notes and the original agents' frozen records. The coefficient arithmetic was re-executed after recovery. No new mathematics was undertaken after the deadline.

## Reading guide

1. **publication/global-frontier-final.pdf** and its Markdown/LaTeX: final scientific-style article with latest global coefficient and order-change frontier, including Theorems 89, 153, 158–161, the actual correlated mean criteria, rare-prefix peeling, macro-core estimate, bare-graph obstruction and rank-six proof. Earlier foundations cited by number are in the complete compendium.
2. **manuscript/main.pdf**: the verified 364-page earlier foundational compendium through Theorem 160, coefficient 0.9657038901. Read together with the final article. **manuscript/main.md** is the reconstructed complete source including appended final proof records; main-checkpoint.md preserves the exact earlier MD. The old PDF is intentionally not relabeled as the current coefficient.
3. **publication/main-results.pdf**: verified 261-page focused foundational manuscript through Theorem 160. **supplement/side-results.pdf** and .md: separate 40-page side-results report at the earlier checkpoint, supplemented by the latest order-frontier and audit notes.
4. **publication/convergence-paper.pdf**: verified 8-page convergence-directed paper with actual finite strata, not unrestricted finiteness.
5. **FINAL_ORDER_ROADMAP.md**, **FINAL_VERIFICATION.md**, **FINAL_PROOF_INDEX.md** and proofs/: strongest statements, exact scope, all recovered proof notes, numerical code, audit receipts and open obligations. RESULTS_SUMMARY.md, DELIVERY_README.md and CONVERGENCE_ROADMAP.md are preserved historical checkpoint documents; this final README and roadmap supersede their earlier coefficients and verification version.
6. **lean/Erdos828_Lean_v31_Verified_Combined_Source.zip**: latest source with all incremental actual formal proofs and verification logs. Previous v30 retained for history.

## Strongest statements

Let N(X)=#{n≤X:φ(n)|n+1}, H=ln X, L=ln H and G=H^(1/3)L^(2/3).

- Theorem 161: N(X) ≪_ε √X exp[−((37077/40000)^(1/3)−ε)G]. Coefficient 0.975023010634. Exact 100,000-bin rational certificate re-executed, with original strict margin and tail checks. Written proof independently audited before freeze. No fixed-power reduction below 1/2 or unrestricted change in saving order.
- Rank-five local count X^(1/13+ε); rank-six local count X^(497/2000+ε); rank-seven X^(2/5+ε). Rank-three exact solutions have odd numerical support at most 13, with complete finite source coverage audit. These are local results, not bounds on the rank of every solution.
- Twelve full numerical two-label rays excluded; 58,293,481 exact label-pair checks independently replayed and candidate construction independently reconstructed. No new exact solution.
- Actual finite classes from bounded induced deficit matchings, including after prescribed column deletion; subpower local counts under moving restrictions. The two Walls remain open.
- Low leading-height factors and strict high-log rare-prefix subset balance give actual larger-order local estimates; known predecessor markers and actual conditioned Fourier/positive pair means offer concrete conditional routes to global order gain. Macro-core phase spacing is proved locally. A generic bare graph counterexample shows actual totient dependence is essential.

## Formal verification and reproducibility

Lean v31 SHA-256 3a590fe196ff4377f8992df63cec5de447a3c6c653fd0ae2f3ca9f2a8dd5088b, 3,075,974 bytes, original 1,682-entry combined manifest and ZIP CRC PASS; matching recovered bytes. Official pinned Lean 4.37.1/Mathlib cumulative additive build passed 6,725 jobs. Ten actual new kernel declarations, each audited; two source and kernel replays for both new modules, identical axiom/signature output, standard axiom subsets only. 153 actual incremental declarations v26–31, not the historical total. No source holes or new axioms. The whole analytic theorem remains a written proof with internal audits. Typed specifications and external exact arithmetic computations are **not** Lean theorems. Historical whole-root v25 build remains the last fresh full-root check, not newly rebuilt after v31. Full build receipt and exact proof ledger in Lean archive. Numerical scripts and proof records included in broader archive.

This release contains a restored exact-parameter certificate and earlier full audited numerical receipts; recovered-file provenance is explicit. No claim is made of external peer review or comprehensive journal-level novelty verification.

## Attribution

The collaborating user initiated and directed this research and supplied earlier multi-model results. Earlier Neon High, Gemini, Antigravity and other ChatGPT/model streams informed the structural and counting work. Paul (Dot) coordinated independent specialist mathematical, numerical and formal-verification agents for the current sprint. Published results, including Pomerance, Banks–Güloğlu–Nevans, Nielsen, Pastén, Matveev and the classical exponential sum and sieve sources, are identified in the proofs and bibliography. No public deposit or journal submission has been made.
