# Convergence target: what would actually settle the positive-unit problem?

The proposed alternative target is best written with a negative saving term:
\[
 N(X)\ll X^{1/2}\exp[-f(X)\log X]
       =X^{1/2-f(X)}.
\]
If $f(X)\to1/2$ from below with $1/2-f(X)=O(1/\log X)$, the right side is bounded. Since $N(X)$ is a nondecreasing integer-valued count, this would establish finiteness of the entire positive-unit solution set. If $1/2-f(X)=o(1)$ without the quantitative rate, the conclusion is only a subpower count and can be compatible with infinitely many very sparse solutions. The plus-sign expression $X^{1/2}\exp[f(X)\log X]$ would instead tend toward power 1 if $f(X)\to1/2$ from below.

An equivalent shell-oriented sufficient target is a deterministic bound for
\[
 a_j=\#\{2^j<n\le2^{j+1}:\varphi(n)\mid n+1\}
\]
such that $a_j\to0$ as $j\to\infty$ (summability is more than enough). Because each $a_j$ is a nonnegative integer, this implies $a_j=0$ eventually. In contrast, making the series of reciprocal sizes or other *vanishing* weights converge does not establish finiteness. Nor is an upper bound $N(X)=X^{o(1)}$, or even a power of $\log X$, by itself a proof of finiteness.

## Where the current unrestricted estimate stands

Write $H=\log X$, $L=\log H$, and $G=H^{1/3}L^{2/3}$. The strongest audited unrestricted estimate here is $\sqrt X\exp[-(C_*−\epsilon)G]$ with $C_*=(4503/5000)^{1/3}$. In the above notation its effective $f(X)=(C_*−\epsilon)(L/H)^{2/3}$ tends to zero, not one half. The saving is substantial compared with logarithmic factors, but asymptotically it is far short of cancelling the square-root term. A stronger order such as $H^{1/2}$ would be a meaningful intermediate advance; even that is not convergence. An arbitrary fixed increase in the coefficient of $G$ is also not a uniform saving of order $H$. To let a proof parameter grow with $X$ requires verifying the constants, hypotheses and size thresholds uniformly.

The present hard-residual analysis can discard sectors with saving $\sqrt X\exp(-K G)$ for any *fixed* $K$ under their respective quantitative exceptions. Thus forcing every solution into one of those discarded sectors would establish $\sqrt X\exp(-\omega(G))$ by the fixed-$K$ comparison; no such forcing theorem is presently available. This is a plausible next rung, not a result claimed here.

## Why the new local theorems are relevant, and what they do not prove

The complete low-linear-rank classification, small-rank support bounds, subpower/power rank counts, and matrix-free active-witness reconstruction identify genuine routes to reducing the space of possible solutions. For example, a uniform row-rank upper bound $\rho(n)\le\exp(\mathrm{poly}(k))$ would already collapse **Wall II**: the proved inequality $k\ll\log\log(\rho+3)$ would force bounded $k$. A bound on fixed-$k$ linear or numerical support must still be converted to finite exact solutions rather than merely sparse counts. Even fixed numerical support can leave unbounded exponent directions. The earlier theorem that bounded primitive exponent directions would force exceptional generalized Fermat escape is a restriction, not a proof that every escape is impossible.

Three plausible next targets:

1. A global exact endpoint discrepancy estimate, conditional on the balanced retained core, controlling the joint multiplicative products of rows and their predecessors in the genuine (non-Cartesian) completion graph. Absolute Fourier moment or purely balanced uniqueness arguments do not suffice; explicit arithmetic non-solutions realize many moving congruences and almost-square-root-sized codes.
2. A fixed-quotient structural reduction that forces bounded row/numerical rank or repeatedly reduces to a strictly smaller **exact** solution with controlled branching and proved termination. A mere near-solution core or smaller shifted problem is not an exact descent, and an infinite chain could be sparse enough to obey any current count.
3. An effective uniform exclusion of the growing-rank private-label residual. The new high-coordinate dimension compression, small-label exact-normalization countermodels, rank/corank barrier and radical matching theorem explain which arithmetic is still uncontrolled. Each elimination must apply to the actual exact endpoint rather than to independent marginal field tests.

Mathematically, the convergence target is stronger than obtaining one fixed power below $1/2$, not a weaker substitute for it. It is nevertheless useful as a research direction because it focuses attention on an actual finite/count-bounded endpoint or a uniform iterative structural argument, not just another adjustment to a logarithmic saving coefficient.

## A genuine critical weighted convergence consequence

For every real $b<C_*=(4503/5000)^{1/3}$, the audited unrestricted counting estimate implies
\[
 \sum_{\substack{n\ge X\\ \varphi(n)\mid n+1}}n^{-1/2}\exp[bG(\ln n)]
 \ll_{b,\epsilon}\exp[-(C_*-b-\epsilon)G(\ln X)]
\]
for $\epsilon>0$ with $b+\epsilon<C_*$. This follows by partitioning into $e^j\le n<e^{j+1}$, applying $N(e^{j+1})$ and absorbing the summable factor $\sum_{j\ge3}\exp[-\epsilon G(j)/2]$. It is critical *weighted* summability, not the count with unit weights. In particular for the Dirichlet series $F(s)=\sum_{\varphi(n)\mid n+1}n^{-s}$ all derivatives converge uniformly on the closed half-plane $\Re s\ge1/2$ and $F$ is holomorphic in the interior. For $M_m=\sum n^{-1/2}(\ln n)^m$ the more explicit bound is
\[
 \limsup_{m\to\infty}(M_m/(m!)^3)^{1/m}(\ln m)^2\le\frac{5000}{1501}.
\]
Indeed maximize $m\ln(h+1)-cG(h)$ for any $c<C_*$ after absorbing a convergent exponential sum. Its stationary point satisfies $G(h)\sim3m/c$ and hence $h\sim(3/c^3)m^3/(\ln m)^2$; Stirling gives the displayed limsup as $c\uparrow C_*$. See the complete critical-summability proof note. This weighted regularity alone does not force analytic continuation across the critical line or a bounded unweighted count.

The new unrestricted same-base exponent-ratio theorem gives a real finite result in the nondyadic fixed-base branch, and characterizes any remaining infinite fixed-base branch by an eventually contiguous generalized Fermat-prime tail. It is not uniform across moving bases, and does not resolve existence of such tails. The new rank-four polylogarithmic count is stronger than its earlier subpower estimate, but also cannot by itself prove convergence. These are precisely the kinds of structural results to try to turn into a uniform termination argument.


## New actual finiteness theorem: convergent dyadic shells

The external-deficit incidence graph has rows $p\mid n$ and external labels $q\mid A_p$, $q\nmid n+1$, where $A_p=k\varphi(n/p)-n/p$. For every fixed $b_0$, Theorem 143 proves that solutions with maximum matching $b(n)\le b_0$ are finite, with **no** fixed multiplier, support or row-rank hypothesis. The quantitative lower bound is $b(n)\ge (1/\ln2-o(1))\ln\ln\ln\ln(n+1)$, eventually exceeding every fixed cutoff. Thus, for each fixed $b_0$, the unweighted dyadic shell count actually vanishes eventually. This is a true instance of the desired convergence method. The proof uses private internal predecessor labels and uniform harmonic integrability, logarithmic-form repulsion of two small rows, and a double-exponential prefix deficit gap. The open next step is to bound the external matching, or to exploit the proliferation of independent large external factors to force a stronger uniform counting estimate. A bound on matching is a new possible sufficient condition for solving both walls, not an established universal bound.


Theorem 144 strengthens this to **induced** matching in the large-exterior graph above $cL^2/\log L$, with the same escaping lower bound. This materially enlarges the proven finite class beyond bounded ordinary matching or cover. It uses a uniform shifted-prime sieve and the exact capacity-two deficit packing theorem. It does not impose a cap on induced matching in all solutions, especially in the diffuse class with numerous nearly disjoint exterior radicals. Thus the convergence mechanism is effective for a broader class but still lacks a global forcing theorem.


A sharper method (Theorem 145) replaces the harmonic-tail height estimate by the exact deficit of the entire small-prime core. Taking $\log P=c L^2/(\log L)^2$ gives omitted Euler mass $O(H/P)$ and forces $(2/\ln2-o(1))\ln L$ small rows. Among a selected subset of this size, Pastén's radical bound forces every row except at most one to carry a large external label private relative to the selected subset. Thus the same finite induced-matching stratum is certified by a third-iterated-log height obstruction, one iterated logarithm stronger than the original argument. This is a genuine sharpened necessary condition for escaping exact solutions, not global summability.


The new robust omitted-product graph theorems (146–148) permit arbitrary prime deletion budgets, even growing anchors and avoidance of prescribed external columns by a tensor-support argument. On the other hand, the fresh parameter-level audit of Theorem 89 shows why simply increasing its lattice degree or adding more thinning bands cannot change the saving order: in the critical crossing range, the determinant penalty is at most constant times $x^2/H$ and all available label-thinning/factorial penalties are at most constant times $H\log H/x$, both of order $G$. No growing-parameter uniformity sufficient for an order gain was proved. The support-only rank-one deletion method also cannot directly penetrate the generic private-successor regime $F=H-o(H)$: any fixed-rank deletion costs nearly all the successor radical. These are rigorous limitations of the existing strategies, not impossibility results for new methods.


## Variable exponent achieved in a specified moving class

Theorem 149 uses the exact dense divisor log net and cofactor deficit dictionary to show that for $B(X)^2L+D(X)=o(H)$, the class whose modified omitted-product graph has induced matching at most $B(X)$ (and deletion log-radical budget $D(X)$) has count $X^{o(1)}$. Quantitatively for $B(X)\le H^\alpha$ and $D(X)=O(H^{2\alpha}L)$ with fixed $0<\alpha<1/2$, the bound is $\exp(O_\alpha(H^{2\alpha}L))$, i.e. $\sqrt X\exp[-f(X)\ln X]$ with $f(X)=1/2-O_\alpha(H^{2\alpha-1}L)$. The requested asymptotic approach of the effective exponent is thereby realized conditionally on a moving structural class. It is not uniform across all exact solutions, and a count of the form $X^{o(1)}$ alone can still allow infinitely many solutions. For convergence one would need a bounded unweighted count or actual eventual zero shells, as in the fixed-induced-matching finite classes above. The complementary private-radical cube theorem forces the unclosed solutions to have very large induced matchings; it does not cap them.


**Order refinement (Theorem 150).** A new elementary block-jump prefix inequality $\log C_t\le5\cdot2^t+t\log(9r^2)$ with $r=\omega(n)$ removes the logarithmic loss from the variable-matching count. The local count is $X^{o(1)}$ for $b=o(\sqrt{\log X})$, $D=o(\log X)$; for fixed $0<\alpha<1/2$, $b\le (\log X)^\alpha$, $D=O((\log X)^{2\alpha})$, one has $\exp(O_\alpha((\log X)^{2\alpha}))$. Thus the class-specific $f(X)$ approaches $1/2$ with error $O_\alpha(H^{2\alpha-1})$. It still does not yield bounded unweighted count in that moving class, nor a uniform bound when $b$ is unrestricted. In the complementary hard residual after fixed-power pruning there is an actual full nonempty prefix-subproduct cube of size $\gg\sqrt H$ with pairwise private exterior radicals each $\ge N^{1/2-\varepsilon}$. A universal obstruction to this pattern would be an essential new step.

## End-of-sprint structural counting alternatives

The most useful newly verified arithmetic power sectors suggest three concrete next targets beyond the coefficient improvement. First, force a positive part of the successor mass into a numerical dictionary of entropy below one half (or force a critical-volume polynomial image, for which the new carrier/factorial argument pays the equality case). Second, force substantial exterior-deficit incidence rather than merely the many disjoint private factors allowed by the current hard graph; the high-degree capture theorem turns that incidence into much stronger local counts. Third, exploit the exact retained-core endpoint coefficient constraints in the new quotient lattice so as to save at a scale larger than $U/s$ rather than simply optimizing its constant. The individual polynomial, affine, spacing, density, and rank restrictions do not assert that every large solution meets one of these conditions. Even if a fixed global power below one-half were eventually proved, it would not itself give the user's proposed unweighted convergence. The precise target remains a bounded global count or eventually empty shells.
