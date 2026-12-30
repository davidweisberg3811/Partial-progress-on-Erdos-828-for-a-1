---
title: "Erdős 828: the final counting frontier"
subtitle: "30 December 2026 research release — recovered latest-stage addendum"
date: "Research manuscript, 29–30 December 2026"
geometry: margin=1in
fontsize: 11pt
documentclass: article
toc: true
toc-depth: 2
numbersections: true
---

**Research status.** AI-assisted research with independent internal mathematical audits, not human peer review or a claim of publication. No new mathematics was undertaken after the research freeze. The cloud workspace reset after the freeze; the verified earlier compendium through Theorem 160 and Lean v31 survived in Library. The final-stage proof notes below were recovered from durable research records and the original agents' frozen work, and the exact numerical certificate was reproduced. The companion full checkpoint supplies proofs of the numbered earlier theorems cited here.

# Main result and scope

Write $N(X)=\#\{n\le X:\varphi(n)\mid n+1\}$, $H=\log X$, $L=\log H$ and $G=H^{1/3}L^{2/3}$, with natural logarithms. Theorem 161 strengthens the unrestricted count to
\[
 N(X)\ll_{\varepsilon}\sqrt X\exp[-((37077/40000)^{1/3}-\varepsilon)G].
\]
The coefficient is $0.975023010634\ldots$. The new half-height derivative CRT pruning and improved nonlinear quotient and linear propagation parameters strengthen the coefficient in the already verified counting framework. This still has fixed exponent $1/2$ and the same asymptotic saving order. Neither Wall has fallen. The unrestricted larger-order problem is unproved.

Among local results, row linear rank at most six has count $O_\varepsilon(X^{497/2000+\varepsilon})$ (0.2485), and rank at most five has $O_\varepsilon(X^{1/13+\varepsilon})$. The rank-six complete recovered proof is included. These do not bound unrestricted rank. Low-height active factors permit a stronger-order local saving $\sqrt X\exp[-cH^{2/3}L^{1/3}]$. Rare-prefix peeling gives $\sqrt X\exp[-c w]$ on a precisely specified balanced-subproduct class where $w/G\to\infty$. The actual macro-core close-pair mean is proved for a prime row at least $Y^{1/2+\epsilon}$; it does not cover the critical diffuse compact cores.

# How to change the order, rather than only the constant

The previous counting argument balances $HL/u$ and $u^2/H$, where $s\asymp H/u$ is the critical modulus row parameter. This gives $u\asymp H^{2/3}L^{1/3}$ and $G$. A genuinely new uniform graph penalty $(u/s)(\log s)^\theta$, $\theta>0$, together with the corresponding moving-range transfer, would instead give
\[
 u\asymp H^{2/3}L^{(1-\theta)/3},\qquad
 \text{saving order } H^{1/3}L^{(2+\theta)/3}.
\]
Even $\theta=1$ produces $(\log X)^{1/3}\log\log X$, asymptotically larger than $G$. A still stronger hypothetical $u/s^\alpha$, $0\le\alpha<1$, gives $H^{1/(2+\alpha)}L^{(1+\alpha)/(2+\alpha)}$ (e.g. $\alpha=1/2$ gives $H^{2/5}L^{3/5}$). These are scaling calculations for sufficient new estimates, **not claims of proved unrestricted bounds**. The present determinant restricts local leaf occupancy but does not uniformly force an additional growing saving between distinct leaves.

The four sharpest routes are: (i) cheaply expose an outer predecessor marker of log mass $\gg G$; (ii) bound the actual correlated prefix-conditioned Fourier or coarse positive pair mean by $\exp[-\omega(G)]$ relative to its trivial value; (iii) force every hard rare prefix to have appropriate high-log internal subset balance, possibly aided by a known marker; and (iv) exploit actual totient dependence to rule out high leading-height factors or high-occupancy leaves. The new macro mean and abstract bare-graph counterexample sharpen these targets. Neither the local conditions nor mean estimates cover the whole solution set.

The full proof of the new coefficient, the stronger local rank-six bound and the order-change criteria follow. A bound on the unweighted count would still require much more; even a fixed power below $1/2$ would not imply finiteness. The exact weighted-convergence consequence and finite induced-matching classes are established in the companion convergence paper.



# Medium predecessor-label depletion and quadruple retained entropy

**Theorem 89.** For every fixed \(\varepsilon>0\),
\[
 N(X)\ll_\varepsilon \sqrt X\exp\left[-\left(\frac{36^{1/3}}4-\varepsilon\right)(\log X)^{1/3}(\log\log X)^{2/3}\right].
\]
The limiting coefficient is \(0.8254818122\ldots\). The proof improves Theorem 82 by forcing the surviving outer rows to be depleted of predecessor labels in a fixed range of medium log-log scales. The fixed power of \(X\) remains \(1/2\).

**Proof.** Write \(H=\log X\), \(L=\log H\), \(G=H^{1/3}L^{2/3}\), and \(x=A H^{2/3}L^{1/3}\). We work in a dyadic shell. Fix a sufficiently broad compact positive interval for \(A\), and a fixed large \(K\). The outer crossing sectors, macro sector, high-row sector and exceptional rare-prefix sectors of Theorems 80--83 can be removed with shell count \(O(\sqrt X e^{-KG})\), except for the high-row elementary cutoff whose coefficient tends to 1, still strictly larger than the coefficient asserted here. We use the residual profile of Theorems 82--83: an actual complete prefix \(C\) with log mass \(m=o(H)\), its next row log \(y=x+O_K(G)\), the rare dictionary \(\#C\le \exp(m-y/2+O(L))\) in log bins, a low block of mass \(R=H/2-o(H)\) with \(h\sim H/(2x)\) rows at log \(u+O_K(G)\), \(u=x+O_K(G)\), and total deviation \(O_K(G)\). The remaining upper block has mass \(H/2+O_K(x)\), and each prime-row log is at most \(\delta H\), for an arbitrarily small fixed \(\delta>0\). By Theorem 87 we can also exclude \(\Omega(\varphi(n))>C_KG\) at the same chosen saving, taking \(C_K\) sufficiently large. Here \(\Omega\) counts with multiplicity.

## Depletion of medium predecessor labels

Fix \(0<\beta_1<\beta_2<1/3\), and put
\[
 I=\{q\text{ prime}: H^{\beta_1}\le\log q\le H^{\beta_2}\},\qquad
 \mu_I=\sum_{q\in I}q^{-1}=(\beta_2-\beta_1)L+O(1).
\]
We claim that for every fixed \(\epsilon_0>0\), the residual solutions for which
\[
 T_{\rm out}=\sum_{p\mid n,\ p\nmid C}\Omega_I(p-1)\ge\epsilon_0G
\]
have total count \(O_K(\sqrt X e^{-KG})\) for any prescribed fixed \(K\). In fact their additional count saving below is of order \(G L\).

Keep \(C\) entirely on the retained side. Choose each upper row with probability \(1/2\), independently. The selected upper mass has variance at most \(O(\delta H^2)\), so with probability at least \(.99\) it lies sufficiently near its mean that the desired remaining low mass is between \(.4R\) and \(.6R\), for \(\delta\) sufficiently small and all large \(X\). Conditional on this good choice, randomly permute the low rows and take the largest initial subproduct which keeps the total retained product \(M\) of size at most \(\sqrt X\). Since all low row logs are \(u+O_K(G)\), the number selected stays between \(.3h\) and \(.7h\) for large \(H\). In particular the next row exists; adjoining it gives \(M_+\). Set \(\log M=H/2-J\) and let \(a\) be that next log, so \(0\le J<a=u+O_K(G)\). Each lower row has probability at least a fixed positive constant of being omitted on a good split (for instance by appearing in the final fifth of the permutation); each upper row is omitted and the choice is good with probability at least \(.49\). Thus on some good split, with \(W=n/M\), \(\Omega_I(\varphi(W))\ge c\epsilon_0 G\) for an absolute \(c>0\). This is only an existence argument for a divisor of each solution; no encoding of the random permutation or split is needed when counting all possible retained integers.

Let \(d\) be the entire \(I\)-supported factor of \(\varphi(W)\), including multiplicities. Set \(F=\log d\). The multiplicity cap gives \(F\le C_K G H^{\beta_2}=o(u)\). To bound its numerical dictionary, choose \(Z=H^{1/6}\) (a weight, not the numerical label range). Since \(q\ge \exp(H^{\beta_1})\) on \(I\),
\[
 \sum_{P(d)\subset I}\frac{Z^{\Omega(d)}}d
 =\prod_{q\in I}(1-Z/q)^{-1}\le\exp(O(Z\mu_I))=\exp(o(G)).
\]
Here \(P(d)\subset I\) means all prime divisors of \(d\) lie in \(I\). Hence in a unit bin of \(F\), the number of such \(d\) with \(\Omega(d)\ge c\epsilon_0G\) is at most \(\exp(F-g+o(G))\), where \(g=(c\epsilon_0/6)GL\). No distinctness or conditional support restriction on \(d\) is needed.

By coprimality of the factors of a squarefree solution and the equation, \(\varphi(M)d\mid n+1\) and is coprime to \(M\). A fixed \(M,d\) therefore permits at most
\[
 1+\frac{X}{M\varphi(M)d}\ll 1+\operatorname{poly}(H)e^{2J-F}
\]
complementary values \(W\); the standard lower bound for \(\varphi(M)/M\) suffices for the polynomial factor. Count \(M=C U\) via the rare prefix dictionary and arbitrary \(U\) by size. Multiplying the dictionary for \(d\) and this completion bound gives, relative to \(\sqrt X\), the two exponents
\[
 -J-y/2+F-g+o(G),\qquad J-y/2-g+o(G).
\]
The first is at most \(-c' u\) since \(F=o(u)\). Independently count the upper retained choice \(M_+\), without any \(d\)-condition. It has log \(H/2+a-J\), rare prefix dictionary unchanged and at most polynomially many completions, giving the relative exponent \(a-J-y/2+O(L)\). For every solution in the sector both descriptions exist; after binning the logs (polynomially many bins), the count is bounded by the smaller of the two bounds, not their product. Since \(a-y=O_K(G)\), the minimum of the second lower term and the upper term is at most their average, \(-g/2+O_K(G)\). Also \(g=o(u)\), so the first lower term does not obstruct this saving. This proves the claimed depletion. Notice that the upper description ignores the marker altogether: a marker lost by adjoining the crossing row cannot affect the argument.

## Fourth entropy and the global coefficient

On the surviving class the actual preferred lower retained block has \(\Omega_I\le\epsilon_0G\). The negative numerical-label harmonic moment proved in the supplementary record, for any fixed \(0<z<1\) and unit prime log bands \(w=u+O_K(G)\), states
\[
 \sum_{e^w\le p<e^{w+1}}z^{\Omega_I(p-1)}/p\ll_z u^{-1}\exp((z-1)\mu_I+o(L)).
\]
For completeness, this is the random-thinning Selberg sieve: independently activate each odd prime label in \(I\) with probability \(1-z\), sieve candidate rows against residues 0 for primality and 1 for activated labels, and take expectations. A row survives the extra exclusions with probability \(z^{\omega_I(p-1)}\ge z^{\Omega_I(p-1)}\). The selected primes are all below any fixed positive power of \(e^w\). The resulting product relative to the ordinary prime sieve contributes \(\exp((z-1)\mu_I+O(1))\); the uniform elementary upper-sieve error is absorbed as in the audited numerical-label estimate of Theorem 87. Apply the same median-deviation tilt \(h/G\) and factorial enumeration of distinct rows as in Theorem 82. The retained low-block count, in its size bin, is at most
\[
 \exp\big(R-3h\log h-(1-z)h\mu_I+\epsilon_0G|\log z|+o(G)\big).
\]
Changing the graph crossing convention omits at most one row, preserving the label upper bound and the deviation bound. By \(m=o(H)\) from Theorem 83, any remaining core mass can be counted trivially, while the preferred lower mass is \(H/2-o(H)\). This uses the strengthened prefix reduction specifically to avoid assuming that a substantial retained core receives the fourth entropy penalty.

Thus the retained dictionary penalty of Theorem 82 improves by \((1-z)(\beta_2-\beta_1)G/(2A)-\epsilon_0G|\log z|+o(G)\). Take fixed \(\beta_1\) arbitrarily close to zero and \(\beta_2\) arbitrarily close to \(1/3\), then fixed \(z\) small, then fixed \(\epsilon_0\) sufficiently small. In the desired fixed-\(\varepsilon\) statement this approaches the fourth penalty \(1/(6A)\), on top of the original \(1/(2A)\). No graph cancellation exponent is changed. The graph/imbalance term is still \((\eta'_0/2)A^2 G\), with \(\eta'_0\) arbitrarily close to \(3/8\) from below. Minimization in \(A>0\) yields
\[
 \min_{A>0}\left(\frac{2}{3A}+\frac{3}{16}A^2\right)=\frac{36^{1/3}}4.
\]
Choose the compact crossing range and the fixed pruning constants with strict margins first, as in Theorem 82. The elementary high-row cutoff gives coefficient 1, and the exterior crossing ranges can be made harmless by the earlier bounds. All finite bin costs are \(e^{O(L)}\), and dyadic shell summation is as before. \(\square\)

**Verification and limitations.** Three independent internal audits checked the multiplicity dictionary, randomized central split, two alternative CRT counts and entropy transfer. The initiator was the adversarial audit research agent; the coordinating, global-analytic, counting and numerical agents checked the proof. The medium-depletion ranges are restricted to \(\beta_2<1/3\) so that \(F=o(u)\). For larger log-log scales, indiscriminately truncating the numerical marker at log size \(u\) need not retain enough labels to produce the fourth penalty again. This theorem advances the unrestricted coefficient only; neither Wall I nor Wall II is settled.



# Full exterior squared-content energy and a stronger unrestricted coefficient

**Theorem 153.** For every fixed $\varepsilon>0$,
\[
 N(X)\ll_\varepsilon X^{1/2}\exp\!\left[-\left(\left(\frac{63}{88}\right)^{1/3}-\varepsilon\right)(\log X)^{1/3}(\log\log X)^{2/3}\right].
\tag{153.1}
\]
The coefficient is approximately $0.8945802224$, replacing $36^{1/3}/4$ in Theorem 89. The argument improves the exact graph concentration, combining full ideal-factor inheritance, an anisotropic determinant for quadratic factors, and a sharper exterior common-content energy that propagates the linear factor to the root. The unrestricted power on $X$ remains $1/2$. This section includes the new proof; the retained entropy and balanced-divisor transfer are those proved in Theorems 80--89.

## A. Full common-content energy

Let $f,g\in\mathbb Z[T]$ be nonzero coprime polynomials, jointly primitive at a prime $q$, and let $R=|\operatorname{Res}(f,g)|>0$. At node $v=(a\bmod q^j)$ of the residue tree set
\[
 F(v)=v_q(\operatorname{cont} f(a+q^jT)),\quad G(v)=v_q(\operatorname{cont} g(a+q^jT)),\quad H(v)=\min(F(v),G(v)).
\]
At the root write $c_f=F(0), c_g=G(0)$; one is zero and $H(0)=0$. Write $f_v,g_v,m_v$ for the increments of $F,G,H$ along the edge to a nonroot node $v$. These are nonnegative integers. The outgoing sum of the increments of $F$ at each nonroot node is at most its incoming increment, and similarly for $G$: by Gauss multiplicativity each integral local root $\alpha$ of $f$ contributes $\min(j,\max(0,v_q(a-\alpha)))$ to $F(v)-c_f$, and an edge contribution continues along at most one child with nonincreasing increment. Nonintegral roots contribute nothing after normalization. The same holds for $G$. The minimum $H$ is superharmonic as well: at a node where $H=F$, all neighboring $H$ values are at most the corresponding $F$ values, and similarly if $H=G$.

Truncate the tree at any finite depth. For $V=F,G,H$ let $\mu_V(v)$ be its incoming increment minus its outgoing increment sum; these are nonnegative. Then $\sum_{v\ne0}\mu_F(v)\le\deg f$ by telescoping at the root, and if $c_f>0$ then $\sum_{v\ne0}\mu_H(v)\le\deg g$. Tree summation by parts gives
\[
\begin{aligned}
 \sum m_v^2&=\sum \mu_H(v)H(v)\le\sum\mu_H(v)F(v)\\
 &=\sum m_v f_v+c_f\sum\mu_H(v)\\
 &=\sum\mu_F(v)H(v)+c_f\sum\mu_H(v)\\
 &\le\sum f_vg_v+c_g\deg f+c_f\deg g.
\end{aligned}
\]
For any pair of integral roots $\alpha,\beta$ of $f,g$, the product of their two fractional-layer edge contributions is at most their smaller contribution, since the increments lie in $[0,1]$. Summing on their shared path is at most $\max(0,v_q(\alpha-\beta))$ by the ultrametric inequality. The Gauss-normalized resultant formula is
\[
 v_q(R)=c_f\deg g+c_g\deg f+\sum_{\alpha,\beta}[v_q(\alpha-\beta)-\min(0,v_q\alpha)-\min(0,v_q\beta)].
\]
Each bracket is nonnegative, and for integral roots equals their ordinary valuation. Therefore by monotone limit over truncations the complete tree, not only its first digits, satisfies
\[
 \sum_{v\ne0}m_v^2\le v_q(R). \tag{153.2}
\]

For distinct integer points $x_i$, $1\le i\le N_0$, with finite common value valuations $e_i=\min(v_q(f(x_i)),v_q(g(x_i)))$, take sufficient depth for these valuations to stabilize. Let $N_v$ count the points at $v$. Then $\sum_i e_i=\sum_v m_v N_v$, and $\sum_{m_v>0}N_v\le\sum_i e_i$. Cauchy and (153.2) give
\[
 \left(\sum_i e_i\right)^2\le v_q(R)\left(2\sum_{i<j}v_q(x_i-x_j)+\sum_i e_i\right).
\]
For any set $S$ of numerical primes put $R_S=\prod_{q\in S}q^{v_q R}$ and $E_i=\log\gcd(f(x_i),g(x_i))_S$ (the indicated supported part). Multiplying by $\log q$ and using Cauchy over primes yields
\[
 \sum_{i<j}\sum_{q\in S}v_q(x_i-x_j)\log q
 \ge \frac{(\sum_i E_i)^2}{2\log R_S}-\frac{\sum_i E_i}{2}. \tag{153.3}
\]
If $R_S=1$, all $E_i=0$ and omit the first term. This is a heterogeneous mean-content inequality on prescribed numerical prime support; it does not require the nodes to share a single exponent vector.

## B. A single active factor with full ideal membership

Use the compact exact graph of Theorem 66 and Theorems 80--89. Put $L_0=BM$, $(B,M)=1$, $U=\log Q$, $s=\log L_0/U$, where $U\asymp H^{2/3}(\log H)^{1/3}$, $H\asymp sU$, $s^2=o(U)$, and $\log B/U=s/2+O(1)$ and similarly for $M$. The distinct graph labels $p\in[Q,2Q]$ have a unique integer $0<z\le Y=L_0Q^{-1+o(1)}$ satisfying $pz\equiv1\pmod B$, $(p-1)z\equiv1\pmod M$. Here $H=\log X$, and $G_*=H^{1/3}(\log H)^{2/3}$. Off previously pruned sectors we have $\sum_{q\mid L_0,q\le H^K}\log q\le H^\gamma+O(\log H)$ for any fixed $\gamma>1/3$ and sufficiently large fixed $K$.

Fix $\lambda<3/4$ close to $3/4$, and constants
\[
 \eta_0<\eta<\lambda-\frac{\lambda}{2+\lambda},\qquad \eta<\frac{2\lambda}{3},\qquad \eta<\kappa<.49.
\]
All approach their limiting values $\lambda=3/4$, $\eta_0,\eta,\kappa=21/44$ from admissible directions. Choose fixed large dependent degree $l$ with $\lambda<3l/[4(l+2)]$ and $D_0$ as in (72.3). Suppose the graph count exceeds $Q^{1-\eta_0/s}$. Subdivide a dyadic root interval of length comparable to $Q$ containing $[Q,2Q]$ down to leaves of length $J_0\asymp Q^{\lambda/s}$. Discard maximal intervals of label density below $Q^{-\eta/s}$; their total labels are $O(Q^{1-\eta/s})$. A surviving leaf has every containing ancestor dense at the stated threshold.

Choose $\zeta\equiv0\pmod B$, $\zeta\equiv1\pmod M$ and let $I=(L_0,(p-\zeta)z-1)$. The exact rectangle lattice of (72.3) yields $P\in I^l$ of weighted coefficient norm $<L_0^l Q^{-c_0}$ for fixed $c_0>0$, with $p$-degree $O_l(s)$ and $z$-degree $j_0\le l$. The triangular basis $h^{i-k}z^{j-k}((p-\zeta)z-1)^k$ ($h=p-p_0$, $k=\min(i,j)$), with diagonal factors $L_0^{\max(l-k,0)}$, shows coefficientwise divisibility by $L_0^{l-j_0}$ when $j_0<l$. Divide to $P_0\in I^{j_0}$ retaining normalized norm $<Q^{-c_0}$. The case $j_0=0$ is impossible since a nonzero integer polynomial has scaled Mahler measure at least 1 for $J_0\ge1$.

Factor $P_0=C\prod_i F_i^{m_i}$ over integers with primitive irreducible factors $F_i$, $b_i=\deg_z F_i$, $\sum m_i b_i=j_0$. For $q^e\Vert B$, work in the Laurent ring in $p$ with coordinate $w=pz-1$. Define $v_e(F)=\min_j(v_q(C_j)+e j)$ where $C_j$ is the $w^j$ coefficient, valued by the minimum Laurent coefficient valuation. This is multiplicative by substituting $w=q^e W$ and using Gauss multiplicativity. Since $P_0\in I^{j_0}$, $v_e(P_0)\ge ej_0$. For primitive $F_i$, $v_e(F_i)\le eb_i$, else all its $w$ coefficients would be divisible by $q$, hence all original coefficients would be as well. Thus $d_{i,q}=eb_i-v_e(F_i)\ge0$, with $\sum_i m_i d_{i,q}\le v_q(C)$. Repeat on $q^e\Vert M$ using $w=(p-1)z-1$. Allocate $C_i=\prod_{q\mid L_0} q^{d_{i,q}}$. Then $\prod C_i^{m_i}\mid C$, and $C_iF_i$ belongs locally to $(q^e,w)^{b_i}$. Clearing Laurent denominators preserves membership: $p$ is a unit modulo $(q^e,pz-1)^{b_i}$ by the truncated geometric inverse of $1+w=pz$, and $p-1$ on the other side. The local ideals at different primes are comaximal, so together these conditions give $C_iF_i\in I^{b_i}$.

Weighted Mahler measure in the scaled coordinates $(h/J_0,z/Y)$ is multiplicative. Factors with $b_i=0$ have weighted Mahler at least 1. Hence some positive-degree factor has weighted Mahler of $A=C_i F_i$ less than $L_0^b Q^{-c_0/j_0}$, where $b=b_i$. Coefficient norm is at most $\exp(O_l(s))$ times Mahler, negligible in base $Q$. Consequently $A\in I^b$ has weighted norm $<L_0^b Q^{-\delta}$ for a fixed $\delta>0$. Its values at **every** true graph node are multiples of $L_0^b$, while on the leaf their absolute value is smaller than $L_0^b$. The same factor therefore vanishes on all true leaf nodes.

## C. Nonlinear active factors

For every $b\ge2$ write $g_b$ for the top $z^b$ coefficient of $A$ (allocated content included). The weighted norm gives $\sup|g_b|<Q^{b-\delta+o(1)}$. At the $B$ side the weighted Gauss Hasse congruences are
\[
 B^{b-h}\mid \sum_{j=h}^b\binom jh g_j(p)p^{b-j}\qquad(0\le h\le b).
\]
For $m<b$, examine the coefficient of $p^m$ and the equations $h=0,\ldots,m$ modulo $B^{b-m}$. They are a square linear system in the coefficients $[p^{m-b+j}]g_j$ for $j=b-m,\ldots,b$, with matrix $(\binom jh)$. Its determinant is $\pm1$ because the binomial polynomials have leading coefficients $1/h!$ and the Vandermonde on consecutive integers is $\prod_{h=0}^m h!$. Thus $B^{b-m}\mid [p^m]g_b$; likewise $M^{b-m}$ divides the corresponding Taylor coefficient at $p=1$. Put $r_0=\lceil b/2\rceil$. If $\deg g_b\le((b-r_0+1)/2-\xi)s$ for a fixed $\xi>0$, extrapolation of its first $r_0$ Taylor coefficients at 0 and 1 from the leaf bounds their magnitudes by $Q^{b+\deg g_b+o(s)}<\min(B^{b-r_0+1},M^{b-r_0+1})$. All would vanish, forcing $p^{r_0}(p-1)^{r_0}\mid g_b$ as integer polynomials. Since $2r_0\ge b$, this contradicts its small sup bound at a leaf integer that is not a root. Hence
\[
 \deg g_b\ge\left(\frac{\lfloor b/2\rfloor+1}{2}-o(1)\right)s.
\]

Write $\alpha\equiv1\pmod B$, $\alpha\equiv0\pmod M$, $0\le\alpha<L_0$. Exact graph congruences give
\[
 p(p-1)z=L_0 t+p-\alpha,\qquad |t|\le Q^{1+o(1)},\quad t\in\mathbb Z.
\]
Form $[p(p-1)]^b A(p,(L_0t+p-\alpha)/(p(p-1)))$ and strip any factors $p,p-1$ and scalar content. It is integral, irreducible over $\mathbb Q$ after stripping (the substitution is an automorphism in the localized polynomial ring), of $t$-degree $b$ and total degree $O_l(s)$. The stripped powers have total exponent at most $b-1$ because they divide $g_b$, which is a nonzero integer polynomial with sup $<Q^{b-\delta+o(1)}$. Its $t^b$ coefficient still has $h=p-p_0$ degree at least $((\lfloor b/2\rfloor+1)/2-o(1))s$, and log coefficient height is polynomial in $H$.

Here is the required uniform rectangular determinant lemma, included to avoid nonuniform constants in a curve estimate. Write $a_0=\log J_0/U'$, $U'=\log Z\sim U$, $Z=Q^{1+o(1)}$, for the integer box $|h|\le J_0, |t|\le Z$. Give monomials $h^i t^j$ weight $a_0i+j$, with a multiplicative order breaking ties. For a curve $F$ of degree $O_l(s)$, suppose its leading weight $w_0$ stays bounded above and below by positive constants. Choose a large fixed $R_1$ and the monomial set of weights at most $R_1$ excluding multiples of the leading monomial. If its size is $m$ and the sum of weights is $V$, direct summation in the strips $j<j_0$ and $i<i_0,j\ge j_0$ (leading index $(i_0,j_0)$) gives
\[
 m=\frac{w_0R_1+O_l(1)}{a_0}+O_l(R_1),\qquad V=\frac{w_0R_1^2/2+O_l(R_1)}{a_0}+O_l(R_1^2).
\]
Thus for any fixed small $\xi>0$, choosing $R_1$ sufficiently large gives $2V/[m(m-1)]\le(1+\xi/3)a_0/w_0$. Choose polynomially many primes in $[P,2P]$ with $P=\exp((1+2\xi/3)\log J_0/w_0)$. Every nonsingular rational integral point is smooth modulo at least one such prime, since the log size of a nonzero partial derivative is polynomial in $H$ and $P$ grows faster than all powers of $H$. Singular points are polynomially bounded by Bezout. If $F$ is not absolutely irreducible, rational points lie at intersections of conjugate factors, also polynomially bounded.

In one smooth residue class modulo a chosen prime $r$, the implicit function theorem expresses the other coordinate as an integral-coefficient power series in one parameter divisible by $r$. The evaluation determinant of the selected $m$ monomials at $m$ points is therefore divisible by $r^{m(m-1)/2}$: expand into powers of that parameter, and repeated exponents vanish. Its absolute value is at most $m!\exp(U' V)$, strictly smaller for large $H$. All such determinants vanish; a nonzero rational polynomial in the selected monomials vanishes at all points in the class, and cannot be divisible by $F$ by its leading monomial. Bezout then gives a polynomial bound per class. There are at most $O_l(sr)$ smooth classes, and polynomially many primes; fewer than $m$ points in a class cause no issue. This establishes $O_{l,\xi}(H^{O(1)}J_0^{(1+\xi)/w_0})$ points. For the dual degree-$b$ polynomial $w_0\ge b+\lambda(\lfloor b/2\rfloor+1)/2-o(1)\ge 2+\lambda-o(1)$, so in every nonlinear branch this count contradicts $\eta<\lambda-\lambda/(2+\lambda)$. This is self-contained in the fixed-degree range, with no external Hilbert irreducibility theorem required in the nonlinear step. The polynomial height and degrees are controlled uniformly; no discriminant-squarefree assumption was made.

## D. Linear factor: fixed resultant budget and propagation

The only possible active factor on the dense leaf is $A=g_0+zg_1=C_i(h_0+zh_1)$, with jointly primitive coprime integer $h_i$. Full ideal membership gives coefficientwise $B\mid pg_0+g_1$, $M\mid(p-1)g_0+g_1$, and $L_0\mid A(p,z)$ at every graph node anywhere. The original leaf has sup $|g_1|<Q^{1-\delta'}$, $|g_0|<L_0Q^{-\delta'}$ for fixed $\delta'>0$. A common nonzero highest coefficient of the two residual polynomials would be divisible by $L_0$ yet smaller than it. Thus $\deg g_1=d$, $\deg g_0=d-1$, with opposite leading coefficients. More explicitly the coefficient bound follows from the scaled norm in $h$, $J_0\ge1$, and leading coefficients are unchanged by translation. The endpoints $g_1(0),g_1(1)$ are separately nonzero, else $p$ or $p-1$ would divide $g_1$, contradicting the sup bound. Their modulus divisibility and extrapolation imply
\[
 1/2-o(1)\le x=d/s\le (1-\delta')/\lambda+o(1).
\]
The residual polynomials have degrees at most $d-1$. Neither vanishes identically since the primitive pair is coprime and $d\to\infty$. Their resultants against $g_0$ contain $B^{d-1},M^{d-1}$ respectively, and each equals $\operatorname{Res}(g_0,g_1)$ times a nonpositive integer power of $\operatorname{lc}(g_0)$, as follows by evaluating at the roots of $g_0$. Therefore the inside-$L_0$ valuation mass of $R=|\operatorname{Res}(g_0,g_1)|$ is at least $(d-1)\log L_0$. On scaling the original leaf, the resultant picks up $J_0^{d(d-1)}$. The scaled Mahler/Sylvester bound then gives
\[
 \sum_{q\nmid L_0}v_q(R)\log q\le [1+x(1-2\delta')-\lambda x^2+o(1)]sU\le K_0 sU,\qquad K_0=1+1/(4\lambda)+\epsilon_K,
\tag{153.4}
\]
for arbitrarily small fixed $\epsilon_K>0$. Here the degrees $O_l(s)$ make coefficient-count losses $o(sU)$. The allocated $C_i$ is supported on $L_0$, so exterior valuations of the primitive resultant are identical. Crucially this bound is obtained once on the original leaf; the resultant is the same at every ancestor.

Put $b_0=(\log C_i)/U$. For $q^e\Vert B$ the allocated exponent $c=v_q(C_i)$ is $e-v_e(h_0+zh_1)$. By the definition of weighted Gauss value,
\[
 v_e(h_0+zh_1)=\min(v_q(\operatorname{cont}(ph_0+h_1)),e+v_q(\operatorname{cont}h_1)).
\]
When $c>0$ the first entry must equal $e-c$, and when $c=0$ it is at least $e$. The same holds for $M$ with $p-1$. Thus if $c_B=\gcd(B,\operatorname{cont}(ph_0+h_1))$ and $c_M$ is analogous, $L_0/(c_Bc_M)=C_i$ exactly. At a curve node the normalized primitive residual polynomial for positive residual exponent has value valuation at least $c+v_q(h_1(p))$, since $ph_0+h_1=(1-pz)h_1$ and analogously for $M$. For zero residual exponent choose the locally primitive member of the pair $h_0,h_1$; both values are divisible by $h_1(p)$. This establishes the additive inside root-energy of Theorem 78 without any loss or double counting. Also $b_0=O_l(1)$ by the original norm and nonzero integer leading coefficient.

Inductively assume on a containing ancestor interval of length $J\ge J_0$ that all its true graph nodes vanish $A$, and that its real sup $|g_1|\le Q^{1-\delta_*}$ for fixed $\delta_*>0$ no larger than the original $\delta'$. The interval is on the surviving dense path, so it has at least $J Q^{-\eta/s}$ true nodes. At those nodes $h_1\ne0$ and $|h_1|$ is the common evaluation gcd (because $z$ is integer); its log mass is at most $U$.

Apply the low common-content path pruning of (72.2) **only inside the modulus**, at the original degree capacity $D_{\rm orig}=O_l(s)$. With first-digit activation $m/(\theta D_{\rm orig})$ for low capacities $m\le\theta D_{\rm orig}$, the weighted Euler log bound is $O(H^{\gamma t}+H H^{-K(1-t)})=o(U/s)$ for fixed $t\in(\eta/\lambda,1)$, choosing $\gamma t<1/3$ and $K$ sufficiently large. Choose $\sigma<1$ with $\sigma t\lambda>\eta$, and $\theta$ sufficiently small so the low threshold $\delta_{\rm lo}>\theta(D_{\rm orig}/s)\lambda\sigma$ is arbitrarily small. The bound (72.2) now removes a negligible fraction of nodes with inside low content at least $\delta_{\rm lo}U$, uniformly over $J\ge J_0$. There is **no outside low-content pruning**. Let $m$ be the count after the prune.

Quantize high inside first digits at step $m_0=\lfloor\kappa_0D_{\rm orig}\rfloor$ with $\kappa_0\ll\theta$ as in (78.1). Rounding loses at most $O(\kappa_0/\theta)U$. Rankin on the actual inside support shows that the dictionary of possible quantized products $z'$ has size $\le\exp(\epsilon_d U/s)$ for arbitrarily small fixed $\epsilon_d$: choose tiny fixed exponent $t_c>0$, then $\gamma>1/3$ with $\gamma(1-t_c)<1/3$ and $\gamma t<1/3$, and large fixed $K$ for both tail bounds. Bin outside total log content of $h_1(p)$ into a fixed mesh $[aU,(a+\epsilon_a)U]$, $0\le a\le1$. A largest combined group has $m_g\ge m\exp[-(\epsilon_d+o(1))U/s]$ nodes, and
\[
 |h_1(p)|\le z' Q^{a+\epsilon_v},\qquad |h_0(p)|\le L_0 Q^{-1+o(1)}|h_1(p)|
\]
with arbitrarily small fixed $\epsilon_v$ from low cutoff, rounding and bin width.

In every consecutive disjoint block of $\lceil s^4\rceil$ group nodes, inside root energy (78.2), with actual degree $d+O(1)$, gives mean log separation at least $(b_0U+\log z')/(d+O(1))-o(U/s)$. Apply (153.3) on the disjoint set of outside primes with (153.4); mean exterior content at least $aU$ yields an additional $a^2 U/(K_0 s)-o(U/s)$, including negligible diagonal error. Thus each block's physical span is at least the exponential of
\[
 S_0=\frac{b_0U+\log z'}{d+O(1)}+\frac{a^2 U}{K_0s}-o(U/s).
\]
Choose $d+1$ group nodes evenly spaced in rank. Consecutive physical separations are at least $m_g\exp(S_0)/\operatorname{poly}(s)$ by summing disjoint intermediate blocks. This is possible uniformly even on the first leaf since $\epsilon_d<\lambda-\eta$ and $U/s\gg\log H$. Interpolate to the **entire** containing ancestor of length $J_{\rm new}\le m Q^{\kappa/s}$. The Lagrange amplification has base-$Q$ log at most
\[
 x(\kappa+\epsilon_d)-b_0-\log z'/U-xa^2/K_0+o(1).
\]
Multiply the values back by $C_i$, exactly cancelling $b_0$ and also cancelling $\log z'$. On the extended real interval obtain
\[
 |g_1|\le Q^{a-xa^2/K_0+x\kappa+\epsilon_*},\qquad |g_0|\le L_0Q^{-1+a-xa^2/K_0+x\kappa+\epsilon_*+o(1)},
\]
for arbitrarily small fixed $\epsilon_*>0$.

Over $a\in[0,1]$, the maximum of $a-xa^2/K_0+x\kappa$ is $1-x/K_0+x\kappa$ if $x\le K_0/2$ and $K_0/(4x)+x\kappa$ otherwise. At the limiting $(\lambda,K_0,\kappa)=(3/4,4/3,21/44)$ on $x\in[1/2,4/3]$, the first expression decreases, the second is convex; their endpoint and junction values are $19/22,9/11,39/44$. The maximum is strictly less than .89. By continuity all parameters can be fixed with the required strict margins near these limits, absorbing the errors while the final exponent remains below 1. Choose $\delta_*>0$ no larger than $\delta'$ and within the strict margin. Every true graph node of this extension satisfies
\[
 |A(p,z)|\le |g_0(p)|+z|g_1(p)|<L_0,
\]
while $L_0\mid A(p,z)$ from full ideal membership. All such nodes therefore vanish on the same initial factor, and $|g_1|<Q^{1-\delta_*}$ is preserved. Choose the largest mandatory ancestor of length at most $mQ^{\kappa/s}$ or the root; it is strictly larger because $m\ge(1-o(1))JQ^{-\eta/s}$ and $\kappa>\eta$. Every step uses the original fixed resultant bound, not a repeatedly enlarged error. The process reaches the root of length comparable to $Q$ with $\sup|g_1|\le Q^{1-\delta_*}$. Real interpolation of the integer leading coefficient gives
\[
 1\le|\operatorname{lc}(g_1)|\le Q^{1-\delta_*}(cQ)^{-d}\exp(O(d\log(d+2)))<1,
\]
a contradiction since $d\asymp s\to\infty$. The graph count is thus $O(Q^{1-\eta_0/s})$ for every admissible fixed $\eta_0$ arbitrarily close to $21/44$.

## E. Transfer and verification

Use the full compact transfer in Theorems 80--89: the rare-prefix and quadruple retained entropy count and its medium-label depletion are unchanged. The graph/imbalance penalty is now $(\eta_0/2)A_{\rm cr}^2G_*$ instead of $(3/16)A_{\rm cr}^2G_*$, where $U\sim A_{\rm cr}H^{2/3}(\log H)^{1/3}$. With parameters fixed inside strict margins and then approaching the indicated limits, the optimized coefficient is
\[
 \inf_{A_{\rm cr}>0}\left\{\frac{2}{3A_{\rm cr}}+\frac{21}{88}A_{\rm cr}^2\right\}
 =\frac{(504/11)^{1/3}}4=\left(\frac{63}{88}\right)^{1/3}.
\]
The elementary high-row cutoff coefficient 1 remains strictly larger than this value; exterior compact bins and dyadic shell sums are handled exactly as in Theorem 89. This proves (153.1). No growing-degree limit is asserted: for a given $\varepsilon$ the lattice degree and every auxiliary parameter are fixed before $X\to\infty$. The improved coefficient is claimed here only for the positive-unit shift. Prior statements of uniformity in other shifts retain their previous constants until their own hypotheses are checked.

**Verification status.** The factor allocation, full residue-tree Green identity, nonlinear dual determinant, tightened outside resultant budget, exact content cancellation, inside-only low pruning and quantization, dense ancestor induction, strict uniform interpolation margin, integer leading coefficient contradiction and global transfer have independent internal mathematical audits. The key propagation proof passed two independent end-to-end checks; the component notes preserve exact details, previous failed low-content attempts, and separate audits. This is a manuscript theorem with internal checks, not an end-to-end Lean formalization or externally peer-reviewed result. See `proofs/erdos828_rank_final_linear_propagation_quadratic_energy.md`, `proofs/erdos828_global_final_resultant_tree_energy.md`, `proofs/erdos828_global_final_weighted_dual_quadratic_count.md`, `proofs/erdos828_rank_final_dual_rectangular_nonlinear_count.md`, and `proofs/erdos828_rank_final_linear_universal_crt_center.md`. The earlier conditional coefficient statements in those historical notes are superseded by the completed propagation proof here. Neither wall nor the fixed-power counting question is settled. $\square$




# Reference-row enhanced dual determinant and the cubic nonlinear threshold

**Theorem 158.** For every fixed $\varepsilon>0$,
\[
 N(X)\ll_\varepsilon \sqrt X\exp\!\left[-\left((3/4)^{1/3}-\varepsilon\right)(\log X)^{1/3}(\log\log X)^{2/3}\right]. \tag{158.1}
\]
The coefficient $0.9085602964\ldots$ supersedes Theorem 153. The improvement is a uniform nonlinear leaf bound obtained by inserting two rational reference rows into the local evaluation determinant. It requires no further restriction on the degree of the selected nonlinear factor, no leading-degree estimate, and no new external effective Hilbert irreducibility theorem.

Use the graph and notation of Theorem 153, with $p\asymp Q$, $L_0=BM=Q^s$, $U=\log Q$, $(B,M)=1$, $p z\equiv1\pmod B$, $(p-1)z\equiv1\pmod M$, and $z\le L_0Q^{-1+o(1)}$. Take $\alpha\equiv1\pmod B$, $\alpha\equiv0\pmod M$, $0\le\alpha<L_0$, and $p(p-1)z=L_0t+p-\alpha$, $t\in\mathbb Z$, $|t|\le Z=Q^{1+o(1)}$. The following exact identities are essential because $B$ can share divisors with $p-1$:
\[
 M(Bt-\alpha/M)=p((p-1)z-1),\qquad
 B(Mt-(\alpha-1)/B)=(p-1)(pz-1).
\]
After integer division using the original graph congruences, $Bt\equiv\alpha/M\pmod p$, $Mt\equiv(\alpha-1)/B\pmod{p-1}$. These congruences make sense because $(p,B)=1$ and $(p-1,M)=1$. On a leaf of length $J\asymp Q^{\lambda/s}$ with integer coordinate $h=p-p_0$, the rational reference points
\[
 R_B=(-p_0,\alpha/L_0),\qquad R_M=(1-p_0,(\alpha-1)/L_0)
\]
therefore agree with the coordinates of any graph node modulo $p$ and $p-1$ respectively, with denominators dividing $B$ and $M$ respectively.

Assume a nonlinear selected active factor of dependent degree $b\ge2$ (Theorem 153B). As before apply the dual substitution, clearing denominators by $p^b(p-1)^b$ and stripping powers of $p,p-1$ and scalar content. All leaf nodes lie on one irreducible polynomial $G(h,t)$ of $t$-degree $b$ with degree $O_l(s)$ and log height polynomial in $H$. This argument does not require the two reference points themselves to lie on that curve.

Set $U'=\log Z\sim U$, $a_0=\log J/U'\sim\lambda/s$, and fix a constant $P>0$. Use the monomials $h^i,h^it$ for $0\le i\le D=\lfloor P/a_0\rfloor$. Their number $m$ and sum of weights $V=\sum(a_0i+j)$ satisfy
\[
 a_0m=2P+o(1),\qquad a_0V=P^2+P+o(1).
\]
Every nonzero linear combination has $t$-degree at most one, so cannot be a multiple of the irreducible $G$.

Form the square evaluation determinant with two reference rows cleared to integer rows by multiplying by $B,M$ respectively, and $m-2$ graph rows in a single smooth residue class of $G$ modulo an auxiliary prime $r$. Choose $r$ coprime to $L_0$ and to $p_i(p_i-1)$ for each graph row. For each such row, by CRT subtract integer multiples of the two cleared reference rows: modulo $p_i$ choose coefficient $B^{-1}$ for the first and zero for the second; modulo $p_i-1$ choose zero for the first and $M^{-1}$ for the second. Every entry in that transformed row is divisible by $p_i(p_i-1)$. This extracts the **entire** product $\prod_i p_i(p_i-1)$, including repeated prime factors across distinct rows. Independently, the local implicit power series at a smooth class (Theorem 153C) makes the determinant divisible by $r^{(m-2)(m-3)/2}$: expand only the graph rows in the local parameter, leaving both reference rows fixed; repeated powers yield equal evaluation vectors, and surviving distinct powers have at least the indicated total exponent. The two divisibilities multiply because of our exclusions on $r$.

At true points the column bounds are $J^i Z^j$, $j=0,1$. Relative to these the integer reference row entries are bounded by $B(3Q/J)^D$ and $M(3Q/J)^D$ respectively, since their rational $t$-coordinates have bounded magnitude. The archimedean determinant bound is
\[
 \log|\det|\le\log(m!)+U'V+\log L_0+2D\log(3Q/J).
\]
Subtracting the guaranteed rowwise divisibility of log at least $2(m-2)U-O(m)$ gives
\[
 \log\left|\frac{\det}{\prod_i p_i(p_i-1)}\right|
 \le\frac{U'}{a_0}[P^2-P+\lambda+o(1)].
\]
Hence choose primes $r$ with $\log r>(\xi(\lambda,P)+\epsilon_0)\log J$ for any fixed $\epsilon_0>0$, where
\[
 \xi(\lambda,P)=\frac{2(P^2-P+\lambda)}{(2P)^2}
 =\frac12-\frac1{2P}+\frac{\lambda}{2P^2}.
\]
The remaining $r$-divisibility forces the determinant to vanish. At $P=2\lambda$ the expression is $1/2-1/(8\lambda)$, which tends to $1/3$ as $\lambda\uparrow3/4$.

As before the required polynomially many primes in the indicated dyadic interval exist. Every nonsingular integral point is smooth modulo at least one such prime not dividing $L_0p(p-1)$, since the total log of the nonzero derivative and excluded integers is polynomial in $H$. Singular rational points or rational points of a non-absolutely-irreducible $G$ cost only a polynomial by Bezout. For a fixed admissible smooth class, the two reference rows are independent (columns 1 and $h$ suffice). Vanishing of all the indicated square determinants therefore makes the rank of the reference rows and all point rows less than $m$: otherwise extend the two independent reference rows to a basis. Consequently a nonzero auxiliary rational polynomial in the selected monomials vanishes on all class points, and is not divisible by $G$. Bezout bounds the number per class by a polynomial in $H$. There are at most $\deg G\,r$ smooth classes. This proves uniformly for every $b\ge2$,
\[
 \#\text{nonlinear leaf labels}\ll_{l,\epsilon_0} H^{O(1)}J^{1/2-1/(8\lambda)+\epsilon_0}.
\]
A mandatory dense leaf of Theorem 153B cannot be nonlinear if $\eta<\lambda/2+1/8$. Thus the graph exponent $\eta$ can tend to $1/2$ from below by taking $\lambda\uparrow3/4$. The linear propagation of Theorem 153D still holds with $\kappa>\eta$ near .505: at limiting $K_0=4/3$, over $x\in[1/2,4/3]$, the maximum of $a-xa^2/K_0+x\kappa$ for $0\le a\le1$ is less than .924 at $\kappa=.505$. This follows from the same endpoint/convexity split; thus the strict bound below one is uniform and all previous inside-only pruning, grouping, ancestor induction and terminal contradiction apply unchanged. With all constants chosen fixed before $X\to\infty$, the quadruple entropy transfer gives
\[
 \inf_{A_{\rm cr}>0}\left\{\frac{2}{3A_{\rm cr}}+\frac14 A_{\rm cr}^2\right\}=(3/4)^{1/3},
\]
with the high-row cutoff coefficient 1 still strictly larger. This proves (158.1). $\square$

**Verification and limitations.** Independent mathematical audit and coordinator reread passed the exact divided congruences, no overlap loss in rowwise product divisibility, independent local prime determinant valuation, reference row height cost, polynomial degree and height uniformity, rank argument with reference rows, and full linear propagation and entropy parameter transfer. The reference construction has a separate complete source proof `proofs/erdos828_global_final_dual_reference_determinant.md`. An independently developed quotient-lattice alternative is recorded separately with its own status. The new coefficient is an improvement in the stretched-exponential factor, still strictly short of any fixed power $X^{1/2-\delta}$. No proof of either wall, no claim of external peer review or complete Lean formalization.




# Quotient-lattice determinant and adaptive endpoint dictionary

**Theorem 159.** For every fixed $\varepsilon>0$,
\[
 N(X)\ll_\varepsilon \sqrt X\exp\!\left[-\left((87/100)^{1/3}-\varepsilon\right)(\log X)^{1/3}(\log\log X)^{2/3}\right].\tag{159.1}
\]
The coefficient $0.9546402709\ldots$ supersedes Theorem 158. The new input is a determinant in the **quotient** of the ideal lattice by the selected active factor, using the product of successive minima, together with a numerical dictionary of only the high coefficients of a quadratic factor. This is a genuine unconditional improvement, not a fixed power below one-half. All constants, including the original and new lattice degrees, are fixed for a given accuracy before taking $X\to\infty$.

## A. Exact quotient lattice and its covolume

Work with the compact actual graph of Theorem 153 and retain the preprocessing of Theorem 89. In this sector the rare complete prefix $C_0$ has $\log C_0=o(H)$, the remaining retained rows have the near-crossing sizes and number $O(s)$, and $\Omega(B)=O_K(G_*)$ by the multiplicity cutoff of Theorem 87 and $\log k=O(\log H)$. Here $H=\log X$, $L_0=BM$, $sU=\log L_0=(1-o(1))H$, $U=\log Q$, $J=Q^{\lambda/s+o(1/s)}$, and $Y=\lceil L_0Q^{-1+o(1)}\rceil$. Take integer origin $p_0$ and integer dyadic leaf length (constant factors have no effect). The ideal is $I=(L_0,(p-\zeta)z-1)$ as before.

Let $A=CF\in I^b$ be the active factor selected by Theorem 153B, with primitive irreducible $F$, $b=\deg_zF$, $d=\deg_pF$. The scalar $C$ is exactly the weighted Gauss content allocation, supported on $L_0$. Write its scaled Mahler measure as $\mathcal M(A)=L_0^bQ^{-E}$ and $V=b-E$, where $E$ has a fixed positive lower margin. Coefficients and values in scaled coordinates are bounded by $\mathcal M(A)Q^{o(1)}$ since the original degrees are fixed in $z$ and $O(s)$ in $p$.

Choose a separate test rectangle of $z$-degree $m\ge b$ and $p$-degree $D\ge d$; let $\Lambda_{m,D}$ be the lattice $I^m$ intersected with integer polynomials in the rectangle, with Euclidean norm in the scaled coefficient coordinates. Let $\mathcal K$ be the linear space of multiples of $F$ in this rectangle. Its dimension is $n_K=(m-b+1)(D-d+1)$ and its exact integral kernel is
\[
 \Lambda_{m,D}\cap\mathcal K=A\Lambda_{m-b,D-d}.\tag{159.2}
\]
Indeed a rational polynomial in the kernel is divisible by $F$ over $\mathbb Q$ (solve the rational coefficient equations), and primitive Gauss gives $P=FS$ with integer $S$ of the indicated bounded degrees. For $q^e\Vert B$, $c=v_q(C)=eb-v_e(F)$ by the exact allocation. The membership $P\in I^m$ implies $v_e(S)\ge e(m-b)+c$. Every Laurent $w=pz-1$ coefficient with index $j\le m-b$ has valuation at least $e(m-b-j)+c\ge c$, so every original coefficient of $S$ is divisible by $q^c$. Repeat at $M$ with $w=(p-1)z-1$; then $C\mid S$ and $S/C\in I^{m-b}$ by Laurent saturation and CRT as already proved. The reverse inclusion is multiplication of ideals. This proves (159.2).

Let $\pi$ be orthogonal projection onto $\mathcal K^\perp$ in scaled coordinates. The kernel is rational (both scales are integers or rational), so the projected lattice is discrete, of rank $n=b(D+1)+(m-b+1)d$. Its normalized covolume is
\[
 \Delta=\frac{\det\Lambda_{m,D}}{L_0^{mn}\det(\Lambda_{m,D}\cap\mathcal K)}.
\]
Multiplication by $A$ increases Euclidean volume in the smaller rectangle by at least $\mathcal M(A)^{n_K}$. To see this, order the smaller rectangle's standard monomial basis lexicographically. At a Gram--Schmidt step the distance to the prior products is the infimum of $\|A(X,Z)(X^iZ^j+\sum_{\rm earlier}c_{uv}X^u Z^v)\|_2$. The second factor has lex-leading monomial coefficient 1, so its Mahler measure is at least 1 by iterated Jensen. Multiplicativity and $L^2$ norm at least Mahler give each distance at least $\mathcal M(A)$. Taking their product proves the volume claim. Thus
\[
 \det(\Lambda_{m,D}\cap\mathcal K)\ge\mathcal M(A)^{n_K}\det\Lambda_{m-b,D-d}.
\]
The exact triangular determinant of Theorem 72 gives, for fixed integer $a\ge0$, $D'=R_1s+O(1)\ge a$,
\[
 \log_Q\frac{\det\Lambda_{a,D'}}{L_0^{a(a+1)(D'+1)}}=s\mathcal F(a,R_1)+o(s),\qquad
 \mathcal F(a,R_1)=\frac{a+1}{2}\left(\frac{a(a+2)}3-aR_1+\lambda R_1^2\right).
\]
This is the sum of the triangular diagonal exponents $i\log J+j\log Y-\min(i,j)\log L_0$, since the sum of $j-\min(i,j)$ equals $a(a+1)(a+2)/6$. Hence with $x=d/s$, $R_1=D/s$,
\[
 \log_Q\Delta\le s[\mathcal F(m,R_1)-\mathcal F(m-b,R_1-x)+E(m-b+1)(R_1-x)]+o(s).\tag{159.3}
\]

## B. Quotient-lattice point count from the product of successive minima

Minkowski's second theorem on successive minima in $n$ dimensions gives $n$ independent vectors of the normalized projected lattice $L_0^{-m}\pi\Lambda_{m,D}$ whose product of Euclidean norms is at most $\Delta\exp(O(n\log(n+2)))$. Each vector represents a rational polynomial in scaled coordinates equal on the curve to its lift $P_i/L_0^m$, $P_i\in\Lambda_{m,D}$, so at true graph nodes its value is an **integer**, even though the projected coefficients need not be integral. At graph nodes all scaled monomials have modulus at most one. The determinant of $n$ evaluation rows is therefore bounded in absolute value by $\Delta\exp(O(n\log(n+2)))$. If this is less than one, it vanishes directly. Otherwise choose auxiliary primes $r$ not dividing $L_0$ and smooth residue classes of $F$ in the original coordinates. The integer lifts give the $r$-adic determinant divisibility $r^{n(n-1)/2}$ by the integral implicit series argument of Theorem 153C (no extra primes dividing projection denominators are needed). Take primes with log above $(\Theta+\xi)U/s$, where $\Theta$ is a nonnegative upper bound for
\[
 \frac{2[\mathcal F(m,R_1)-\mathcal F(m-b,R_1-x)+E(m-b+1)(R_1-x)]}{[bR_1+(m-b+1)x]^2}.
\]
The strict fixed $\xi>0$ absorbs the polynomial factors and the errors in (159.3). The determinant vanishes. Polynomially many primes suffice to cover all nonsingular integral nodes, as before: their coordinate log heights and those of the coefficients and nonzero derivatives are polynomial in $H$. There are at most $\deg F\,r$ smooth residue classes. In each class either fewer than $n$ nodes exist or a nonzero rational combination of the independent quotient vectors supplies a second polynomial not divisible by $F$. Bezout then bounds the class count by a polynomial in $H$. Rational coprimality here also excludes a common absolute factor because $F$ is irreducible over $\mathbb Q$; singular rational points cost only polynomially many. This proves count $\ll H^{O(1)}Q^{(\Theta+\xi)/s}$.

Now take $D=\lceil u m s\rceil$ with fixed $u>0$ and sufficiently large fixed test degree $m$ (chosen **after** the original fixed lattice degree). Expanding the quadratic expression in $R_1=um+o(1)$ gives, after division by $m^2$, the uniform fixed-parameter limit
\[
 \Theta\le\max\left(0,\frac{b(1-2u+\lambda u^2)+x(-1+2\lambda u)+2Eu}{(bu+x)^2}\right),\tag{159.4}
\]
up to arbitrarily small fixed slack. This is the new quotient count. It pays the product of independent function norms, not an assumed collection of individually short auxiliary polynomials. All parameter ranges below stay compact and $u$ bounded away from zero, so a sufficiently large **fixed** test degree is uniform.

## C. Adaptive numerical dictionary for the quadratic top coefficient

Let $b=2$, $g_2$ the leading $z^2$ coefficient of $A$, $t=\deg g_2/s$, $W=V-\lambda t$. The integer leading coefficient gives $W\ge-o(1)$, $t\le2/\lambda+o(1)$, and as in Theorem 153C $t\ge1-o(1)$. Both endpoints cannot vanish because then the nonzero integer polynomial $g_2$ is divisible by $p(p-1)$, while its sup on the leaf is $<Q^2$. Choose a nonzero endpoint $e_0\in\{0,1\}$; its value is divisible by $Z_0^2$, where $Z_0=B$ or $M$ respectively. Write
\[
 g_2(e_0)=r Z_0^2,\quad r\in\mathbb Z,\ r\ne0,\quad y=t-1,\quad R=(\log|r|)/H.
\]
Extrapolation from the leaf gives $0\le R\le y+o(1)$ since $\log Z_0=(1/2+o(1))H$. Rather than encode all coefficients $c_i$ in $g_2(p_0+h)=\sum_i c_i h^i$, encode $r$ and only the high coefficients $i\ge j$, with $j/s=R+1/2-\epsilon_d+o(1)$ for tiny fixed $\epsilon_d>0$ (bin $R$ with sufficiently small fixed resolution and floor). The coefficient bound is $|c_i|\le Q^{V+o(1)}J^{-i}$, and the unknown lower terms contribute an uncertainty at the endpoint of at most
\[
 Q^{j+O_l(1)}=\exp((R+1/2-\epsilon_d+o(1))H).
\]
For each fixed $r$, distinct positive $Z_0$ in this size window give values $r Z_0^2$ separated by at least $|r|Z_0$, of log $(R+1/2+o(1))H$. Thus the high coefficients and $r$ determine at most one $Z_0$. This is strict interval uniqueness, not an assumed distribution of moduli.

Recover $M$ directly if $Z_0=M$. If $Z_0=B$, enumerate $k$ (polylogarithmic choices) and the actual rare complete prefix $C_0$ of log $o(H)$ (subpower dictionary). Each remaining prime $p$ of $M$ satisfies $p-1\mid B$, so there are at most $\tau(B)\le 2^{\Omega(B)}=\exp(O_K(G_*))$ row options, and $O(s)$ remaining rows. Their dictionary has cost $\exp(O(sG_*)+o(H))=\exp(o(H))$. No global inverse-totient multiplicity bound is assumed. The possible $M,k$ determine only $O(Q)=\exp(o(H))$ graph labels and hence solutions in each critical bin. The degree, origin $p_0$, endpoint and fixed real-parameter bins also cost $\exp(o(H))$.

For $a=j/s\approx R+1/2$, the dictionary exponent divided by $H$ is at most
\[
 R+(t-a)V-\frac\lambda2(t^2-a^2)+o(1)+O_l(\epsilon_d+\text{bin width}).
\]
The expression is convex in $R$. At endpoints $R=0,y$ it gives the maximum
\[
 D_{\rm dict}(t,W)=\max\{(y+1/2)W+(\lambda/2)(y+1/2)^2,\ y+W/2+\lambda/8\}.\tag{159.5}
\]
At limiting $\lambda=3/4$, for $0\le y\le2/5$ and $W\le W_0=4/5-2y$, the two bounds are respectively
\[
 \frac{79}{160}+\frac7{40}y-\frac{13}{8}y^2\le .498462\ldots<\frac12,
 \qquad \frac{79}{160}=.49375.
\]
This is a fixed-power-sparse class of retained cores, even after charging all bins and errors. In the remaining class one may use $W\ge\max(0,14/5-2t)-o(1)$.

## D. Nonlinear factors at the strengthened threshold

Write $t=\deg g_b/s$, $W=V-\lambda t$, $x=\deg_p F/s\ge t$. The quotient expression (159.4) becomes
\[
 \Theta\le\max\left(0,\frac{b-x+b\lambda u^2+2\lambda(x-t)u-2Wu}{(bu+x)^2}\right).
\]
At limiting $\lambda=3/4$, set $\theta=.17$. Given lower bound $W\ge W_0\ge0$, take $u=(W_0+\theta b t)/(b(\lambda-\theta b))$ for $b\le4$. The difference of the numerator and $\theta(bu+x)^2$ is decreasing in $x\ge t$ when $W_0<b/2$, since its derivative is $-1+2W_0/b-2\theta(x-t)<0$. At $x=t$ its value is
\[
 P_b(t)=b-t-\theta t^2-\frac{(W_0+\theta b t)^2}{b(\lambda-\theta b)}.\tag{159.6}
\]
For $b=2$ choose $W_0=\max(0,14/5-2t)$ from (159.5). On $1\le t\le7/5$ this is an increasing concave quadratic $P_2(t)$ (its derivative is positive at the right endpoint), where $P_2(7/5)=-39/4100<0$. For $t\ge7/5$ it is strictly decreasing. Thus $\Theta<.17$ with a fixed uniform margin on the fixed-degree range, absorbing all small perturbations and test-degree errors.

For higher factors use the first $z$-derivative of $A\in I^b$, which lies in $I^{b-1}$ by Leibniz. At true graph nodes it has integer value divisible by $L_0^{b-1}$. Its norm divided by that modulus is $\le Q^{1-E+o(1)}=Q^{V-(b-1)+o(1)}$. If $V<b-1-$ a fixed margin, all dense leaf nodes vanish both $F$ and $F_z$, which are coprime (positive $z$-degree, characteristic zero), contradiction by Bezout. Therefore for dense selected factors $V\ge b-1-o(1)$, or $W\ge\max(0,b-1-\lambda t)-o(1)$.

The Hasse endpoint divisibility of Theorem 153C also gives $t\ge\lceil(b+1)/2\rceil/2-o(1)$: the two multiplicities add to less than $b$ since otherwise the integer polynomial $g_b$ would have value $\ge Q^{b-o(1)}$ at a nonzero leaf integer, contrary to its strict sup bound. One endpoint has first nonzero Hasse derivative of order $j\le\lfloor(b-1)/2\rfloor$, divisible by $Z_0^{b-j}$; extrapolation supplies the degree bound. Thus $t\ge1-o(1)$ for $b=3$ and $t\ge1.5-o(1)$ for $b=4$. Take $W_0=\max(0,b-1-.75t)$. Then $W_0<b/2$ on the respective ranges, and on the positive branch the derivative in (159.6) is $1-2/b-(3/2)t/b\le0$. The endpoint values are $P_3(1)=1.83-1.76^2/.72<-2.4$, $P_4(1.5)=2.1175-2.895^2/.28<-27.8$. Beyond the positive branch it decreases. Both factors are pruned at $\Theta<.17$. For $b\ge5$ the self-contained generalized Hasse dual bound of Theorem 153C gives exponent in base $Q^{1/s}$ at most $\lambda/b\le.15$ at the limit, strict surplus.

## E. Sharper degree-dependent linear propagation and transfer

In the linear case retain the actual fixed degree-dependent exterior resultant budget from (153.4): $K(x)=1+x-\lambda x^2+\epsilon_K$ rather than its constant maximum $4/3$. For fixed $\kappa=.585$ and limiting $\lambda=.75$, $x\in[1/2,4/3]$, the interpolation exponent of Theorem 153D satisfies, by completing the square,
\[
 a-\frac{x a^2}{K(x)}+x\kappa\le \frac{K(x)}{4x}+x\kappa
 =\frac14+\frac1{4x}+x(\kappa-.1875).
\]
Here the limiting $\epsilon_K=0$ suffices; small positive errors are absorbed later. Convexity, or $1/x\le11/4-(3/2)x$ on the displayed interval, bounds this by $.9675<1$ (the other endpoint is $.94875$). The inside-only low pruning requires merely $\eta<\lambda$ and the high-content quantization still has arbitrary fixed dictionary slack, so these strict margins allow $\eta$ tending to $.58$. The fixed original resultant, scalar-content cancellation, mandatory containing dense ancestor, propagation of **all** graph nodes by full ideal divisibility, and final leading-coefficient contradiction are exactly those of Theorem 153D. No accumulated error enters with the number of ancestors.

Choose $\lambda<3/4$ arbitrarily close to the limit and $\eta_0<\eta<\lambda-.17$. The above nonlinear and linear arguments eliminate every dense leaf after once discarding the power-sparse adaptive dictionary sector. Thus the graph exponent may approach $29/50=.58$. As before the retained quadruple entropy and compact/exterior transfer of Theorem 89 are unchanged, except for the graph term $\eta_0 A_{\rm cr}^2/2$. Minimize at the limiting value:
\[
 \inf_{A_{\rm cr}>0}\left\{\frac2{3A_{\rm cr}}+\frac{29}{100}A_{\rm cr}^2\right\}
 =\frac{(1392/25)^{1/3}}4=(87/100)^{1/3}.
\]
The high-row cutoff coefficient 1 and previous compact exterior margins remain strictly larger; power-sparse deletions are negligible. This proves (159.1). $\square$

**Verification status.** Two independent mathematical audits passed the exact normalized ideal quotient, its kernel and Gram lower bound, successive-minima product and integer-lift p-adic determinant, adaptive coefficient and endpoint quotient dictionary, subpower $B\mapsto M$ recovery using the preprocessed prefix/plateau, all fixed numerical inequalities and degree ranges, first-derivative divisibility, refined fixed-resultant linear propagation and unchanged global transfer. Full sources `proofs/erdos828_rank_final_quadratic_quotient_dictionary_graph.md` and `proofs/erdos828_rank_final_adaptive_endpoint_dictionary_graph.md` preserve the intermediate weaker parameter variants and both independent checks. No external peer review or end-to-end Lean formalization is claimed. Neither wall nor the unrestricted power-saving exponent question is settled.




# Exponent-pair endpoint dictionary and graph parameter 0.6004

**Theorem 160.** For every fixed $\varepsilon>0$,
\[
 N(X)\ll_\varepsilon \sqrt X\exp\!\left[-\left((4503/5000)^{1/3}-\varepsilon\right)(\log X)^{1/3}(\log\log X)^{2/3}\right].\tag{160.1}
\]
The coefficient $0.9657038901\ldots$ supersedes Theorem 159. The new ingredient is a distribution estimate for square-root phases in the high-coefficient endpoint dictionary. This is separate from the modular inverse graph determinant itself. The leading exponent on $X$ is still $1/2$.

## A. Adaptive endpoint reconstruction with classical exponential sums

Keep the hard profile and notation in Theorem 159C. For a quadratic selected active factor choose a nonzero endpoint $e_0$, $g_2(e_0)=rZ_0^2$, $r\in\mathbb Z,\ r\ne0$, $Z_0=B$ or $M$, $t=\deg g_2/s$, $y=t-1$, $R=\log|r|/H\le y+o(1)$ and $W=V-\lambda t$. It suffices to treat $t\le3/2+o(1)$ for the dictionary. Bin the sign and $N_0\le|r|<2N_0$ with $\log N_0/H=R+o(1)$ (dyadic bins, $O(H)$ choices). Encode high coefficients $i\ge j$, with $j/s=a\approx1/2+\zeta_R$ minus a tiny fixed precision margin. This determines known endpoint contribution $A_0$, with unknown lower terms of magnitude at most $X^{a+o(1)}$. If $\zeta_R\le R$, the actual endpoint has size $X^{1+R+o(1)}$, so $A_0$ has the same sign as the endpoint. Every admissible $r$ in its bin satisfies
\[
 \left|\sqrt{|A_0|/|r|}-Z_0\right|\le X^{a-R-1/2+o(1)}.
\]
With the precision margin each such $r$ determines at most one $Z_0$; we no longer need to encode $r$ itself if the admissible pairs can be counted more economically.

Use the classical exponent pairs $(k,l)=(1/6,2/3),(2/7,4/7)$ in Montgomery--Vaughan, *Multiplicative Number Theory II*, [Definitions 16.1--16.2, equation (16.58), Table 16.1](https://personal.science.psu.edu/rcv4/Vol2/Vol2.pdf#page=43). For the exact model phase $-h\sqrt{|A_0|}r^{-1/2}$ the model exponent is $3/2$, scale $h\sqrt{|A_0|}/2$, and the derivative-closeness error is zero. The classical estimate gives, for positive integer frequency $h$,
\[
 \left|\sum_{N_0\le r<2N_0} e(h\sqrt{|A_0|}r^{-1/2})\right|
 \ll(h X^{1/2-R+o(1)})^k X^{Rl+o(1)}+h^{-1}X^{R-1/2+o(1)}.
\]
The pairs are obtained by the classical $A,B$ processes and listed in the cited table. All phase hypotheses are satisfied, including positive scale; near $R=1/2$ the second term is still $X^{o(1)}$. Apply Erdős--Turán discrepancy for the interval near an integer, truncating frequencies at $\lfloor X^{R-\zeta_R}\rfloor$ with $\zeta_R=(k/2+lR)/(1+k)\le R$. The interval-length and cutoff terms are $X^{\zeta_R+o(1)}$, as is the harmonic sum of the first frequency bound, since $k/2+(l-k)R+k(R-\zeta_R)=\zeta_R$. The second term is negligible for $R\le1/2+o(1)$. At transitions use direct encoding of $r$ when its exponent is no larger. Minimizing between these three options gives the continuous increasing function
\[
 \zeta_R=\begin{cases}
 R&0\le R\le1/6,\\
 (8R+1)/14&1/6\le R\le5/16,\\
 (4R+1)/9&5/16\le R\le1/2.
 \end{cases}
\]
With cutoff index $a=1/2+\zeta_R-$ a small margin, there are at most $X^{\zeta_R+o(1)}$ choices of positive $Z_0$ per high-coefficient tuple. Counting low-range $r$ directly gives the same cost. Bins and small outward errors are treated with fixed precision margins. Recovery $B\mapsto M$ is the already justified rare-prefix and predecessor-divisor subpower dictionary, not a global inverse-totient bound.

Counting the high coefficients now yields normalized dictionary cost
\[
 \zeta_R+(t-1/2-\zeta_R)W+(\lambda/2)(t-1/2-\zeta_R)^2
\]
up to arbitrarily small fixed errors. Convexity in $\zeta_R$ and monotonicity of the preceding piecewise function let us take the maximum at 0 and $z=\zeta_y$. Define $a_0=y+1/2$, $b_0=a_0-z$. Thus the dictionary exponent is bounded by
\[
 \max\{a_0 W+(\lambda/2)a_0^2,\ z+b_0 W+(\lambda/2)b_0^2\}.\tag{160.2}
\]

## B. Exact rational optimization

At limiting $\lambda=3/4$, let $\theta=187/1250=.1496$ and fixed dictionary slack $\delta=1/10000$. For $0\le y\le1/2$, put
\[
 W_a=\frac{1/2-\delta-(3/8)a_0^2}{a_0},\quad
 W_b=\frac{1/2-\delta-z-(3/8)b_0^2}{b_0},\quad
 W_0=\max(0,\min(W_a,W_b)).
\]
If $W_0>0$ and $W\le W_0$, (160.2) is at most $1/2-\delta$, a strict power saving after sufficiently small precision errors; if $W_0=0$ no dictionary deletion is necessary. For $t>3/2$ set $W_0=0$. Apply quotient bound (159.4) with the optimized $u=(W_0+2\theta t)/[2(\lambda-2\theta)]$. The numerator excess after subtracting $\theta(2u+x)^2$ is decreasing in $x\ge t$ since $W_0<1$. At $x=t$, the expression is (159.6), which is negative for $t\ge3/2$ by monotonicity, evaluated at that endpoint. On $0\le y\le1/2$ it suffices to prove separately for $W_i=W_a,W_b$ that $S=W_i+2\theta(1+y)>0$ and
\[
 S^2-2(\lambda-2\theta)[2-(1+y)-\theta(1+y)^2]>0.
\]
Here $W_a>0$, $W_b\ge-2\delta$ using $1/2\le b_0\le2/3$, $z\le1/3$, so $S>0$ in both cases. Multiplying by $a_0^2$ or $b_0^2$ gives the four polynomial numerators below, with the indicated positive denominators. In the table $b_j$ refers to the $j$-th range of $z$.

The four exact numerators, with positive denominators indicated, are
\[
\begin{aligned}
 P_a(y)&=\frac{56250000y^4+518020000y^3+143821064y^2-156740904y+46871161}{400000000},\\
 P_{b_0}(y)&=\frac{302760000y^2-260951968y+46871161}{400000000},\\
 240100000000 P_{b_1}(y)&=6793942500y^4+50650410000y^3\\
 &\quad+138563964964y^2-122020090072y+23324394865,\\
 291600000000 P_{b_2}(y)&=12882250000y^4+112881100000y^3\\
 &\quad+128329510920y^2-129658874936y+24825695185.
\end{aligned}
\]

All are convex for $y\ge0$ by their second derivative coefficients. Exact positive lower bounds are obtained as follows. The tangent at $47/200$ on the $a$ range has minimum endpoint value $3962781119621/64000000000000>.0619$. On $b_0$ the derivative at $1/6$ is $-5000999/12500000<0$, hence the minimum is $35367499/1200000000>.0294$. On $b_1$ the derivative at $5/16$ is $-14739991869/179200000000<0$, minimum $457569909/327680000000>.00139$. On $b_2$ the tangent at $137/400$ has minimum endpoint value $1154580662509/1843200000000000>.000626$. These are exact rational expansions and convexity bounds; all margins are strict. Choosing the original lattice parameter $\lambda$ sufficiently near the limit and then the test degree and error tolerances gives surviving quadratic label exponent at most $\theta$, with strict slack.

For $b=3$ the derivative-norm quotient proof of Theorem 159D still works with $\theta=.1496$: $W_0=\max(0,2-\lambda t)<3/2$, $t\ge1-o(1)$, and (159.6) decreases on the positive branch with endpoint strictly negative; beyond that branch it decreases. For $b\ge4$ use the generalized Hasse dual bound of Theorem 153C: the exponent in base $Q^{1/s}$ is at most $\lambda/(b+\lambda\lceil(b+1)/2\rceil/2-o(1))$, at the limit for $b=4$ equal to $6/41=.146341\ldots<\theta$ and smaller thereafter. For $b=1$ preserve the actual exterior resultant $K(x)$ and take $\kappa=.604$. The completion-square interpolation bound $K(x)/(4x)+x\kappa$ on $x\in[1/2,4/3]$ has maximum $.9928333\ldots<1$ by the same endpoint convexity as Theorem 159E. All inside-only cutoff, quantization and ancestor propagation margins still hold with fixed parameter choices.

Hence graph $\eta_0$ may approach $3/4-187/1250=1501/2500=.6004$; the exact same compact transfer minimizes $2/(3A_{\rm cr})+(1501/5000)A_{\rm cr}^2$, with value $(4503/5000)^{1/3}$. High-row cutoff 1 remains strictly larger. This proves (160.1). $\square$

**Verification and status.** The primary exponent-pair definition, exact phase and scale, interval uncertainty, discrepancy bound and dictionary charges, all rational polynomial extrema and the final graph/linear transfer passed independent mathematical audit, as detailed in `proofs/erdos828_rank_final_exponent_pair_endpoint_dictionary.md`. An alternative third-derivative elementary differencing proof yields $(9/10)^{1/3}$, independently audited, in `proofs/erdos828_global_final_square_endpoint_vdc_dictionary.md` with `proofs/endpoint_vdc_dictionary_certificate.py`. The stronger theorem here uses only the cited classical exponent pairs. This is an internally checked written proof and not an end-to-end Lean result or a fixed-power theorem.




# The half-height CRT center and the unrestricted coefficient

**Theorem 161.** For every fixed $\varepsilon>0$,
\[
 N(X)\ll_\varepsilon\sqrt X\exp\left[-\left(
 (37077/40000)^{1/3}-\varepsilon\right)
 (\log X)^{1/3}(\log\log X)^{2/3}\right].\tag{161.1}
\]
Here $(37077/40000)^{1/3}=0.9750230106337872\ldots$. The new ingredient eliminates every quadratic selected active graph factor of normalized leading height $W<1/2$ with fixed strict margin. This is a new leading coefficient, not a smaller fixed X-exponent or a larger asymptotic saving order.

## A. Common center and exact scalar

Keep the hard compact profile of Theorem 89 and all graph notation of Theorems 153, 159 and 160. In particular $\log M=H/2-U/2+O(G_*)$, and $M$ contains the genuine rare prefix $C_0$ of log $m_0=o(H)$ whose count is at most $\exp(m_0-U/2+O(G_*))$, together with at least one retained plateau row of log $U+O(G_*)$. The profile has $\Omega(B)=O_K(G_*)$, and $\omega(M)\le\Omega(\varphi(M))\le\Omega(B)$ because every retained odd row contributes a factor 2 to its predecessor. Hence $\tau(L_0)=Q^{o(1)}$ for $L_0=BM$. This last fact will be needed for summing gcd weights, not just for small-prime sieving.

Fix $0<\beta<1/2$. Consider any leaf admitting a full active quadratic factor $g_0+zg_1+z^2g_2$ with $W\le\beta$ as in Theorem 159. The derivative pair $A=g_1$, $D=2g_2$ belongs to the first power of the original ideal, so coefficientwise
\[
 (p-\zeta)A+D\equiv0\pmod {L_0},\qquad
 \zeta\equiv0\pmod B,\quad\zeta\equiv1\pmod M.
\]
The actual derivative polynomial need not vanish at graph nodes; only ideal membership and height are required. The same leading coefficient comparison as in the active linear case is valid: write $d=\deg D$, so $\deg A=d-1$, $\operatorname{lc}D=a\ne0$, $\operatorname{lc}A=-a$. Indeed the degree-leading residual coefficients that would otherwise be nonzero are divisible by $L_0$ but smaller than $L_0$ in absolute value, by the scaled coefficient bounds and $W\le\beta<1$. In local coordinates $h=p-p_0$, the bounded number of top coefficients of these polynomials satisfy
\[
 |D_{d-j}|\le Q^{\beta+o(1)},\qquad
 |A_{d-1-j}|\le L_0Q^{\beta-1+o(1)}\qquad(0\le j\le3).
\]
This follows from the same weighted Mahler bound, since $J^j=Q^{o(1)}$ for fixed $j$. For clarity the precise degree and coefficient derivation is in the preceding quadratic center proof note, where it is independent of the later choice of cutoff below $1/2$.

The Laurent expansion of $-A/D$ at infinity begins $1/p+c/p^2+c_3/p^3$. Let $R=ac$, an integer by coefficient comparison. The top-next residual gives $B\mid R$, $M\mid R-a$, and
\[
 |a|\le Q^{\beta+o(1)},\qquad |R|\le L_0Q^{\beta-1+o(1)}.
\]
For two such pairs for the same retained core, the determinant of their coefficient vectors is divisible by $L_0$ and has absolute value at most $2L_0Q^{2\beta-1+o(1)}<L_0$. Thus every such leaf has the same reduced rational center $c=R_0/q$, $q\ge1$, $(q,R_0)=1$. Moreover $R_0\ne0$, since $R=0$ would imply $M\mid a$ against its size. Write $a=qt$, $R=R_0t$ with signed integer $t\ne0$. Then
\[
 |t|\le T=\min(Q^{\beta+o(1)}/q,L_0Q^{\beta-1+o(1)}/|R_0|).
\]
All actual scalars are multiples of
\[
 d_0=\operatorname{lcm}\left(\frac B{(B,R_0)},\frac M{(M,R_0-q)}\right).
\]
Conversely $t=d_0$ satisfies both arithmetic center congruences, whether or not a derivative polynomial realizing it exists. In particular $d_0\le T$ whenever there is an actual qualifying leaf.

## B. Scalar-cancelled Laurent phase and large centers

In local coordinate $h=p-p_0$ the Laurent coefficients are $c_2'=c-p_0$, $c_3'=c_3-2cp_0+p_0^2$. Comparing coefficients gives the integer identities
\[
 ac_2'=-A_{d-2}-D_{d-1}=t(R_0-qp_0),
\quad
 a^2c_3'=-a(A_{d-3}+D_{d-2})-D_{d-1}(ac_2').
\]
Out-of-range coefficients are zero. The derivative residual coefficient recurrence gives $ac_2'\equiv a(\zeta-p_0)$ and $a^2c_3'\equiv a^2(\zeta-p_0)^2\pmod{L_0}$. Since $\zeta^2\equiv\zeta$ and $a\zeta\equiv tR_0$, the latter becomes
\[
 a^2c_3'\equiv t^2[qR_0(1-2p_0)+q^2p_0^2]\pmod{L_0}.
\]
Both terms of the exact integer identity for $a^2c_3'$ are divisible by the signed integer $t$. Consequently $W_3=a^2c_3'/t$ is an integer. Divide the congruence by ordinary integer cancellation, not modular inversion:
\[
 W_3\equiv t[qR_0(1-2p_0)+q^2p_0^2]\pmod{L_0/g},\qquad g=\gcd(|t|,L_0).
\]
No division by a nonunit modulo $L_0$ is used. From the coefficient bounds,
\[
 |W_3|\le L_0[qQ^{\beta-1}+(|R_0|/L_0)Q^\beta]Q^{o(1)}.
\]
The quadratic $p_0$ term divided by $L_0/g$ is exponentially negligible. The leaf origin must therefore lie near an integer of a linear phase with positive frequency and tolerance
\[
 \alpha_t=2|t|q|R_0|g/L_0,\qquad
 \Delta_t=g[qQ^{\beta-1}+(|R_0|/L_0)Q^\beta]Q^{o(1)}.
\]
The previous $T$ bounds and $g\le|t|$ give $\alpha_tJ,\Delta_t\le Q^{2\beta-1+o(1)}<1/2$. On the grid of leaf starts of length $O(Q)$ and mesh $J$, a fixed phase therefore has at most $O((Q\alpha_t+1)(1+\Delta_t/(\alpha_tJ)))$ admissible grid starts (count the integer-centered intervals intersecting its image and grid points in each preimage).

Use the elementary gcd expansion $\gcd(t,L_0)=\sum_{d\mid t,\,d\mid L_0}\varphi(d)$ to get $\sum_{t\le T}\gcd(t,L_0)\le T\tau(L_0)$ and $\sum_{t\le T}t\gcd(t,L_0)\le T^2\tau(L_0)$. The known $\tau(L_0)=Q^{o(1)}$ makes these inexpensive. Sum the four terms in the grid bound. The first is $O(Qq|R_0|T^2\tau(L_0)/L_0)\le Q^{2\beta+o(1)}$, the constant sum at most $Q^{\beta+o(1)}$, the third $\sum Q\Delta_t/J\le(Q/J)Q^{2\beta-1+o(1)}$. In the ratio $\Delta_t/\alpha_t$ the gcd cancels exactly, giving $Q^{o(1)}[L_0Q^{\beta-1}/|R_0|+Q^\beta/q]/|t|$; keep the arithmetic restriction $d_0\mid t$, so the harmonic sum costs $O(\log(2T)/d_0)$. Thus the total number of such leaves is at most
\[
 (Q/J)Q^{o(1)}\left[Q^{2\beta-1}+Q^{\beta-1}+\frac{L_0Q^{\beta-2}}{|R_0|d_0}\right].\tag{161.2}
\]
If $|R_0|\ge L_0Q^{\beta-2+\epsilon_0}/d_0$ with fixed $\epsilon_0>0$, all terms are fixed negative powers of $Q$. Multiplying by $J+1$ bounds the labels by $O(Q^{1-\delta_0})$, strict surplus over the graph's $Q^{1-O(1)/s}$ target.

## C. Tiny center and the retained-row reconstruction

Otherwise use the minimal arithmetic witness $t=d_0$: $a_0=qd_0\le Q^{\beta+o(1)}$, $d_0R_0=B r$ with $Br-a_0\equiv0\pmod M$, and
\[
 0<|r|\le M Q^{\beta-2+\epsilon_0+o(1)}.
\]
Choose any actual retained plateau row $P_0$ outside the complete rare prefix and write $M=U_0P_0$, $B=k\varphi(U_0)(P_0-1)$, $P_0=Q^{1+o(1)}$. Given $U_0,k,a_0$, the signed integer $T_0=(P_0-1)r$ occupies one residue class modulo $U_0$, since $(k\varphi(U_0),U_0)=1$. Its absolute value is at most $U_0Q^{\beta+\epsilon_0+o(1)}$. Thus encode $a_0$ in $Q^{\beta+o(1)}$ and the lift in $Q^{\beta+\epsilon_0+o(1)}$ possibilities. Then $P_0-1$ is a positive divisor of the nonzero $T_0$ with $\Omega(P_0-1)=O_K(G_*)$. The absolute size of $T_0$ has log $O(H)$, so enumerating its divisors with this multiplicity cap costs at most $(O(H)+1)^{O_K(G_*)}=\exp(o(U))$. Recover $P_0$ and $M$; no unrestricted inverse-totient multiplicity bound is used.

The rare prefix is preserved intact in $U_0$. Its log is $H/2-3U/2+O(G_*)$, so its dictionary size, using the rare-prefix count and the other factor's trivial size, is at most $\exp(H/2-2U+O(G_*))$. After the center and lift dictionaries and $O(Q)$ exact graph labels per $M,k$, all such cores contribute at most
\[
 \sqrt X\exp[-(1-2\beta-\epsilon_0-o(1))U].\tag{161.3}
\]
Choose $0<\epsilon_0<1-2\beta$. Since $U/G_*\to\infty$, this is a strict stronger-order saving **on this sector**. Combining (161.2) and (161.3), the residual quadratic active factors may be taken to have $W\ge\beta$ for any fixed $\beta<1/2$, after negligible deletions on the old scale. Dense ancestors may be selected on remaining labels; the active factor still has full ideal divisibility and vanishes on all true nodes of the original surviving leaf.

## D. Updated exact graph optimization and linear quotient

Combine the floor $W\ge\beta$ with the exponent-pair dictionary (160.2). The explicit fixed numbers are $\beta=4999/10000$, $\theta=2641/20000=.13205$, and dictionary slack $1/200000$. At limiting $\lambda=3/4$, let $y=t-1$ for quadratic degree ratio $t\ge1$. For $y\le1/2$ use $z=\min(y,(8y+1)/14,(4y+1)/9)$ and define
\[
 W_{\rm allow}(y)=\min\left(\frac{1/2-(3/8)(y+1/2)^2}{y+1/2},\frac{1/2-z-(3/8)(y+1/2-z)^2}{y+1/2-z}\right).
\]
Both functions in this minimum decrease with $y$ (their denominators increase and the second numerator's $1/2-z$ remains positive), so partition $[0,1/2]$ into $100000$ intervals $y_i=i/200000$. On each interval the surviving $W$ is at least $W_i=\max(\beta,W_{\rm allow}(y_{i+1})-1/200000)$, up to arbitrarily small perturbation; otherwise (160.2) is below one-half with strict margin. Each $W_i<1$. The optimized quotient excess (159.6) at $b=2$, $t=1+y$, fixed $W_i$ decreases with $t$. Thus evaluate only the lower endpoint. The exact rational certificate `coordinator_halfheight_graph_exact_certificate.py` independently computes (with rational arithmetic throughout)
\[
 \max_i P_2(1+y_i,W_i)=-53349493279/388720000000000<-.0001372.
\]
For $t\ge1.5$ use $W\ge\beta$ and decreasing $P_2(t,\beta)$; at the boundary it is $-60573953/97180000<0$. These are interval certificates, not sampling in place of a proof: both monotonicities are used to bound every point of each closed interval. Parameter-bin, test-degree and near-limit errors can all be made smaller than the strict gaps. The two higher cases $b=3,4$ use the derivative lower norm in Theorem 159D, with $W_0=\max(0,b-1-\lambda t)$, same monotonicity and endpoint excess respectively $-58151/84924$, $-412807/70976$; for $b\ge5$ the general dual Hasse determinant exponent is below $.123$. Therefore nonlinear labels have graph exponent at most $\theta$.

In the linear case the exact quotient theorem is also applicable ($b=1$). The top coefficient degree equals $x s$, and $W=V-\lambda x\ge-o(1)$. For $x\ge.9$ choose the fixed test ratio $u=.15$. Formula (159.4) gives exponent at most
\[
 \max(0,(1-x+.75u^2)/(x+u)^2)\le187/1764<\theta,
\]
by monotonicity when the numerator is nonnegative. Hence dense linear factors require $x<.9$ up to harmless perturbation. For the remaining $x\in[.5,.9]$ propagate exactly as in Theorem 159E with $\kappa=.622$. The convex bound $K(x)/(4x)+\kappa x$ has endpoint maximum $3869/4000=.96725<1$. This avoids the large-degree linear obstruction; all inside-content and ancestor margins are unchanged. The coefficient therefore follows with graph parameter approaching $.75-.13205=.61795=12359/20000$, and the same retained entropy transfer:
\[
 \inf_{A_{\rm cr}>0}\left\{\frac{2}{3 A_{\rm cr}}+\frac{12359}{40000}A_{\rm cr}^2\right\}
 =\left(\frac{37077}{40000}\right)^{1/3}.
\]
The high-row cutoff coefficient 1 is still strictly larger. All degrees and precision margins are fixed beforehand, not passed to a moving limit in $X$. This proves (161.1). $\square$

**Verification.** Both independent mathematical audits passed exact scalar cancellation before reducing the modulus, gcd-moment bounds and harmonic multiples, the minimal arithmetic witness, preservation of a genuine rare prefix, recovery by modular lifts and restricted divisor enumeration. The optimized nonlinear parameters were checked by exact rational computation with monotone interval certificates; the coordinator independently re-executed the 100,000-bin proof. The linear quotient and propagation are specializations of the earlier independently audited general lemmas, with strict numerical margins given above. Full notes `proofs/erdos828_audit_final_halfheight_quadratic_center_recovered.md`, `proofs/erdos828_rank_final_quadratic_center_pruning.md` and `proofs/coordinator_halfheight_graph_exact_certificate.py/.log`. The improvement is not uniform as $\beta\uparrow1/2$ with $X$; it does not yield a larger asymptotic order for the unrestricted saving. No claim of either wall's closure or a full Lean formalization.


# An outside-predecessor marker criterion for a globally larger saving order

This note gives a sufficient arithmetic input for replacing the scale $G$ by $\omega(G)$ in the unrestricted upper bound. **The forcing input in the final paragraph is open.** The advances proved here are the $3/4$ numerical marker price at subpower heights on the critical population and the full price for a small group of prescribed carriers. Neither proves an unrestricted improvement of order on its own.

Throughout a shell $X/2<n\le X$ set $N=n+1=k\varphi(n)$, $H=\log X$, $L=\log H$ and $G=H^{1/3}L^{2/3}$. Fix an arbitrary constant $K>0$. By the previously proved compact reduction (Theorems 82–83, 87 and their arbitrary-$K$ cutoff version), outside $O_K(\sqrt X e^{-KG})$ solutions it suffices to treat the following profile. A complete initial prime-row product $C$ has log mass $m=o(H)$ and its first omitted prime has log $u+O_K(G)$, where $u\asymp_K H^{2/3}L^{1/3}$. The following low plateau has $h\sim H/(2u)$ distinct rows, each with log $u+O_K(G)$ and total mass $(1/2+o(1))H$. The remaining upper rows have total log mass $(1/2+o(1))H$. We can impose $\max_{p\mid n}\log p\le\eta H$ for any sufficiently small fixed $\eta$ by a once-only fixed-power exclusion. Also $\omega(n)=O_K((H/L)^{1/3})$ and, if needed, $\Omega(N)=O_K(G)$. No assumed pointwise bound on a numerical factor comes from these counting cutoffs for the discarded integers.

The genuine ascending prefix inequality $p_{\rm next}\le O(H)C$ implies $m\ge u-O_K(G+L)$. Divisor logs of $C$ are $O(L)$-dense between $0,m$: if each new log weight is at most the sum of the preceding weights plus $O(L)$, add the shifted copy of their subset-sum interval cover. These facts permit the numerical marker to be priced independently of the size of an individual crossing row.

## 1. Three-quarter price without prescribing the carriers

Let $Q$ be a fixed integer, $F=\log Q$, and suppose
\[
             Q\mid\varphi(n/C),\qquad G\ll F=o(H).
 \tag{O1}
\]
The support restriction in (O1) is deliberate: one may assign all numerical occurrences of $Q$ to rows outside the balancing core. For every fixed $\epsilon>0$, the shell count on the stated remaining profile is at most
\[
 \sqrt X\,\exp\left[-(3/4-\epsilon)F+
 O_{K,\epsilon}(G)+
 O\{\Omega(Q)(1+\log(\Omega(Q)+1)+\log L)\}\right].
 \tag{O2}
\]
All error constants are independent of $Q$ and of the choice of its carriers. Uniformity for the $o(H)$ condition refers to any prescribed uniform rate; alternatively it suffices that $F\le c_\epsilon H$ for a sufficiently small fixed $c_\epsilon$ (with the other compact constants also fixed).

**Balanced marked split.** Choose any allocation of the prime-power occurrences of $Q$ among outside rows, with assigned product $s_p\mid p-1$ on row $p$. Such an allocation exists because $n$ is squarefree and (O1) holds; none of it will need to be recorded for an unknown candidate. Write $f_p=\log s_p$, $0\le f_p<\log p$, $\sum f_p=F$. Use the positive modified weights $\log p-f_p/2$ on the outside rows. The target is $T=(H-F)/2$. Independently retain each upper row with probability $1/2$. Its modified total is $(1/2+o(1))H$, and the retained modified sum has variance at most $O(\eta H^2)$ because each weight is bounded by $\eta H$. For any small fixed $\xi>0$, choose $\eta\ll\xi^3$ so that with probability at least $1-\xi$ the retained upper weight is within $\xi H$ of its mean.

On this event the remaining amount to $T$ equals $H/4+O(\xi H)+o(H)$, equivalently $(1/2+O(\xi)+o(1))hu$. Order the low rows by an independent uniform random permutation and retain the largest initial segment of this permutation whose total modified weight is no larger than that remaining amount. For every first $j$ low rows their modified mass is $ju+O_K(hG)-O(F)$, uniformly in the permutation, with $hG=o(H)$ and $F=o(H)$. Consequently the selected number is between $(1/2-O(\xi)-o(1))h$ and $(1/2+O(\xi)+o(1))h$; in particular the next row exists. The undershoot $b$ from the target is nonnegative and at most the next weight, hence $b\le u+O_K(G)$. Fill it using an actual divisor of $C$: choose a divisor of log within $O(L)$ below $\min(b,m)$. Since $m\ge u-O_K(G+L)$ the final absolute error is $O_K(G+L)$ even if $b>m$.

Each individual upper mark is retained on this good event with probability at least $1/2-\xi$. For a low-row mark, appearance in the first $(1/2-O(\xi)-o(1))h$ positions guarantees retention on the good event, so the probability is at least $1/2-O(\xi)-o(1)$. By linearity there is a good choice with captured mass $F_D\ge(1/2-O(\xi)-o(1))F$. Here $D\mid n$ denotes the final product including the chosen part of $C$, and $Q_D\mid Q$ is the product assigned to the retained outside rows, $F_D=\log Q_D$. We have simultaneously
\[
 \log D-\tfrac12F_D=\tfrac12(H-F)+O_K(G+L),\qquad
 Q_D\mid\varphi(D),\quad Q/Q_D\mid\varphi(n/D).
 \tag{O3}
\]
This construction only proves existence for every candidate; we do **not** count its random order or enumerate $C$ on top of a raw numerical count of $D$.

**Numerical carrier accounting.** Flag $Q_D\mid Q$ for at most $2^{\Omega(Q)}$ choices and partition its labeled prime occurrences into nonempty blocks so that the products $s_i$ in different blocks are carried by distinct retained row primes. There are at most $\max(1,\Omega(Q)^{\Omega(Q)})$ partitions; artificially distinguishing equal numerical factors only overcounts. In a log-size bin $D\le Y$, the number of numerical $D$ carrying a given partition is at most
\[
 Y\prod_i\sum_{\substack{p\le 2X\\p\equiv1\bmod s_i}}\frac1p
 \ \ll\ \frac{Y}{Q_D}\exp\left[O\big(\Omega(Q)(1+\log L)\big)\right].
\]
Indeed the reciprocal trick first selects distinct true carriers of $D$, and then one may drop the distinctness restriction in the product of sums. Harmonic Brun--Titchmarsh costs $O((1+L)/\varphi(s_i))$ per block. Even with repeated labels across blocks, $\sum_i\log(s_i/\varphi(s_i))\le(\log2)\Omega(Q)$. These estimates include the empty allocation.

Given $D$ and the flag, $n$ is $0\bmod D$ and $-1\bmod \varphi(D)(Q/Q_D)$. This latter **product** divides $N$ since $(Q/Q_D)\mid\varphi(n/D)$, regardless of overlap of prime supports. It is coprime to $D$ by cyclicity. From (O3) and $\log\varphi(D)\ge\log D-O(L)$ the combined modulus has log at least $H-O_K(G+L)$. Thus at most $\exp(O_K(G+L))$ integers complete the encoding. The size cost for $D$ relative to $\sqrt X$ has log
\[
               \log D-F_D-H/2=-F/2-F_D/2+O_K(G+L).
\]
Take $\xi$ small depending on $\epsilon$, sum the polynomially many log bins, and include the carrier accounting to obtain (O2).

## 2. Full capture for a smaller set of source rows

Suppose prescribed numerical blocks $a_1,\ldots,a_j\ge2$ occur on distinct outside prime rows $\pi_i$ with $a_i\mid\pi_i-1$ and
\[
             \log W_0=\sum_i\log\pi_i\le(1/2-\tau)H
 \tag{O4}
\]
for a fixed $\tau>0$. Set $F=\sum_i\log a_i$. On the same profile the count for the prescribed ordered blocks is at most
\[
 \sqrt X\exp\left[-F+O_{K,\tau}(G)+
                 j\log(C_1(1+L))+\sum_i\log(a_i/\varphi(a_i))\right],
 \tag{O5}
\]
where $C_1$ is absolute. With an unpartitioned prescribed product $Q$ on such carriers one may add the partition cost from (O2). More simply, if the outside rows themselves are prescribed with product $W_0$ satisfying (O4), the count per list is
\[
                     \ll\sqrt X\,e^{O_{K,\tau}(G)}/W_0.
 \tag{O6}
\]

**Proof.** Force inclusion of all $\pi_i$. The unforced low plateau still has log mass at least $(\tau-o(1))H$. Start with the unforced $C$; its divisor logs have gaps $O(L)$ and its mass is at least $u-O_K(G)$. Every remaining low-row log is at most $u+O_K(G)$, so adjoining the remaining low rows preserves gap bound $O_K(G+L)$ by the subset-sum cover argument. This initial enlarged product has total log at least $(\tau-o(1))H$. Choose the initial macro cutoff $\eta<\tau/3$; every unforced upper-row log is then smaller than the mass already present, and adjoining all of them preserves the same net. The full unforced integer $n/W_0$ therefore has $O_K(G+L)$-dense divisor logs. Adjoin a suitable divisor of it to $W_0$ to obtain $D\mid n$ with $\log D=H/2+O_K(G+L)$ containing **all** the chosen rows. Its ordinary modulus $D\varphi(D)$ gives at most $\exp(O_K(G+L))$ completions. The same reciprocal product for the prescribed blocks saves $\prod a_i$ at the costs shown in (O5). For (O6), just count multiples of the actual $W_0$ up to the upper size for $D$. No mark probabilities or whole-core enumeration are required.

## 3. Explicit higher-order implications and the open forcing step

For every fixed $K$, suppose the solutions remaining after the above $K$-dependent discard admit **some** outside divisor (O1), with $F/G\to\infty$ and $F=o(H)$ uniformly, in numerical dictionaries in unit bins of $F$ of cardinality at most $\exp((3/4-\beta)F)$ for a fixed $\beta>0$. Require also $\Omega(Q)(1+\log(\Omega(Q)+1)+\log L)=o(F)$ uniformly. The families and rates may depend on fixed $K$; the numerical dictionaries must be specified independently of each individual $n$, or their own selection cost must be included. Taking $\epsilon<\beta/2$ in (O2), summing all numerical markers and $O(H)$ bins, bounds that remaining population by $\sqrt X e^{-\omega_K(G)}$. Restoring the common discard yields for every fixed $A>0$ the bound $\ll_A\sqrt X e^{-AG}$ by using $K>A+1$. This is precisely an unrestricted improvement of saving order, $\sqrt X\exp(-\omega(G))$, **if the stated coverage is proved**. In the full-capture version (O5) there is no fixed $3/4$ threshold: the descriptor entropy, the explicit progression-factor costs in (O5), and any partition cost may total as much as $F-\omega_K(G)$. The identical diagonal argument works. These conclusions are stable under the standard dyadic summatory conversion, since any fixed prescribed multiple of $G$ can be used after choosing $K$.

An arithmetically concrete sufficient input, without any integer-factor partition, is **relative clustering of actual outside row primes**. Choose any set of outside rows of product at most $\exp((1/2-\tau)H)$ and a forest on those vertices. Let
\[
    E_{\rm close}=\sum_{\{p,r\}\ {\rm edge}}\log\frac{\max(p,r)}{|p-r|}.
\]
The count of remaining solutions possessing such a forest with $E_{\rm close}\ge T$ is
\[
                       \ll\sqrt X\exp[-T+O_{K,\tau}(G)].
 \tag{O7}
\]
To see this, orient every component at a root and bin each edge loss $b=\lfloor\log(\max(p,r)/|p-r|)\rfloor\in[0,H+O(1)]$. For a given parent $p$ and $b\ge1$, possible children $r$ lie within $O(pe^{-b})$ of $p$ and are comparable to it. Unless the interval has length at least a constant there is no distinct integer child; hence the sum of $1/r$ over eligible children is $O(e^{-b})$. At $b=0$ the elementary bound $O(1+H)$ for the reciprocal sum suffices. Sum over child integers recursively from the leaves, and over root integers with the same $O(1+H)$ bound. By (O6) the resulting relative price after summing each fixed binned forest is at most $\exp[-\sum b+O(tL)+O_{K,\tau}(G)]$ for $t$ vertices. There are at most $\exp(O(t\log(t+1)+tL))$ choices of labeled forest and edge bins. The hard row bound gives $tL=O_K(G)$ and $\sum b\ge T-t$. Overcounting distinctness in the reciprocal sums can only enlarge the bound. This proves (O7). A single low pair with relative gap $\le e^{-T}$ suffices, but a forest distributes the loss among many less extreme relative gaps.

**What is missing.** Neither the label-density estimates, the $O_K(G)$ total low-log deviation, nor generic pigeonholing yields $E_{\rm close}/G\to\infty$. For example, abstract $h$ real row logs equally spaced through an interval of length $L$ about $u$ have total deviation $O(hL)=O(G)$; the largest possible individual edge score is only $O(\log h)$ and a forest has fewer than $h$ edges, giving $O(G)$ altogether. These are not asserted to be actual totient solutions. They show exactly why size clustering alone does not force the missing arithmetic surplus. Likewise, large private predecessor labels and the fact that $\Omega(N)=O_K(G)$ do not by themselves give a small numerical dictionary for an individual large prime. What could close the argument is an endpoint-specific proof that **every** hard plus-one integer either has excess row clustering (O7), or has an outer successor divisor whose independent numerical/structured description meets (O2)/(O5), or is otherwise discarded at every fixed multiple of $G$. No such coverage is established here.

# Low-frequency mean moments at the actual plus-one endpoint: a higher-order target

**Status:** exact reduction and a conditional global consequence, not a proof of the required mean estimate. The estimate below concerns the correlated coefficients $M,k\varphi(M)$ and the single shift $+1$. It is a substantially weaker sufficient arithmetic input than requiring a fixed power of cancellation separately for every core and all frequencies up to the prime-row size.

Put $H=\log X$, $L=\log H$ and $G=H^{1/3}L^{2/3}$ in a shell $X/2<n\le X$. Fix $K>0$ arbitrarily. Remove the $O_K(\sqrt X e^{-KG})$ exterior, imbalance and prefix exceptions from the established compact profile, choosing the row cutoff with $K$ as usual. In a critical bin put $P=e^u$, $u\asymp_K H^{2/3}L^{1/3}$, and choose a dyadic $[P,2P]$ for the designated crossing prime. Always put that row on the omitted side; this convention is permissible because the surviving crossing miss is $u/2+O_K(G)$. Write
\[
             n=M p T,\qquad B=k\varphi(M),\qquad \Lambda=MB .
\]
In each log bin the remaining possible numerical $M$ form a set $\mathcal M\subset[Y,2Y]$ satisfying
\[
      Y\le \sqrt X\,P^{-1/2}\exp(O_K(G)),\qquad
      Y\ge \sqrt X\,P^{-1/2}\exp(-O_K(G)),\qquad
      |\mathcal M|\le\sqrt X\,P^{-1}\exp(O_K(G)).
      \tag{S1}
\]
Indeed $\log(pT)=H/2+u/2+O_K(G)$ in this convention. The complete prefix $C\mid M$ of log size $m$ has numerical dictionary $\ll\exp(m-u/2+O_K(G))$, because its next row has log $u+O_K(G)$. Multiply by the trivial number $O(Y e^{-m})$ of remaining retained cofactors in their compatible size bin. A polynomial number of size bins is harmless. One may use the union of all permitted numerical prefixes/cofactors before any completion test and deduplicate by $M$. No assertion that $\mathcal M$ has positive density in the bin is required. The multiplier can be fixed in a bin; the total number of possible $k$ is $\exp(O(L))$.

## Exact phase and one-sided detection

For each odd cyclic squarefree $M$ with $(M,k)=1$, and each integer $v\in[P,2P]$ with $(v,B)=(v-1,M)=1$, define
\[
 x_{M,v}
   =\frac{\overline{Mv}\bmod B}{B}
        +\frac{\overline{B(v-1)}\bmod M}{M}\pmod 1,\qquad
 S_M(j)=\sum_{\substack{P\le v\le2P\\ (v,B)=(v-1,M)=1}}
                                      \exp(2\pi i j x_{M,v}).
 \tag{S2}
\]
Bars are ordinary modular inverses; $(M,B)=1$ by the choice of $M$. One may further require $v$ prime throughout, but using all integers gives a simple sufficient test, with no prime-weighted input. Do not mix the two definitions in the moment hypothesis.

For an actual crossing prime $p$, set $\ell=B\varphi(T)-M T$. From $B(p-1)\varphi(T)=M pT+1$ one has the exact equations
\[
       p\ell=B\varphi(T)+1,\qquad
       (p-1)\ell=MT+1,\qquad p(p-1)\ell=n+p .
\]
Consequently $\ell\equiv\bar p\bmod B$ and $\ell\equiv\overline{p-1}\bmod M$, and the CRT gives $\ell/\Lambda\equiv x_{M,p}\bmod1$. Also $\ell>0$, $\ell\ll X/P^2$, and $\Lambda=kM\varphi(M)\ge (X/P)\exp(-O_K(G))$ by (S1) and the elementary totient lower bound. In particular
\[
                0<\ell/\Lambda\ll P^{-1}\exp(O_K(G)).
 \tag{S3}
\]
Once $k,M,p$ are specified, (S3) selects at most one $\ell$ and hence at most one true $n$. Distinct possible completions are therefore upper bounded by the incidence count of (S3).

Choose $R=\lfloor\exp(\mathcal T)\rfloor$ with $\mathcal T/G\to\infty$ and $\mathcal T/u\to0$: for example $\mathcal T=G\log L$ works. The Fejér kernel
\[
 {\cal F}_R(x)=\sum_{|j|<R}(1-|j|/R)e^{2\pi i jx}
       =\frac1R\left(\frac{\sin\pi R x}{\sin\pi x}\right)^2
\]
is nonnegative and is at least $4R/\pi^2$ for $\|x\|\le1/(2R)$, with the usual continuous interpretation at integers. The width in (S3) is smaller than $1/(2R)$ for all sufficiently large $X$ at fixed $K$. Unconditional positivity therefore gives the shell-bin upper bound
\[
 \ll\frac{|\mathcal M|P}{R}
 +\frac1R\sum_{1\le j<R}(1-j/R)
  \left|\sum_{M\in\mathcal M} S_M(j)\right|.
 \tag{S4}
\]
One may instead retain the signed real parts and a common absolute constant by leaving the nonnegative kernel expansion undisturbed. Frequency zero costs $O(|\mathcal M|P/R)$, because the number of admissible $v$ is at most $O(P)$. The necessary frequency window $R=P^{o(1)}$ is much shorter than one that resolves the original interval of length $P^{-1}\exp(O_K(G))$ at its own width.

## An all-core average that would suffice

For each fixed $K$ suppose that the unit-shift phases (S2) in all the critical $P,Y,k$ bins obey
\[
 \frac1R\sum_{1\le j<R}
 \sum_{\substack{Y\le M\le 2Y\\
       M\ {\rm odd,\ squarefree},\ (M,k\varphi(M))=1}}
          |S_M(j)|^2
       \le Y P^{3/2}\exp(-g_K(H)),\qquad
                          g_K(H)/G\longrightarrow\infty .
 \tag{S5}
\]
The bound and its convergence must be uniform in the indicated bins at fixed $K$; not every $K$ need have the same rate. Hypothesis (S5) does **not** condition its mean on knowing a successful rare prefix or on the existence of an exact completion. It does not require a fixed power of saving relative to $P^{3/2}$. For comparison a fixed bound $O(Y P^{3/2-\delta})$ for any $\delta>0$ is more than sufficient here, since $u/G\to\infty$.

Twice using Cauchy's inequality bounds the nonzero term of (S4) by
\[
 \left(\frac{|\mathcal M|}{R}
       \sum_{j<R}\sum_{Y\le M\le2Y}^{*}|S_M(j)|^2\right)^{1/2}
 \ \le\ \sqrt X\exp[-g_K(H)/2+O_K(G)]
\]
using both (S1) bounds: the $P$ powers from $|\mathcal M|$, the unrestricted numerical $M$ range $Y$, and the mean threshold combine as $P^{-1}\,P^{-1/2}\,P^{3/2}=1$. The star retains exactly the admissibility conditions in (S5). The zero term is at most $\sqrt X\exp[-\mathcal T+O_K(G)]$. Summing the polynomial number of bins thus costs $\sqrt X e^{-\omega_K(G)}$ on the critical population. Restoring the common exterior cut and choosing $K>A+1$ for each fixed $A>0$ gives the conditional conclusion
\[
                       N(X)\ll_A\sqrt X e^{-A G}
                 \quad\text{for every fixed }A>0 .
\]
This is $\sqrt X\exp[-\omega(G)]$ in saving-order notation, not a fixed power below $X^{1/2}$. One passes from shells to the summatory count by the established dyadic argument: shells with log size within $O_A(G)$ of $H$ have the same $G$ up to $1+o(1)$, while the accumulated earlier shells have the desired square-root decay by the basic square-root bound. Enlarge the fixed constants before applying this conversion.

A higher-moment variant replaces (S5) with $R^{-1}\sum_{j,M}^{*}|S_M(j)|^d\le Y P^{d-1/2}e^{-g_K(H)}$ for **any fixed $d\ge2$**. Hölder gives the factor $|\mathcal M|^{1-1/d}$ times the $d$th root of this mean, again at most $\sqrt X e^{-g_K(H)/d+O_K(G)}$. The half-power loss in the *total* moment, from $P^d$ down to $P^{d-1/2}$ before the $\omega(G)$ surplus, is independent of $d$. This is an averaged, target-specific deliverable for analytic work, not an asserted estimate for any $d$.

## Why ordinary averaging is insufficient

There is a useful exact comparison. Multiply the second phase in (S2) by an extra coefficient $a\bmod M$ and call the resulting sum $S_{M,a}(j)$. For every admissible fixed $M$, $1\le j<R$, orthogonality gives
\[
       \frac1M\sum_{a\bmod M}|S_{M,a}(j)|^2
           = \#\{v\in[P,2P]:(v,B)=(v-1,M)=1\}\ll P .
\]
Indeed a nonzero paired term requires $M/(M,j)$ to divide $v-v'$ because both $v-1,v'-1$ are units. Since $M/(M,j)\ge M/R>P$, necessarily $v=v'$. Such a random-twist average would have total size $O(YP)$, comfortably under the proposed threshold. In the actual totient problem the coefficient is **exactly $a=1$** for every $M$. It is not a free variable; treating it as uniform would be an invalid proof of (S5).

The comparison identifies a specific missing transfer: obtain one-half of a prime-interval power (or a little more on the displayed stretched scale) in a mean over the *genuine* correlated $M$ values instead of averaging an artificial coefficient. Standard independent-residue or independent-numerator estimates do not supply that transfer. The earlier pointwise frequency target, nearly diagonal pairs and continued-fraction interpretations remain complementary; this much coarser one-sided frequency window plus the exact numerical core-density loss is all one needs for a higher-order conclusion, not for an $X$-power saving.

## A positive spacing target with no Fourier cancellation in its statement

There is a second, purely positive, sufficient condition. Fix $0<c<1/2$ and set $\delta=P^{-1/2-c}$ (for example $\delta=P^{-3/5}$). With the same unit domain as in (S2) put
\[
  {\cal C}_M(\delta)
   =\#\{v,w\in[P,2P]:\|x_{M,v}-x_{M,w}\|\le\delta\},
 \tag{S6}
\]
including ordered pairs and the diagonal. If uniformly over the bins, for every fixed $K$,
\[
      \sum_{Y\le M\le2Y}^{*}{\cal C}_M(\delta)
                      \le YP^{3/2}\exp(-g_K(H)),
                 \qquad g_K(H)/G\longrightarrow\infty,
 \tag{S7}
\]
then the *same* unrestricted conditional conclusion $\sqrt X\exp[-\omega(G)]$ follows. Indeed let $b_M$ be the number of row candidates in the actual small interval from (S3). Every pair among them has difference at most $O(P^{-1}e^{O_K(G)})<\delta$ at large $X$, because $u/G\to\infty$ and $1/2-c>0$. Thus $b_M^2\le{\cal C}_M(\delta)$. The number of completions is at most
\[
             \sum_{M\in\mathcal M}b_M
          \le\left(|\mathcal M|\sum_{Y\le M\le2Y}^{*}
                          {\cal C}_M(\delta)\right)^{1/2}.
\]
Now apply (S1) and (S7) with exactly the same exponent cancellation as for (S5). Neither the location of the short interval nor a signed sum enters (S7); it measures total close pairs anywhere on the circle, at a scale substantially *wider* than the exact endpoint interval.

The difference itself has a specific arithmetic form. If $z(v)$ is the canonical integer modulo $\Lambda$ satisfying the two reciprocal congruences, then
\[
 \begin{split}
 z(v)-z(w)&\equiv (w-v)\overline{vw}\pmod B,\\
 z(v)-z(w)&\equiv (w-v)\overline{(v-1)(w-1)}\pmod M .
 \end{split}
\]
Thus (S7) asks how often the resulting residue is within $\delta\Lambda$ of an integer multiple of $\Lambda$, averaged over the *actual* $B=k\varphi(M)$ relation.

For the artificial twist $a$ on only the second term of $x_{M,v}$, the expected number of close ordered pairs is at most
\[
       O\big(P+\delta P^2+P^3/M\big)
\]
for each $M$. The diagonal costs $O(P)$. For $v\ne w$, the changing term is a uniform grid of denominator $M/(M,v-w)$, since the factors $B,v-1,w-1$ are units. At most a proportion $2\delta+O((M,v-w)/M)\le2\delta+O(P/M)$ is in the interval, for any offset from the first phase. For $\delta=P^{-3/5}$ the benchmark is $O(P^{7/5}+P^3/M)=o(P^{3/2}e^{-g})$ for many rates $G\ll g\ll u$ (indeed $M\gg P^A$ for every fixed $A$). Again $a=1$ is fixed in (S7); the twist computation does not prove (S7). It only quantifies how much deterioration is permissible compared to a random coefficient.

One cannot substitute a positive close-pair count at the *much coarser* $R^{-1}=P^{-o(1)}$ scale of (S4) directly into (S5). At that scale even the uniform-pair main term is of order $P^2/R\gg P^{3/2}$ when the unit domain has ordinary density; equivalently the $j=0$ term of a positive Fourier mean-square bound is too large. Condition (S7) instead uses the explicitly finer, but still sub-endpoint-resolution, scale $P^{-1/2-c}$. Both (S5) and (S7) remain unproved sufficient alternatives, not estimates already available from the verified graph theorem.

## A coarse positive test after conditioning on the complete prefix

In the coordinator's prefix-conditioned family one has $M=CV$, $\log C=m+O(1)$ in a given bin, and the prescribed prefix dictionary has at most $\exp(m-u/2+O_K(G))$ elements. In particular
\[
 W_{\rm fam}:=\sum_{C\ {\rm in\ bin}}Y/C
 \ll YP^{-1/2}\exp(O_K(G))
 \ll \sqrt X\,P^{-1}\exp(O_K(G)).
\]
Here $C$ denotes the numerical prefix, not a phase coefficient. Each actual $M$ occurs in at least one family. Consider pairs of primes $v,w\in[P,2P]$ with the units from (S2), and write $\mathcal{C}^{\rm prime}_M$ for the count (S6) on that prime domain. Put $\delta_0=\exp(-\mathcal T)$ with $\mathcal T/G\to\infty$ and $\mathcal T/u\to0$, for example $\mathcal T=G\log L$.

A sufficient **conditional** estimate, uniform for each prescribed prefix in its allowed bin, is
\[
 \sum_{\substack{Y/C\le V\le2Y/C\\CV\ {\rm admissible}}}
     \mathcal{C}^{\rm prime}_{CV}(\delta_0)
    \ll_K (Y/C)P^2\exp[-g_K(H)],\qquad g_K(H)/G\longrightarrow\infty .
 \tag{S8}
\]
It is enough to sum over permitted $V$ containing all possible completions, although the full admissible $V$ test displayed here is simpler. The actual endpoint labels have pairwise separations $O(P^{-1}e^{O_K(G)})<\delta_0$, so $b_{CV}^2\le\mathcal{C}^{\rm prime}_{CV}(\delta_0)$. Overcount actual cores by **all** relevant $(C,V)$ pairs. The counts are nonnegative, the number of such pairs is $O(W_{\rm fam})$, and Cauchy gives
\[
 \sum_{C,V} b_{CV}
   \ll W_{\rm fam} P e^{-g_K(H)/2}
   \ll \sqrt X\exp[-g_K(H)/2+O_K(G)] .
\]
This proves the same unrestricted higher-order implication for every fixed $K$ by the shell/diagonal step above. A version averaged jointly over all the prescribed $(C,V)$, with right side $W_{\rm fam}P^2e^{-g_K}$, is equally sufficient; pointwise uniformity in $C$ is only one possible route. None of these actual pair-count estimates is claimed unconditionally.

Unlike (S7), (S8) needs **no power of $P$** either in the test resolution or in the saving relative to the trivial $P^2$ per core. The uniform-pair benchmark $\delta_0 P^2$ is compatible with (S8), for instance with $g_K=\mathcal T/2$. There is no contradiction with the obstruction at the end of the preceding section: the half-power loss of the unrestricted all-$M$ second moment in (S7) is already paid by the numerical prefix dictionary here. This positive test is distinct from the coordinator's signed conditional Fourier mean; neither a cancellation statement nor knowledge of which $V$ truly complete is required to state (S8).

The exchange identity (E2) in the separate actual-dispersion appendix makes this target arithmetic on a *single* larger core. With $U=CVvw$, $c_U=(\overline{k\varphi(U)}\bmod U)/U$ and $D_{vw}=w(w-1)-v(v-1)$, one has
\[
 x_{CV,v}-x_{CV,w}
     =D_{vw}c_U+O\left((k CV\varphi(CV)P)^{-1}\right)\pmod1 .
\]
A positive upper bound as in (S8) for the numerical test $\|D_{vw}c_U\|\le2\delta_0$ therefore suffices as well. The diagonal and labels already dividing $CV$ contribute $O(P\log(2Y))$ per family member, negligible at the desired $e^{-\omega(G)}$ scale (one may decrease $g_K$ to $\min(g_K,\mathcal T/2)$). This is an averaged problem for the *actual* coefficients $k\varphi(U)$, not a random-numerator model.

# Prefix-conditioned mean and exact moving-row CRT

**Conditional criterion and exact algebra only.** In the hard compact bin of Theorem 163 let $M=CV$, with $C$ in a prescribed rare-prime-prefix dictionary of size $\ll \exp(m-u/2+O_K(G))$, $\log C=m+O(1)$, $P=e^u$, $M\asymp Y\asymp\sqrt X\,P^{-1/2}e^{O_K(G)}$. Define $S_M(j)$ and $R$ exactly as in the actual shifted CRT phase note. A sufficient conditional estimate is, for each such $C$,
\[
\frac1R\sum_{1\le j<R}\sum_{Y/C\le V\le2Y/C}^{*}|S_{CV}(j)|^2
\ll_K (Y/C)P^2e^{-g_K(H)},\quad g_K(H)/G\longrightarrow\infty.
\]
Only the same admissible unit domain must be included. Summing over the prefix dictionary gives at most $YP^{3/2}e^{-g_K+O_K(G)}$. The nonnegative moment over the actual numerical cores is no greater than this, regardless of overcounting. Fejér detection and Cauchy in the preceding note now give $\sqrt X e^{-g_K/2+O_K(G)}+\sqrt X e^{-G\log L+O_K(G)}$. At fixed $K$, the diagonal transfer over all fixed $K$ yields unrestricted $\sqrt X e^{-\omega(G)}$ if the stated uniform means are proved. The half-power of $P$ loss in the unconditioned moment is paid by the rare dictionary. The positive pair version S8 is in the actual CRT phase proof note. This transfer was independently audited; the required means are not known.

For a genuine moving prime $q$ write $M=C_0q$, $B=D_0(q-1)$, $D_0=k\varphi(C_0)$ and $L_0=C_0D_0$. Fix a crossing prime $p$. Let $z_0\in[0,L_0)$ solve $pz_0\equiv1\bmod D_0$, $(p-1)z_0\equiv1\bmod C_0$. Then the full canonical solution $z=z_0+L_0t$ is obtained by the exact *divided* congruences
\[
 pC_0t\equiv(1-pz_0)/D_0\bmod q-1,\qquad
 (p-1)D_0t\equiv (1-(p-1)z_0)/C_0\bmod q.
\]
The right sides are integers; coefficients are units by cyclicity and the original crossing units. In particular no coprimality of $D_0$ with $q-1$ is assumed. The residues $t_-=t\bmod(q-1)$, $t_+=t\bmod q$ give
\[
 \frac z{L_0q(q-1)}\equiv \frac{z_0}{L_0q(q-1)}+\frac{t_-}{q-1}-\frac{t_+}{q}\pmod1.
\]
The two division identities and cleared-denominator CRT phase identity are in Lean v31. This is a true moving-row identity, not artificial independent twist averaging. It does not prove the conditioned mean.


# All-dependent-degree low-height center sector has stronger U-scale saving

**Status:** rigorous extension of independently audited halfheight_quadratic_center to every fixed dependent degree. It is an unconditional LOCAL shell count under the already established hard compact crossing profile, not an unrestricted improvement.

Use the same compact hard residual, rare prefix C0, Omega(B)=O_K(G), and exact graph conditions as Th89 and audited halfheight center. Let an initial full active factor A=C F in I^b (b>=1 fixed, from exact ideal-factor content allocation) have leading z^b coefficient g_b nonzero of degree d. Set t=d/s, V=b−E with scaled Mahler(A)=L^b Q^(-E), W=V−lambda t. The active norm bounds coefficients of g_j in local coordinate h by
 |[h^i]g_j|<= L^(b-j) Q^(V−(b-j)−lambda i/s+o).
Endpoint Hasse-jet argument of adaptive_endpoint_dictionary_graph gives d/s >=ceil((b+1)/2)/2−o, hence d grows with s (all fixed near-top coefficients exist).

Take the exact (b−1)-th z-Hasse derivative of A:
 Hasse_{z,b−1} A = g_{b−1}+b z g_b.
The Hasse product rule shows this derivative of an element of I^b belongs to I: each derivative term removes at most b−1 of the b ideal generators, leaving at least one (the derivative of each linear z generator beyond first is zero, but general Leibniz suffices). Thus set A_lin=g_{b−1},D_lin=b g_b, satisfying (p−zeta)A_lin+D_lin=0 mod L coefficientwise. No claim of vanishing on graph nodes is needed.

Assume W<=beta<1/2 fixed. Comparison of highest shared coefficient of p A_lin+D_lin and (p−1)A_lin+D_lin gives top divisible L. If deg A_lin+1>d, its lc magnitude <=L Q^(V−1−lambda deg A_lin/s+o) <L because W<1. If deg A_lin+1<d, top lc D_lin has size Q^O(1)<<L. Both impossible, so equality and cancellation: deg A_lin=d−1, lc A_lin=−lc D_lin. For all fixed j<=3 local near-top coefficients now obey
 |[h^(d−j)]D_lin|<=Q^(beta+o),
 |[h^(d−1−j)]A_lin|<=L Q^(beta−1+o).
Constants b fixed and J^j=Q^o. These are precisely the sole polynomial hypotheses of audited halfheight_quadratic_center: it uses the derivative coefficient congruences, integer Laurent identity and local near-top heights, NOT any graph vanishing of the linear pair. Thus all its proof applies to these linear pairs, uniformly over b<=original fixed lattice degree. In particular for each retained M,B all leaves with any such low-W active factor share center R0/q by determinant<L, and common minimal scalar d0; the large-center phase bound removes their labels at count Q^(1−delta0) for some fixed delta0>0, while tiny-center cores contribute sqrt X exp[−(1−2beta−eps0−o)U] by removing ordinary plateau row and preserving rare prefix exactly as audited. tau(L)=Q^o follows already from Omega(B)=O(G), since omega(M)<=Omega(phi(M))<=Omega(B).

Counting globally in the compact shell: for large-center leaves, ordinary rare-prefix anchored M dictionary size is exp(H/2−U+O(G)); times Q^(1−delta0) graph labels yields sqrt X exp[−(delta0−o)U]. Tiny-center cores already have same stronger scale. Therefore for every fixed beta<1/2, among the preprocessed compact critical sector, all actual solutions lying in leaves admitting any selected full active factor (any b<=fixed lattice degree) with W<=beta have count
    <<_{beta,compact} sqrt X exp[−c U]
    << sqrt X exp[−c' (ln X)^(2/3)(ln ln X)^(1/3)],
for positive fixed c,c'. This is stronger asymptotic saving order than the unrestricted G scale, in this explicit local algebraic-height sector. Additional discarded hard-profile exceptions were previously bounded only on fixed G scale, so are NOT added to this local count if one states the stronger order. The surviving hard class may be assumed to have every chosen active factor W>beta. No proof this covers all solutions or that the surviving class is sparse at stronger order.

A useful special case: for active b=1, V<1 by strict active norm, so W<=1−lambda d/s; all degree ranges d/s>(1−beta)/lambda are automatically in this stronger-order sector. At lambda near .75,beta near .5, this removes linear rank d/s above about 2/3. Lower linear d/s may have W>.5 and is not globally controlled by this theorem.


# Asymmetric leading-height CRT center and a broader local U-scale prune

**Status:** independently audited exact refinement of the independently audited halfheight center. It exploits separate leading coefficient, center numerator, and near-top coefficient bounds; no unrestricted stronger-order claim. Independent audit PASS.

In the same hard compact graph and rare-prefix profile, suppose a family of candidate linear derivative pairs (A_lin,D_lin) from full active factors have deg D_lin=d, deg A_lin=d−1, leading a=D_lin leading≠0 and lc A_lin=−a, with coefficientwise (p−zeta)A_lin+D_lin=0 mod L. In h-local coordinate assume fixed upper exponents A,B,C,D (use roman names a_h,b_h,c_h,d_h below to avoid modulus B):
 |a|<=Q^(a_h+o), |R|<=L Q^(b_h−1+o),          (R/a Laurent center)
 |[h^(d−j)]D_lin|<=Q^(d_h+o),
 |[h^(d−1−j)]A_lin|<=L Q^(c_h−1+o),          (fixed j<=3).
All exponents fixed bounded nonnegative. Assume
 max(a_h+b_h, a_h+c_h, b_h+d_h)<1, d_h<1.                   (1)
Then the family of graph leaves admitting such a pair is locally U-scale sparse, after the same hard-profile preprocessing, even if some individual near-top exponent exceeds 1/2.

Proof: center determinant for two pairs divisible L and absolute <=2L Q^(a_h+b_h−1+o)<L, so universal reduced R0/q. Let a=q t,R=R0 t; integer t nonzero, multiples d0=lcm(B/gcd(B,R0),M/gcd(M,R0−q)); |t|<=T=min(Q^a_h/q,L Q^(b_h−1)/|R0|)Q^o. R0 nonzero since R=0 forces M|a. As audited halfheight, exact third Laurent integer after dividing by signed t:
 W3=a² c3'/t, |W3|<=L Q^o[q Q^(c_h−1)+(|R0|/L)Q^d_h],
 congruent t[qR0(1−2p0)+q²p0²] mod L/g, g=gcd(t,L).
Translation correction q p0 times Dlin coeff swallowed by L huge. Define alpha=2|t|q|R0|g/L, delta=g[q Q^(c_h−1)+(|R0|/L)Q^d_h]Q^o. Their bounds alpha J<=Q^(a_h+b_h−1+o), delta<=Q^(max(a_h+c_h,b_h+d_h)−1+o)<1/2 come from both T bounds and g<=|t|. Grid count as before. Using tau(L)=Q^o (hard Omega cap) and sums gcd<=T tau(L), t gcd<=T² tau(L),
 sum Q alpha <=Q^(a_h+b_h+o),
 sum Q delta/J <=(Q/J) Q^(max(a_h+c_h,b_h+d_h)−1+o),
 sum1<=Q^(a_h+o).
In delta/alpha harmonic sum retain t multiples d0; the result normalized by Q/J is Q^o [L Q^(c_h−2)/(|R0|d0)+Q^(d_h−1)/(q d0)]. Thus large-center criterion |R0|>=LQ^(c_h−2+eps)/d0 gives fixed Q-power by (1).

Tiny center: minimal witness a0=q d0<=Q^a_h, R'=d0 R0, r=R'/B nonzero size <=M Q^(c_h−2+eps). Remove ordinary retained plateau P outside C0, M=U0 P. Encode U0,k,a0 (a0 costs Q^a_h); (P−1)r occupies fixed residue mod U0 and size U0 Q^(c_h+eps+o), giving that many signed lifts. Restricted divisor reconstruction for P costs exp(o(U)) by Omega cap. U0 rare dictionary sqrtX Q^(-2+o), times Q^(a_h+c_h+eps) and Q labels, yields sqrtX Q^(-(1−a_h−c_h−eps)+o). This is strict by (1). Thus all such leaves/candidate cores in hard compact profile locally count sqrtX exp(−c U), genuinely stronger saving order H^(2/3)(lnH)^(1/3). No claim all factors meet (1).

## Application: small actual leading coefficient of higher ideal factors

For an active fixed dependent degree b factor with W<=w<1, the all-degree binomial-center identity (separate proof) gives shifted leading diagonal constant T_b=D0 c^b with D0=lc g_b, c=−T1/(bD0), and bound |T_b|<=L^b Q^(W−b+o). Derivative pair A_lin=g_{b−1},D_lin=b g_b has leading a=bD0 and R=−T1=b D0 c. Suppose actual lc exponent A0 with |D0|<=Q^(A0+o) may be considerably smaller than W. Then from exact binomial T_b,
 |R|^b <= b^b |D0|^(b−1) |T_b| <= L^b Q^((b−1)A0+w−b+o),
 so b_h=((b−1)A0+w)/b.
Use a_h=A0, c_h=d_h=w. Asymmetric conditions become
 A0+w<1,
 ((b−1)A0+(b+1)w)/b<1,
 ((2b−1)A0+w)/b<1.
When A0<=w these are implied by middle inequality, since middle−first=(w−A0)/b>=0, middle−third=w−A0>=0. Thus a concise sufficient condition:
       (b−1)A0+(b+1)w < b.                                (2)
In particular monic or sub-Q^{o(1)} actual leading coefficient factors satisfy this with strict w<b/(b+1), which can exceed half-height considerably; e.g. quadratic monic-like w<2/3, cubic w<3/4. These are broad local stronger-order sectors, not all factors. The generic obstruction is large leading coefficient A0 near W, in which (2) reduces to W<1/2.

This application uses no false inference that low Mahler norm implies leading coefficient near minimum. It explicitly requires the actual leading coefficient bound. For b=1, binomial statement tautological and (2) becomes w<1/2; no extra claimed. All exponents/margins fixed before H. If needed apply finitely many bins in A0,w ranges.


# Rare-prefix peeling gives a conditional larger-order saving

Recovered frozen proof text. Exact counting reduction in previously audited hard-preprocessed compact profile, not an unrestricted improvement. No unproved exponential sum estimate used. Coverage by required internal subset remains open.

Let H=ln X, G=H^(1/3)(ln H)^(2/3), and P=exp(u) for critical crossing u~H^(2/3)(ln H)^(1/3). Fix K and use the audited arbitrary-K hard profile. There is a retained proper core M of log H/2−u/2+O_K(G) containing the entire actual rare prefix C of log m=o(H), plus known-size outer retained factor V=M/C. All actual omitted rows have log ≥u−O_K(G). There is an omitted crossing prime p∈[P,2P] (binning u and neighboring p scales costs only poly(H)). In the exact graph B=kφ(M), L=MB, z=(n+p)/(p(p−1)), canonical z obeys pz≡1 (mod B), (p−1)z≡1 (mod M), and z/L≤exp(−u+O_K(G)). The original rare C dictionary has size exp(m−u/2+O_K(G)); ordinary V dictionary exp(H/2−u/2−m+O_K(G)).

Choose any nonempty divisor D|C, with v=ln D=O(u) and w=min_{q|D} ln q. The multiplicative ratio of C'=C/D is strictly to the right of 1/k because C' is a proper subproduct of an odd exact solution. Every omitted prime from C' has log ≥w (including original outer tail provided w≤u−O_K(G), automatic since rare-prefix maximum log is ≤u/3+O_K(G)). Therefore φ(C')/C' differs from 1/k by relative O(H exp(−w)). The already audited all-squarefree right halfwidth ratio theorem bounds C' in its size bin by
exp(m−v−w/2+O(ln H)),
where if precision w exceeds available core height, the strict rational gap excludes the branch or incurs only O(ln H) error. This theorem does not require C' to be a complete prefix. Enumerate k, m,v,w bins at exp(O(ln H)) overhead (k≪poly(H)). The factor V may be enumerated trivially at its actual size, so M0=M/D=C'V and B0=kφ(M0) have a dictionary of size
exp(H/2−u/2−v−w/2+O_K(G)).

Now fix M0,B0,p. Let z0∈[0,M0B0) denote canonical CRT residue solving p z0=1 mod B0, (p−1) z0=1 mod M0. These moduli are coprime by cyclicity and multiplier normality, and coefficient units follow from actual graph admissibility. Every actual z=z0+M0 B0 t has a nonnegative integer t; since L=M0B0 D φ(D),
0≤t≤exp(2v−u+O_K(G)).
Full graph identity (p−1)z−1=M T (where T=n/(Mp)>0) divided by M0 gives
D T = ((p−1)z0−1)/M0+(p−1)B0 t.
The RHS is known nonzero integer of logarithmic absolute size O(H). Thus every prime dividing D is among its at most O(H/w) primes of log ≥w, and D contains at most v/w such primes (squarefree). Consequently D dictionary costs exp(O((1+v/w) ln H)) including cardinality bins. After D recovered, z and p determine n uniquely from n=p(p−1)z−p. No use of arbitrary divisor bound exp(O(H/ln H)) needed.

Enumerating p costs exp(u+O_K(G)); t costs exp(max(0,2v−u)+O_K(G)). Combining dictionaries gives
count ≪_K sqrt X exp[−w/2+|v−u/2|+O_K(G)+O((1+v/w)ln H)].
Hence for every fixed δ>0, if D exists with |v−u/2|≤(1/2−δ)w and w/G→∞, the class has count sqrt X exp(−Ω_δ(w)), since v=O(u) and u ln H ≍G². This is genuinely bigger saving order than G in explicit local class. With a moving surplus margin w/2−|v−u/2|≫G+(v/w)ln H, same statement holds with that surplus as saving scale. Shell cutoffs and uniformity should be specified; earlier fixed-K exceptions cannot be added back to claim this larger local order.

## Explicit forcing criterion and obstruction

Half-width input is precisely §6 of independently audited erdos828_numeric_final_uniform_right_ratio_concentration.md (strict right halfwidth for arbitrary squarefree reduced ratios; set numerator a0=1 and no marker), or squarefree counting precursor erdos828_numeric_final_squarefree_concentration_extension.md. It gives exp(log Y−(w−O(ln H))/2+O(ln H)) uniformly for C' without completeness condition. All logs natural.

For a fixed moving cutoff w0≫G, take increasing list x1≤...≤xr of log-primes in C which are ≥w0. For every j put Lj=sum of j smallest and Uj=sum of j largest, with L0=U0=0. Let Γ=max adjacent gap (zero for r≤1). Any two adjacent positions can be exchanged to move from minimum-cardinality-j subset to maximum-cardinality-j subset by steps of size ≤Γ: bubble every selected index monotonically upward, starting at largest selected index. Hence every point in [Lj,Uj] is within Γ/2 of a cardinality-j subset sum. Endpoints exact; a monotone sequence through both with increments ≤Γ suffices.

Thus required D is guaranteed if Γ≤(1−2δ)w0 and one of following holds for t=u/2: (i) Lj≤t≤Uj for some j≥1; or (ii) Uj≤t≤L_{j+1}, j≥1, and L_{j+1}−Uj≤(1−2δ)w0. In (ii) bounded difference equals x_{j+1}−(Uj−Lj), so a fixed fraction w0 of cardinality-j log spread is enough when eligible rows comparable to w0. In both cases nonempty subset has minimum log w≥w0 and v=t+O(w0)=O(u), because rare-prefix maximum log O(u). Alternatively criterion with j=0 valid if nonempty endpoint L1 itself within (1/2−δ)w0; never needed for typical t≫w0.

Just eligible total mass ≥u/2 insufficient. All x_i=w0, with u/w0 an odd integer and enough eligible rows, gives exactly midpoint distance w0/2 from every subset sum; arbitrarily small perturbations keep surplus o(w0). Hard prefix may also have all rows log O(G), or total mass above every w0≫G below u/2. Smooth-prefix moment bounds in those regimes need not yield more than G. Abstract midpoint list compatible with integer-log-lattice bookkeeping but not claimed list of numerical prime factors or exact solution. Universal proof would have to rule out these additional structures using actual prime/totient arithmetic.

In particular, descend through eligible C rows until partial log sum first crosses u/2. Let x≫G be crossing-row log, y≥x the minimum log among strictly larger selected suffix, Δ∈[0,x] deficit of that suffix. Suffix nonempty because maximum rare-prefix row log at most u/3+O_K(G). Exclude and include subsets give surplus respectively y/2−Δ and x/2−(x−Δ)=Δ−x/2. Entropy overhead for either O((u/x)ln H)=o(G). If both surpluses O(BG), then necessarily Δ=x/2+O(BG) and y−x=O(BG): a second, internal midpoint obstruction forced. Useful exact residual condition, not proof nested log profile impossible.

## Combining an omitted predecessor marker with internal midpoint alignment

Suppose additionally a prescribed numerical Q divides φ(D)φ(T), where T=n/(Mp) is remainder after removing designated crossing row p. Write F=ln Q. Since pz−1=B0 φ(D)φ(T), divide by B0 before reduction (p z0−1 already divisible by B0). For fixed M0,B0,p,z0 variable t lies in single residue class
(p z0−1)/B0 + p M0 t = 0 (mod Q),
and coefficient pM0 unit by cyclicity. No condition gcd(Q,B0)=1 needed: shared numerical predecessor labels and 2-power multiplicity allowed when full assigned Q divides φ(D)φ(T). Thus previously used count at most O(1+exp(2v−u+O_K(G))/Q). D reconstruction, prefix dictionary and all other costs unchanged. Sharpened local count per prescribed Q, uniform in Q and stated hypotheses:
sqrt X exp[−w/2−F/2+|v−(u+F)/2|+O_K(G+(1+v/w)ln H)].

Any family of candidate markers or their numerical data separately paid; count per prior prescribed Q. In exact internal midpoint residual above, take include branch v=u/2+x/2+O_K(G), w=x≫G. If a marker supported in remaining D,T predecessors with F=x+o(x) is obtained from dictionary size exp((1−δ)F) for some fixed δ>0, displayed bound gains Ω_δ(x), even though no-marker midpoint bound could lose all of w/2. Tolerates larger marker entropy (any coefficient strictly below 1) than generic outer-marker .75 price, because prescribed marker aligns an otherwise bad internal subset midpoint. It does NOT turn arbitrary numerical marker into saving: full dictionary of positive integers log F costs exp(F), cancelling gain exactly. No general proof enough usable remaining D,T labels lie on low-entropy prescribed dictionary at desired height. Labels supported only on designated p−1 do not impose new t congruence, since n+1=(p−1)(pz−1). Marker selected from unknown D must have dictionary charged just as one selected from T. If F=O(G) target shift alone cannot produce larger-order saving. Complementary conditional route, not resolution of internal midpoint residual.

## Large internal midpoint can be pruned without prescribed markers

Tighter D-specific dictionary at internal midpoint. Assume descending crossing in C has log row x with x²/u≫G (equivalently x≫sqrt(H ln H) in critical scaling), and ordinary surplus criterion has not already removed class at larger order. Restrict to midpoint strip Δ=x/2+O_K(G) (or more generally O(f) with f=o(x²/u)); include subset D has smallest row log x and log v=u/2+x/2+O_K(G). Contains at least two rows since every C row has log ≤u/3+O_K(G) and strictly larger suffix at midpoint nonempty.

Fix C'=C/D in earlier half-width dictionary. Because C=C'D actual complete rare prefix and all its omitted rows have log ≥u−O_K(G), φ(D)/D lies interval about C'/(kφ(C')) of relative width exp(−u+O_K(G)). Actual moving target, not free generic numerator bound. Center at most O(1) from elementary totient inequalities, so absolute width also exp(−u+O_K(G)). Choose dyadic Qp~exp(x) for designated smallest prime of D and Z~exp(v) for D itself. Since D contains ≥2 primes each ≥Qp, choose bin lower endpoint for Z ≥Qp² (or subdivide boundary dyadic bin at Qp², exactly a dyadic boundary). Thus τ=ln Z/ln Qp≥2. Earlier width-only concentration Th2 for arbitrary squarefree D (all-squarefree extension verified in erdos828_numeric_final_squarefree_concentration_extension.md, or §§1–4 known_large_marker_concentration.md with numerical marker 1) applies with s=max(1,ceil(τ−2))≈1+u/x. Indeed s≤(ln Qp)^b for fixed b<1 such as .6, since x≫sqrt(H ln H) and u=H^(2/3+o(1)); ζ=min(.01,1/(24s)) gives ζ ln Qp≫G, so 2v−u=x+O_K(G) fits allowed radius Qp^(1+ζ)/Z² by strict growing margin. Obtain uniform dictionary, conditional on C', #D ≪ exp(x−c x²/u), for absolute c>0 (or fixed compact-scale margins); logarithmic bins negligible. Avoids paying full marker dictionary exp(F) for Q=φ(D), not merely generic moving-numerator halfwidth theorem. Latter cannot improve here because gcd(C',kφ(C'))=1, so numerator height s'=ln C' genuine and strict gap implies s'≥x−O(ln H).

After D chosen, use Q=φ(D) in divided CRT congruence. Since φ(D)≥D/poly(H), its log v−O(ln H) much larger than log of t range, 2v−u+O_K(G)=x+O_K(G): indeed v−x≥u/3+O_K(G). Consequently each D allows at most one t. Enumerate p and M0 dictionary as before at combined cost exp(H/2−x+O_K(G)). Multiplication by sharper D dictionary yields
count ≪_K sqrt X exp[−c x²/u+O_K(G)].
Larger-order local estimate for very large internal crossing x≫sqrt(uG), even perfect second midpoint. If x≈sqrt(uG) or below, new decrement only O(G) or smaller. No proof forces x in large subrange; recursive inner plateaus may cross at much smaller scale. Earlier fixed-K exceptions not restored at larger order, scope restrictions essential. This optional route is in same secondary-crossing regime as previous work; no novelty over that theorem asserted.

# Actual shift-one dispersion by exchanging one core prime and two interval primes

**Status.** The exchange identity is exact at every admissible scale. It proves the positive spacing estimate (S7) on cores with a prime factor exceeding their square root by a fixed power. This supplies a worked example with the genuine totient coefficients, not a random twist. The macroscopic-factor restriction does not include the compact population left by the main counting theorem.

Use the notation of the critical low-frequency note: $P=e^u$, $Y=\sqrt X P^{-1/2}e^{O_K(G)}$, $P=Y^{o(1)}$, $\log P\gg_K(\log Y)^{1/2}$ and $k$ is fixed in the bin with $k\le(\log Y)^{O(1)}$. In this note the interval variables $v,w\in[P,2P]$ are **primes**. Put $\delta=P^{-3/5}$.

## Exact transfer

For an admissible squarefree $U>1$ with $(U,k\varphi(U))=1$, set $A=k\varphi(U)$, $m=UA$, and let $b_U$ be the least nonnegative representative of $A^{-1}\pmod U$. Write $c_U=b_U/U$ in $\mathbb R/\mathbb Z$. The literal unit shift is built into this choice. Let $s$ be a prime not dividing $U$ with $(s,A)=(s-1,U)=1$. Thus $Us$ is also admissible. Let $t\bmod m$ be $1\bmod U$, $0\bmod A$. Then $s-t$ is a unit modulo $m$. Let $z$ be its canonical inverse in $[0,m)$; equivalently $z\equiv s^{-1}\pmod A$, $z\equiv(s-1)^{-1}\pmod U$. The earlier CRT phase $x_{U,s}$ equals $z/m$ modulo $1$.

The integer $(sz-1)/A$ is the canonical inverse of $A(s-1)$ modulo $Us$. Indeed it lies in $[0,Us)$, and
\[
 A(s-1)\frac{sz-1}{A}-1=s\big((s-1)z-1\big)
\]
is divisible by $Us$. In particular
\[
 c_{Us}=x_{U,s}-\frac1{m s}\pmod1,\qquad
 s(s-1)c_{Us}=c_U\pmod1 . \tag{E1}
\]
The second statement also follows directly by reducing $(s-1)b_{Us}\equiv b_U\pmod U$.

Fix an admissible $M$, let $v,w$ be distinct primes of the interval neither dividing $M$, and impose their individual unit conditions from (S2). The cross conditions $v\nmid w-1$, $w\nmid v-1$ hold for distinct odd primes in this dyadic interval: a multiple of the smaller odd prime which is one less than the larger odd prime would have to be at least twice the smaller, whereas $2\min(v,w)+1>2P$. Thus all four enlarged cores are admissible. With $C=w(w-1)-v(v-1)\ne0$, (E1) gives
\[
 x_{M,v}-x_{M,w}
  = Cc_{Mvw}+
       \frac{1/v-1/w}{kM\varphi(M)}\pmod1 . \tag{E2}
\]
In particular the two reciprocal phases collapse to one canonical inverse on the enlarged core, with a specific coefficient $C$, not a free one.

If $M=Dr$ for a prime $r$, put $T=Dvw$, $m=kT\varphi(T)$, and choose $t\equiv1\pmod T$, $t\equiv0\pmod{k\varphi(T)}$. For $r$ distinct from $v,w$, with the genuine unit conditions inherited from the whole admissible core, (E1) applied to $T,r$ turns (E2) into
\[
 x_{M,v}-x_{M,w}
  =\frac{C\left(\overline{r-t}\bmod m\right)}m
    -\frac C{mr}+
       \frac{1/v-1/w}{kM\varphi(M)}\pmod1 . \tag{E3}
\]
The modulus and the shift on the right are fixed as $r$ varies with $D,v,w$ fixed.

## A sector where the target is proved

**Theorem.** For every fixed $0<\epsilon<1/2$ one has
\[
 \sum_{\substack{Y\le M\le2Y,\ M\ {\rm odd,\ squarefree}\\
      (M,k\varphi(M))=1,\ P^{+}(M)\ge Y^{1/2+\epsilon}}}
      {\cal C}^{\rm prime}_M(P^{-3/5})
       \ll_\epsilon YP^{7/5+o(1)}, \tag{E4}
\]
where the $o(1)$ is uniform over critical bins at fixed $K$. This is stronger than the required $YP^{3/2}e^{-g_K}$ on this sector whenever $G\ll g_K\ll\log P$. 

*Proof.* The diagonal and the pairs with either prime already dividing $M$ cost $O(YP\log(2Y))$, which is $YP^{1+o(1)}$. Otherwise write $M=Dr$ with $r\ge Y^{1/2+\epsilon}$ prime, so $D\le2Y^{1/2-\epsilon}$. For fixed $D,v,w$, $r$ runs in an interval inside $[Y/D,2Y/D]$; let $R=Y/D$. We may enlarge it to the whole interval at the upper-bound step. By (E3), a necessary condition is
\[
 \left\|C\big(\overline{r-t}\bmod m\big)/m\right\|\le2\delta.
\]
Indeed $|C|\le4P^2$, $m\ge vw(v-1)(w-1)\gg P^4$, and both remaining real corrections are $o(\delta)$. Count all *integers* $r$ with $(r-t,m)=1$ satisfying this necessary condition. Primality has not been silently used for composite $r$: the equivalence was needed only for actual primes, and we now count a superset.

Use Erdős–Turán on these unit values with frequency cutoff $\lfloor P\rfloor$. A complete period of frequency $h$ is the Ramanujan sum $c_m(hC)$ of absolute value at most $(m,hC)\le h|C|$. The incomplete remainder, shifted by $t$, can be completed additively modulo $m$; the interval's normalized Fourier coefficients have total absolute value $O(\log(2m))$. By the standard Weil–Estermann bound
\[
 |S(l,hC;m)|\le \tau(m)\sqrt m\,(l,hC,m)^{1/2}
\]
for a complete Kloosterman sum, the incomplete contribution is at most $\tau(m)\sqrt{m h|C|}\,O(\log(2m))$. For this input see T. Estermann, [*On Kloosterman's sum*, Mathematika 8 (1961), 83–86](https://doi.org/10.1112/S0025579300002187). If there is no complete period, simply omit its term. Uniformly $m\le D^2P^4 Y^{o(1)}$, $\tau(m)=Y^{o(1)}$, and $h,|C|=Y^{o(1)}$. Thus Erdős–Turán gives at most
\[
 O\left(R\delta+R/P+R P|C|/m+D Y^{o(1)}\right)
     \ll_{\epsilon} R P^{-3/5}.
\]
Here $P|C|/m\ll 1/P$ and $D/R\ll Y^{-2\epsilon}$. Summing $O(P^2)$ ordered pairs and $\sum_{D\le2Y^{1/2-\epsilon}}Y/D\ll Y\log(2Y)$ proves (E4). The logarithms are $P^{o(1)}$ on the critical scales. $\square$

The initial independent complete-period argument establishes the same target under the more restrictive $r\ge Y^{2/3+\epsilon}$. The improvement to $1/2+\epsilon$ comes from (E2)–(E3) and square-root completion, not from making the scalar $b_U$ random. The exchange formula and (E4) were independently algebraically audited.

## What breaks on the compact core

The critical smooth cores can have every row $r=P^{O_K(1)}$. With $M\asymp Y$, peeling one such row leaves $D=Y^{1-o(1)}$ and $m=kD\varphi(D)\,v(v-1)w(w-1)=Y^{2-o(1)}$. The basic completion cost $\sqrt m$ is then exponentially larger than the available $r$-interval. Dropping primality is legitimate in (E4) but does not rectify this range. Peeling any fixed number of $P^{O_K(1)}$-size rows still leaves a core of height $Y^{1-o(1)}$; one has not obtained a long independent variable modulo its approximately squared height. Grouping the rows into one long variable $W$ changes $\varphi(W)$ as well as $W$: substituting $W-1$ for $\varphi(W)$ in (E1) is invalid for a composite block. The bilinear forms in [A. Pascadi, *Sums of Kloosterman fractions and applications*, arXiv:2611.34917, Theorem 1.1](https://arxiv.org/abs/2611.34917) have separate coefficient weights for the two summation variables. The present diagonal graph $(U,k\varphi(U))$ has no such supplied separation. Hence neither (E4) nor that independent-variables theorem proves the all-core estimate (S7).

## An exact formula for a whole composite block

The previous limitation admits a precise arithmetic description. Let $U,W>1$ be coprime, squarefree, and suppose $UW$ is admissible. Put $A=k\varphi(U)$, $d=W-\varphi(W)>0$, $m'=dUA$, and, as before, $t_U\equiv0\pmod A$, $t_U\equiv1\pmod U$. Take $z$ to be the canonical inverse of $W-dt_U\bmod m'$. It exists even when $d$ shares factors with $U$ or $A$: the argument equals $W\bmod dA$ and $\varphi(W)\bmod dU$, both units by admissibility and $(W,d)=(W,\varphi(W))=1$. The least common multiple of $dA,dU$ is $dUA$. Then
\[
 b_{UW}=\frac{Wz-1}{Ad},\qquad
 c_{UW}=\frac{z}{m'}-\frac1{m'W}\pmod1 . \tag{E5}
\]
Indeed the displayed value for $b_{UW}$ is an integer in $[0,UW)$ and
\[
 A\varphi(W)b_{UW}-1
   =W\frac{\varphi(W)z-1}{d}
\]
is an integer multiple of $UW$. For $W$ prime, $d=1$ and this is (E1). There is therefore a composite-block exchange, but its shift and modulus both contain the **actual co-totient** $W-\varphi(W)$.

For example, consider the restricted all-core mean in (S7) on $M=DW\asymp Y$ for which $D\le Y^{1/3-\epsilon}$ and $d=W-\varphi(W)$ belongs to a prescribed numerical dictionary $\mathcal D_D$. Suppose uniformly $|\mathcal D_D|\le P^{1/10-\sigma}$ with fixed $0<\sigma<1/10$. Then this part of the mean is $O_{\epsilon,\sigma}(YP^{3/2-\sigma+o(1)})$ in the prime domain, more than sufficient on **that restricted class**. One may require $W$ composite without changing the proof. To see the claim, overcount by all such decompositions. Apply (E5) with $U=T=Dvw$ in (E2). At each fixed $D,v,w,d$, the modulus is $m'=d\,kT\varphi(T)$ and the varying argument is $W-dt_T$, with **fixed shift**. The corrections have total size $o(\delta)$, as in (E3). Enlarge to all $W\sim R=Y/D$ with unit argument, as a necessary condition. Here $m'\gg P^4$ and $m'\le O(R)D^2P^4Y^{o(1)}$ for any contributing $d$, since $d<W\le2R$. Therefore the incomplete square-root completion cost is at most $D\sqrt R\,Y^{o(1)}=o(R\delta)$ by the fixed margin $D\le Y^{1/3-\epsilon}$. The complete-period, diagonal, shared-label and frequency-cutoff estimates are as in (E4). The cost per fixed $D,v,w,d$ is $O(R\delta)$. Multiplying by the dictionary bound gives the claimed exponent since $2-3/5+1/10-\sigma=3/2-\sigma$. Overlaps of possible decompositions only increase this upper bound; the trivial shared-label and diagonal cases can be removed before choosing witnesses.

Without a numerical dictionary the proof cannot sum over all co-totients at the claimed price. For instance, for a rough block with a growing number of primes of size $P^{1+o(1)}$ and the remaining primes at least that size, the identity
\[
 d/W=1-\prod_{p\mid W}(1-1/p)
\]
can place $d$ at height $WP^{-1+o(1)}$ under the critical row-count cutoff. For a macroscopic $W$ this height is much larger than $P^A$ for every fixed $A$. Knowing the order of magnitude of $d$ alone supplies nothing like a $P^{1/10-\sigma}$-entry numerical dictionary. No lower bound on the number of co-totients of actual solutions, or assertion that a smaller dictionary cannot exist, is being made. The missing uniform control is an arithmetic problem, not a removable CRT normalization error.

## A check on a current modular-hyperbola concentration estimate

For the uncontracted core $M$, put $B=k\varphi(M)$, $\Lambda=MB$, and let $a\equiv0\bmod B$, $a\equiv1\bmod M$. Thus $a/\Lambda=(\overline B\bmod M)/M\bmod1$. The points at the exact endpoint are integer solutions to $(v-a)z\equiv1\bmod\Lambda$ in a box of horizontal length $P$ and nominal vertical length $\Lambda/P$ (an $\exp(O_K(G))$ multiplicative vertical adjustment is immaterial here). [A. Pascadi, *Large sieve inequalities for exceptional Maass forms and the greatest prime factor of $n^2+1$*, Lemma 4.4](https://doi.org/10.1017/fmp.2026.10025) bounds such a count by an area-over-modulus multiple of a simultaneous Diophantine approximation quantity, with a divisor-type factor and a gcd error. For any normalized horizontal coordinate $\alpha$ in this box,
\[
 \alpha=-(\overline B\bmod M)/M+O(P/\Lambda)\pmod1 .
\]
For every fixed $J>0$ and all $1\le t\le P^J$, the rational part has distance at least $1/M$ from the nearest integer after multiplication by $t$, and $tP/\Lambda=o(1/M)$ because $B\gg P^{J+1}$. Hence $(\Lambda/P)\|t\alpha\|\gg B/P\gg P^J$; for larger $t$, the cost $t$ already exceeds $P^J$. The lemma's quantity $\min_{t\ge1}\{t+(\Lambda/P)\|t\alpha\|+(\Lambda/Y_{\ell})\|t\beta\|\}$ therefore exceeds $P^J$ up to an absolute constant for every fixed $J$, regardless of the choice of vertical coordinate $\beta$. Its direct use on this full box does not even furnish a power saving in $P$ compared to counting horizontal integers trivially. This is a failure of that **particular** estimate at this center, not a purported lower bound for the actual number of points and not an impossibility result for other methods.

# The exact CRT graph axioms alone cannot force a half-height center

**Status:** independently audited PASS by audit_final. Rigorous NEGATIVE theorem for the abstract CRT graph, not a counterexample to any Erdős solution theorem. The construction gives actual graph nodes and no short CRT center, and explains why an order-improvement proof by forcing the low-height center cannot be purely a consequence of coprime moduli/graph congruences. It deliberately omits the arithmetic condition B=k phi(M); stronger proofs must exploit that or another property of actual solution cores. No count lower bound on graph SIZE is claimed: a nonempty graph is enough to obstruct universal low-W factor forcing.

Fix any beta<1/2. For every sufficiently large Q, choose prime p in [Q,2Q] and a much larger prime M, with M>=Q^100 (e.g. choose M near exp((log Q)^(7/5)) by Bertrand; then s=log(BM)/log Q tends to infinity, s²=o(log Q), matching a growing compact-type graph scale). Let A vary over integer interval [M/Q,2M/Q], B=M+A. Then B,M coprime, B/M=1+O(1/Q). We show there exist many B for which:
* some positive integer z<=BM/Q satisfies pz=1 mod B and (p−1)z=1 mod M;
* no nonzero signed a,r with |a|<=Q^beta, |r|<=M Q^(beta−1) satisfy B r=a mod M.

The latter rules out every nonzero short center (a,R) with B|R,M|R−a, |a|<=Q^beta, |R|<=BM Q^(beta−1), by R=B r. In particular any active ideal factor of W<beta with derivative-center bounds would contradict this graph; no universal guarantee of a half-height factor follows solely from the abstract graph constraints.

## 1. Elementary incomplete inverse rectangle estimate

For prime M and nonzero c mod M, write e_M(v)=exp(2 pi i v/M). Complete Kloosterman sums obey |sum_{x !=0} e_M(A x + B/x)| << M^(3/4) if B !=0 (the classical elementary bound, sufficient here). For completeness square absolute value, group by h=x−y:
 |S|²=M−1 +sum_{h!=0} e_M(Ah) sum_{y!=0,−h} e_M(−B h/(y(y+h))).
Put y=h t. Let T(c)=sum_{t!=0,−1} e_M(c/[t(t+1)]). Inner sum=T(−B/h), and h→−B/h permutes nonzero residues. Orthogonality gives
 sum_c |T(c)|² = M #{t,u!=0,−1: t(t+1)=u(u+1)} <= 2M²,
since each quadratic fiber at most two. Cauchy yields |S|²<<M^(3/2), as claimed. If B=0,A nonzero sum equals −1.

For AP intervals E,F of residues mod M (ordinary arithmetic progressions of length at most M, step invertible mod M), the unnormalized Fourier transform sums satisfy sum_h |Ehat(h)| << M log M, and same for F, by geometric progression bound min(length, const M/dist(h step,MZ)). Thus Fourier expansion of condition xy=c mod M and the complete sum bound give
 # {x in E,y in F: xy=c mod M}
 = |E||F|/M + O(M^(3/4) log² M),
uniformly over progressions contained in nonzero residues. (Zero frequency exact main M−1 over M² differs by O(1); nonzero frequencies with one zero use −1.) For a union of k disjoint AP intervals F, same estimate with error multiplied by k by summing.

## 2. Many moduli with a graph node

Take integer v in J=[M/4,M/2]. Require
 A v = (p−1)^(-1) mod M,           (M prime,p<M)
 (M+A) v = −1 mod p.
Split A by residue a0 mod p, excluding one a0 with M+a0=0 mod p. Then v occupies the fixed progression v=−(M+a0)^(-1) mod p. The preceding rectangle estimate for A in I=[M/Q,2M/Q] with residue a0 and v in J in that progression counts pairs:
 (M/(Qp)+O(1))(M/(4p)+O(1))/M + O(M^(3/4) log² M).
Sum over p−1 admissible residues. As M>=Q^100, total is asymptotic to M/(4Qp), in particular >>M/Q²; every A has at most one v because Av fixed unit mod M and v range length<M.

Define z=(Bv+1)/p positive integer from second congruence. Its size <=(BM/2+1)/p <=BM/Q for large Q. Then p z−1=Bv divisible B. Also
 (p−1)z−1=((p−1)Bv−1)/p
is divisible M by first congruence and integrality, since gcd(p,M)=1. Thus this is a genuine exact graph node for these B,M.

## 3. Bad short-center graphs are negligible among these nodes

Fix a nonzero signed a with |a|<=Q^beta. A short center r as above, together with the valid v condition, implies
 r = a(p−1) v mod M,
because A unit mod M. Put u=a(p−1), integer nonzero, |u|<=Q^(beta+1+o). For v in J, requiring its signed residue u v mod M to lie in [−M Q^(beta−1),M Q^(beta−1)] says v lies in union of O(|u|+1) real intervals, total length O(M Q^(beta−1)). Indeed the linear phase u v/M traverses O(|u|+1) integer-centered windows of radius Q^(beta−1), each preimage length O(M Q^(beta−1)/|u|). Their intersections with J and each fixed v residue mod p form O(|u|+1) disjoint integer AP intervals after boundary rounding, total cardinality O(M Q^(beta−1)/p+|u|+1).

Apply section 1 to each A-residue a0 and each allowed v interval. Main term at most
 O((M/(Qp)+1)(M Q^(beta−1)/p+|u|+1)/M)
per a0. Summing over p residues gives O(M Q^(beta−2)/p+poly(Q)), and error O(p(|u|+1) M^(3/4) log² M). Summing over all at most 2Q^beta a, valid graphs admitting a short center number
 O(M Q^(2beta−2)/p + M^(3/4) Q^(2beta+2+o) log² M + poly(Q)).
First term relative to M/(Qp) is Q^(2beta−1)->0. Remaining terms negligible by M>=Q^100 (for M even larger, log²M absorbed into M^o). Therefore a proportion tending to one of constructed nonempty graphs has no such center. Since beta<1/2 arbitrary fixed, all low-height W<beta−epsilon derivative-center factors are impossible on these graphs by the exact coefficient implication in all-degree center proof.

## 4. Scope and significance

B=M+A in this construction is NOT k phi(M) for integer k: M is prime and phi(M)=M−1, while B between M and M+2M/Q. These are not arithmetic solutions of Erdős #828 and do not disprove any actual-solution claim. They do show that the half-height center cannot be forced for every nonempty exact graph with the usual size relations (even B/M−1~1/Q). A lattice-only strategy that treats B,M as arbitrary coprime numerical moduli cannot universally force low leading height. Improving the unrestricted saving order therefore requires the extra totient relation or other actual-solution restrictions, or a method that handles occupied leaves WITHOUT universal low-center forcing. This is a meaningful obstruction to that specific route, not a proof of optimality of the current counting bound.


# Strict quarter barrier in predecessor row rank six

**Theorem.** For every fixed $\epsilon>0$, odd exact solutions $n\le X$ of $k\varphi(n)=n+1$, over all multipliers, whose predecessor valuation rows have rational rank at most six number
\[
 O_\epsilon(X^{497/2000+\epsilon})=O_\epsilon(X^{1/4-3/2000+\epsilon}).
\]
The same exponent holds for the earlier moving-small-radical support corollary when residual high-coordinate rank is at most three, with its original subpower-dictionary hypotheses: a witnessing numerical prime set $S$ containing the multiplier support, with $\sum_{q\in S}\log q=o(H)$ and either $\Omega(n+1)=O(H^{1/3}(\log H)^{2/3})$ or $|S|\le(\log H)^{1+o(1)}$, with the original fixed-function uniformity conventions. Here $H=\log(X+1)$. This is a local count, not the unrestricted global counting theorem, an absolute rank bound or finiteness.

## 1. Earlier reductions and all cases except three high carriers

Use the previously verified high-coordinate reduction (`rank6-two-sevenths.md`, `rank6-one-quarter.md`): fixed row rank at most six admits a fixed numerical low-label dictionary containing the multiplier labels, leaving high-coordinate row rank at most three. The complete low core $M$ of all high-free rows, the multiplier $k$, and associated low data have uniform $X^{o(1)}$ dictionaries. The same dictionary statements hold under the moving support hypotheses by the earlier moving-support corollary and its rank-six extension. High rank at most two is covered by independently audited rank-five exponents; the conditional non-pure high-rank-two cost $\exp(W/8+o(H))$ from `rank5-one-ninth.md` suffices here.

Remove pure parallel-power configurations globally, as in `rank6-two-sevenths.md`. A degenerate full parallel self-divisor gives $N=n+1=(p-1)^d$ for even $d\ge2$. For $d=2$, $n=(p-1)^2-1=(p-2)p$ is a square lift of exact seed $p-2$, of the same multiplier and row rank no larger; use the previous verified rank-six exponent $1/4$ at square-root scale to get $X^{1/8+o(1)}$. In the moving-support case the seed has the same successor prime support and residual high rank, since the removed row predecessor equals the seed successor; the previous moving residual rank-three exponent $1/4$ applies at the same scale. The displayed moving hypotheses persist after constant rescaling. For $d=4$ invoke the earlier fixed prescribed-power-kernel count (`macro-kernel-binomial-count.md`, Theorem 137 alternative divisor net) with kernel 1, giving $X^{1/5+o(1)}$. For even $d\ge6$ directly enumerate $p-1\le (X+1)^{1/6}$ and $O(H)$ possible exponents. Every subsequent active self-divisor witness is nondegenerate.

For $t\ge4$ high carriers use the earlier exact rank-six incidence certificate with the improved conditional $W/8$ bound. Let $a=\log p_{\min}$ for the least high carrier and $W$ the total high predecessor log-mass counted with multiplicity. The exact prefix deficit gives $\log M\ge a-O(\log H)$, $a\le H/(t+1)+O(\log H)$. Revealing the least carrier costs $a+o(H)$, leaves unknown rank at most two, and reconstructs the enlarged known core $M'$ with $\log M'\ge2a-O(\log H)$ at subpower overhead by the common-ray dictionary argument in the cited proof. The conditional $W/8$ count therefore gives cost at most
\[
 H/8+3a/4+o(H).
\]
For $t\ge7$ this is at most $7H/32+o(H)$. For $4\le t\le6$ retain the exact finite rational-mixture certificate of `rank6-one-quarter.md` (`wall1_rank6_quarter_verify.py` and its JSON witness dictionaries). Its conditional retained-plane charge $1/6$ may be replaced by the smaller $1/8$, and every other charge is unchanged. For all certified nonexceptional spaces this gives the same cost $2W/7+o(H)$ with $W\le H-a+O(\log H)$. The maximum of the minimum of the two costs is $7H/29$, with intersection $a=9H/58$. If cheap rays span at most a plane, the earlier disclosure proof gives cost $W/4+o(H)$; combined with first-carrier cost this is at most $7H/32+o(H)$.

The exceptional four-carrier space has high parts $x,y,z,z$. Reveal the smallest of the three high variables. The weighted variable mass plus $\log M$ is at least five times its log, up to $O(\log H)$, because every high carrier is at least that variable and $M$ is at least the least carrier up to a polynomial factor. Cost is at most $H/5+o(H)$. If revealed variable is the repeated one, final two rows obey the hyperbola. If it is a singleton, the verified singleton-plus-equal-pair resultant argument of the preceding rank-five proof reconstructs remaining rows with subpower completions; the enlarged proper core still has strict deficit.

The exceptional five-carrier space has high parts $x,y,y,z,z$. If either repeated variable $y,z$ has log at most $7H/29$, reveal it and use the same singleton-plus-pair resultant. Otherwise $2\log y+2\log z>28H/29$, so $\log x<H/29$. Reveal $x$, then residual rank-two conditional count costs at most $H/8+o(H)$, with strict total saving. These disclosures and all entropy overheads have exactly the same moving-support validity as in the earlier rank-six extension. Consequently every $t\ge4$ contributes $O(X^{7/29+\epsilon})$ or better. Cases $t\le2$ have the one-row equation or last-two hyperbola. Only $t=3$ remains.

## 2. Three carriers: convert the exact equation to a square on a modular inverse graph

For each known $M,k$, put $K=k\varphi(M)$, $A=K-M>0$, and $P=KM$. By squarefreeness and cyclicity $(K,M)=1$, so $(A,P)=1$. In fixed and moving support versions, $\operatorname{rad}(K)=X^{o(1)}$ uniformly: every prime divisor is in the known deleted numerical support (including multiplier support).

Write $n=Mpqr$ with distinct odd primes $p\le q\le r$ the three high carriers. Use $B=X^{1/4}$, and fix
\[
 \delta=3/500=.006,\qquad \tau=1/40=.025.
\]
If $p\le B^{1-\delta}$, enumerate it. Remaining two primes obey the exact hyperbola: for known proper core $C=Mp$, put $K'=k\varphi(C)>C$, $A'=K'-C$. Then
\[
 (A'q-K')(A'r-K')=K'C+A'.
\]
Factors on left positive by proper cofactor deficits. Each divisor of nonzero right side, of size $X^{O(1)}$, determines the pair; divisor bound uniform $X^{o(1)}$. This branch costs $B^{1-\delta+o(1)}$.

In other branch all three primes exceed $B^{1-\delta}$. The cofactor deficit gives $M\ge p/\operatorname{poly}(H)$, and $Mpqr\le B^4$, so uniformly
\[
 B^{1-\delta-o(1)}\le M,p,q,r\le B^{1+3\delta+o(1)},\qquad K/M=1+O(1/p),\quad P\le B^{2+6\delta+o(1)}.
\]
The ratio follows from $K(p-1)(q-1)(r-1)=Mpqr+1$. In particular $A\ll M/p$. Put $u=Ap-K>0$, $S=q+r$, $T=qr$. The exact equation gives
\[
 uT=K(p-1)(S-1)+1,
\]
and $AK(p-1)=K(u+M)$. Thus positive integer $v=AT-K(S-1)$ satisfies
\[
 uv=P(S-1)+A,\qquad uv\equiv A\pmod P.
\]
Furthermore integer
\[
 F(u,v)= A^2\left(1+\frac{uv-A}{P}\right)^2-4AK\frac{uv-A}{P}-4Av
\]
is exactly $A^2(q-r)^2$, a nonzero square. Given $(u,v)$, both $p$ and unordered pair $q,r$ are determined. Count larger set of inverse-graph pairs with nonzero square $F$.

Since $p$ least, $u\le Ap\ll M\le B^{1+3\delta+o(1)}$. Discard $u\le B^{1-\delta}$ by enumeration and fixed-$p$ hyperbola. Divide remaining $u$ into complete dyadic intervals $I=[U,2U)$ (enlarge terminal intervals), $U\ge B^{1-\delta}/2$, $U\le B^{1+3\delta+o(1)}$. Since $S\le B^{1+3\delta+o(1)}$, for each bin actual $v$ lie in $[1,V]$ with
\[
 V\ll P B^{1+3\delta+o(1)}/U.
\]
Number of blocks length at most $P$ needed is $R\ll1+V/P$, and $UR\ll B^{1+3\delta+o(1)}=B^{1.018+o(1)}$. In each block at most one $v$ per $u$ meets congruence, so raw count $N_0\ll UR$. All $F$ values on graph are integers of absolute value $B^{O(1)}$.

## 3. Uniform auxiliary-modulus distribution by modular van der Corput

Take distinct odd auxiliary primes $\ell_1,\ell_2\in[B^\tau,2B^\tau]$ not dividing $AP$, and put $l=\ell_1\ell_2$. Uniformly for each pair of residue classes $(a,b)\pmod l$,
\[
 N_{a,b}=\frac{|I|V\varphi(P)}{l^2 P^2}+O\left(\frac{UR}{l}B^{-.077+o(1)}\right).\tag{1}
\]
For single block $J$ of $v$ of length at most $P$, write $u=a+lx$, $v=b+lw$. Lengths of intervals for $x,w$ differ from $|I|/l,|J|/l$ by at most a constant; latter interval has length less than $P$. If $Y\asymp U/l$ former length, then $Y\ge B^{.944+o(1)}$. Conditional on $(u,P)=1$, admissible residue of $w$ modulo $P$ is $l^{-1}(A u^{-1}-b)$. Erdős--Turán with cutoff $H_0=\lfloor B^{.08}\rfloor$ reduces interval discrepancy to estimates for
\[
 S_h=\sum_{x\text{ in interval},\ (a+lx,P)=1} e_P(h l^{-1}A(a+lx)^{-1}),\quad 1\le |h|\le H_0,
\]
where $e_m(t)=\exp(2\pi i t/m)$.

Choose divisor $D\mid K$ with $D=B^{.74+o(1)}$, containing $p_0^{\min(2,v_{p_0}(K))}$ for every prime $p_0\mid K$. This exists: product of starting factors at most $\operatorname{rad}(K)^2=B^{o(1)}$, greedily extend until crossing $B^{.74}$; largest overshoot $B^{o(1)}$ and $K\ge B^{1-\delta-o(1)}$. Set $m=P/D$, $H_1=\lfloor B^{.16}\rfloor$. Shifts $Dj$, $1\le j\le H_1$, fit: $D H_1=B^{.90+o(1)}\ll Y$.

Differenced phase exact even when $D,m$ overlap. With $s=lDj$, $\beta=-hAj$, subtraction of inverses extracts $D$:
\[
 e_P(h l^{-1}A[(u+s)^{-1}-u^{-1}])=e_m\left(\frac{\beta}{u(u+s)}\right).
\]
Both sides evaluated only on original units. Primes dividing $P$ but not $m$ divide $s$, so both original unit tests identical there. Expand those excluded classes by inclusion-exclusion, $2^{\omega(P)}=B^{o(1)}$ terms; each progression has step coprime to $m$. Remaining mask $(u(u+s),m)=1$. Fourier completion on each such progression (length $\le Y<m$) costs $O(\log m)$ times maximum complete sum with arbitrary linear term $\gamma u$. We establish
\[
 \left|\sum_{u\bmod m\atop (u(u+s),m)=1}e_m\left(\frac{\beta}{u(u+s)}+\gamma u\right)\right|
 \ll B^{o(1)}\sqrt{m\gcd(\beta,m)}.\tag{2}
\]
By CRT each prime dividing squarefree odd $M$ contributes $O(\sqrt{p_0})$ by classical Weil bound for rational additive character sums, unless $p_0\mid\beta$, when use trivial $p_0$ bound. For unit $\beta$, pole order one or two precludes Artin--Schreier degeneration at odd prime. Constant local factors over $M$ contribute $B^{o(1)}$.

For $p_0^a\Vert K/D$, strip $c=\min(v_{p_0}(\beta),v_{p_0}(\gamma),a)$ from phase, paying lifting factor $p_0^c$, reducing modulus to $p_0^j$, $j=a-c$. Case $j=0,1$ trivial with factor $O(p_0)$. For $j\ge2$, shift $s$ divisible by $p_0$, and by $p_0^2$ at $p_0=2,3$ by choice of $D$. If reduced $\beta'$ nonunit then $\gamma'$ unit, derivative unit on allowed classes, stationary phase zero. Otherwise derivative numerator
\[
 g(u)=\gamma' u^2(u+s)^2-\beta'(2u+s).
\]
On unit classes at $p_0>3$, roots mod $p_0$ obey $\gamma' u^3=2\beta'$ and $g'\equiv6\beta'\not\equiv0$, hence at most three roots lift. At $p_0=2,3$, every root mod $p_0^2$ obeys $\gamma'u^3\equiv2\beta'\pmod {p_0^2}$ and $g'\equiv6\beta'\pmod {p_0^2}$, so $v_{p_0}(g')=1$. Two roots mod $p_0^r$, $r\ge2$, in same class mod $p_0^2$ must agree mod $p_0^{r-1}$: for difference $\Delta$ with $v_{p_0}(\Delta)\ge2$, Taylor gives valuation $v_{p_0}(\Delta)+1$ for polynomial difference. Thus at most $p_0^3$ roots uniformly. Derivative denominator unit. Split complete sum into classes modulo $p_0^{\lceil j/2\rceil}$ and sum inner translates modulo $p_0^{\lfloor j/2\rfloor}$ by orthogonality; only derivative roots survive. Taylor terms order at least two vanish mod $p_0^j$, denominators units. This bounds reduced sum by $p_0^{j/2+O(1)}$, absolute $O(1)$. Restore lifting factor to get $p_0^{a/2}\gcd(\beta,p_0^a)^{1/2}p_0^{O(1)}$. Product extra constants $\operatorname{rad}(K)^{O(1)}=B^{o(1)}$. This proves (2), including moving support.

Since $A$ unit, $\gcd(\beta,m)\le |hj|$. By (2) and completion every off-diagonal correlation is
\[
 \ll B^{o(1)}\sqrt{(P/D)|hj|}\le B^{((2.036-.74)+(.08+.16))/2+o(1)}=B^{.768+o(1)}.
\]
Differencing inequality gives $|S_h|^2\ll Y^2/H_1+YB^{.768+o(1)}$. Because $Y\ge B^{.944+o(1)}$, relative square-root saving $.08-o(1)$. Erdős--Turán gives discrepancy $O(YB^{-.077+o(1)})$, absorbing harmonic weights and cutoff. Unit count in $x$ interval $|I|\varphi(P)/(lP)+O(\tau(P))$ by Möbius inversion ($l$ coprime to $P$); $w$ interval length $|J|/l+O(1)$. Rounding and divisor errors absorbed since $Y$ polynomially large. Sum $R$ blocks to prove (1).

## 4. Square sieve and final parameters

For odd prime $\ell\nmid AP$, interpret $F$ polynomial mod $\ell$ via $P^{-1}$. Set $C_0=1-A/P$ and $s_0=u/P$. Then
\[
 F=A^2(C_0+s_0v)^2-4AK(C_0-1+s_0v)-4Av.
\]
For $u\ne0$ mod $\ell$, leading coefficient in $v$ nonzero square $(As_0)^2$, discriminant
\[
 16A^2[P s_0^2-(AC_0-2K)s_0+1].
\]
Nonzero quadratic in $u$, at most two nonzero degenerate rows. For other nonzero rows complete Legendre sum in $v$ is $-1$; at $u=0$ polynomial linear with nonzero coefficient $-4A$, sum zero. Exceptional rows cost at most $\ell$ each. Complete two-variable Legendre sum $O(\ell)$; CRT gives $O(l)$ for product character at $l=\ell_1\ell_2$.

Apply (1), multiplying Jacobi symbol and summing $l^2$ residue pairs. Main term $O(UR/l)$ since $|I|V\varphi(P)/P^2\ll UR$; error $O(UR B^{-.077+o(1)}l)$. Since $l=B^{.05+o(1)}$ and $UR\le B^{1.018+o(1)}$,
\[
 \left|\sum_{(u,v)\text{ in graph}} \left(\frac{F(u,v)}{l}\right)\right|
 \ll B^{.968+o(1)}+B^{.991+o(1)}.
\]
There are $\gg B^{.025}/\log B$ auxiliary primes after omitting divisors of $AP$ (only $O(1)$ large prime divisors). Any nonzero square $F$ of size $B^{O(1)}$ divisible by only $O(1)$ of these primes. Thus its sum of Legendre symbols comparable to number of primes. Elementary square sieve (expand square of character sum over primes) bounds nonzero squares among graph pairs by diagonal $O(N_0\log B/B^{.025})$ plus maximum off-diagonal sum, with absolute constant factors. Zero and negative nonsquares in enlarged graph cause no issue (Jacobi symbol of zero zero). Result $O(B^{.993+o(1)})$ per dyadic bin; $O(\log B)$ bins. Previously discarded small $p$ and small $u$ cost $B^{.994+o(1)}$ each. For each known $M,k$ three-carrier completions number $B^{.994+o(1)}=X^{497/2000+o(1)}$. Restore uniform subpower dictionaries and Section 1 cases (strictly smaller exponents), proving theorem.

## Verification and scope

The new modular inverse square marker, exact factorization and positivity, uniform choice of divisor, completion correlation, prime-power stationary phase including 2,3, finite-field discriminant, latest dyadic parameter arithmetic were independently checked by audit_final (PASS .2485 exponent and moving-small-radical transfer). Earlier finite incidence certificate, conditional rank-two theorem, pure-power kernel bound explicit dependencies. Analytic character sum argument written proof uses classical rational-function Weil bound, Erdős--Turán, van der Corput differencing; not fully Lean formalized or externally peer reviewed.

No direct unrestricted compact global graph transfer: modulus $L_0$ has $\log L_0=s\log Q$, $s\to\infty$, crossing interval length $Q$. Any useful single differencing divisor $D\ll Q$ leaves modulus at least $Q^{s-1}$, square-root complete-sum estimate dwarfs interval. Repeated differencing sufficient to remove discrepancy would need growing number of steps with no established useful saving at this scale. Also square marker derives from exactly two remaining prime rows after removing first, not arbitrary many-prime tail.


# Reading, reproducibility and formal proof scope

The earlier numbered dependency theorems and all old proofs remain in the companion 364-page pre-final compendium, with Theorems 89, 153, 158, 159 and 160 reproduced here. The exact numerical certificate for Theorem 161 was restored and re-executed with byte-identical values: all 100,000 interval comparisons passed, strict maximum $-53349493279/388720000000000<0$. The coefficient cube is $37077/40000$. Independent internal proof auditing was completed before the research freeze. Read the late audit register in the proofs directory for theorem-by-theorem validation and caveats.

Lean v31, pinned official Lean 4.37.1 and Mathlib, passed the 6,725-job cumulative addendum build; both new modules passed two source and kernel replays, repeated axiom/signature output matched, ten actual new declarations, no new axiom or source hole. The source archive includes actual coefficient/linear arithmetic, rank-six square/discriminant/dyadic bounds, marker balance and divided moving-row arithmetic. The older v25 complete historical root and later additive checks are preserved, not represented as a fresh entire historical rebuild. Typed specifications and external exact certificates are distinct from actual Lean proofs. Neither the full analytic theorem nor either open wall is end-to-end proved in Lean.

Acknowledgments: the collaborating user initiated and directed the project, supplied earlier research and proposed the variable-exponent/convergence direction. Earlier Neon High, Gemini, Antigravity and ChatGPT/model streams informed the prior structural approaches. Specialist mathematical, analytic, numerical and formal-verification agents contributed proofs and independent checks under coordination by Paul (Dot). Published auxiliary results are attributed in the proof text and full compendium. No public deposition or journal submission has been made.
