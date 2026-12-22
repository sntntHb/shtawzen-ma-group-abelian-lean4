# Complete Classification of Shtawzen's MA-Group $`F_G`$ for Abelian Groups

[![Lean 4](https://img.shields.io/badge/Lean%204-v4.36.0-blue)](https://lean-lang.org/) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE) [![unsolved-science PR #5007](https://img.shields.io/badge/unsolved--science-PR%20%235007-purple)](https://github.com/Okidoki9903/unsolved-science/pull/5007) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25543279.svg)](https://doi.org/10.5281/zenodo.25543279)

This directory contains a complete mathematical resolution and standalone, zero-import Lean 4 (`v4.36.0`) formalization of **Open Problem 2** from:

> Oliver V. Shtawzen, *"On A Novel Group Derived From a Generalization of Integer Exponents and Open Problems"*, *Galoitica: Journal of Mathematical Structures and Applications* (GJMSA), Vol. 1, No. 1, pp. 12–35 (2022), DOI `10.54216/gjmsa.010102`, Section 3 (p. 34):
>
> **"Describe MA- group $`F_G`$ for any abelian group $G$."**

## Definitions (Verbatim from Shtawzen 2022, Def. 1 & Section 3)

For an additive abelian group $(G, +)$, the set of **power maps** is

$$F_G = \bigl\{\varphi : G \to G \;\bigm|\; \varphi(-x) = -\varphi(x) \text{ and } \varphi(f(x)) = f(\varphi(x)) \text{ for all } f \in \operatorname{Aut}(G),\; x \in G\bigr\}.$$

Under pointwise addition $(\varphi + \psi)(x) = \varphi(x) + \psi(x)$, $`(F_G, +)`$ is an abelian group called the **MA-group** of $G$ (and a $\mathbb{Z}$-module called the **MA-module** of $G$).

## Main Theorems Proved & Formalized

1. **Theorem 1 (Universal Orbit-Stabilizer Decomposition — `maGroup_iso_prodFixed`):**
   For **every** abelian group $G$ (finite or infinite), the MA-group $`F_G`$ is isomorphic (as an abelian group and $\mathbb{Z}$-module) to the direct product over $\operatorname{Aut}(G)$-orbits of the stabilizer fixed-point subgroups:
   $$F_G \;\cong\; \prod_{\omega \in G / \operatorname{Aut}(G)} G^{\operatorname{Stab}_{\operatorname{Aut}(G)}(x_\omega)},$$
   where $G^{\operatorname{Stab}(x)} = \{y \in G : \forall f \in \operatorname{Aut}(G),\; f(x) = x \implies f(y) = y\}$. Independence of the choice of orbit representatives $`x_\omega`$ is proved constructively in `stabFixed_iso_of_orbitRel`.

2. **Theorem 2 (Hom-Orthogonal Direct Product Theorem — `maGroup_prod_iso`, `maGroup_coprime_prod_iso`):**
   Whenever $\operatorname{Hom}(A, B) = 0$ and $\operatorname{Hom}(B, A) = 0$ (in particular, for any coprime-exponent abelian groups),
   $$F_{A \times B} \;\cong\; \bigl(\operatorname{Orbit}(B) \to F_A\bigr) \times \bigl(\operatorname{Orbit}(A) \to F_B\bigr) \;\cong\; F_A^{|B/\operatorname{Aut}(B)|} \times F_B^{|A/\operatorname{Aut}(A)|}.$$
   For finite abelian groups, primary decomposition $`G = \bigoplus_{i=1}^k G_{p_i}`$ reduces $`F_G`$ completely to finite abelian $p$-groups:
   $$F_G \;\cong\; \prod_{i=1}^k F_{G_{p_i}}^{\prod_{j \neq i} |G_{p_j}/\operatorname{Aut}(G_{p_j})|}.$$

3. **Theorem 3 (Exact Fixed-Point Subgroup Classification for ALL Finite Abelian $p$-Groups — `finite_pgroup_stabFixed_unified`):**
   For **every** finite abelian $p$-group $P$ (prime $p$, exact exponent $p^E$, $E \ge 1$) and **every** $x \in P$,
   $$P^{\operatorname{Stab}_{\operatorname{Aut}(P)}(x)} \;=\; \langle x \rangle + P^{\operatorname{Aut}(P)},$$
   where:
   - $P^{\operatorname{Aut}(P)} = \{0\}$ whenever $p$ is odd (`finite_pgroup_odd_stabFixed`) or $p = 2$ and $|2^{E-1} P| > 2$ (`finite_2group_mult_ge2_stabFixed`),
   - $`P^{\operatorname{Aut}(P)} = \{0, z_0\} \cong \mathbb{Z}/2\mathbb{Z}`$ when $p = 2$ and $`2^{E-1} P = \{0, z_0\}`$ with $`z_0 \neq 0`$ (`finite_2group_mult_eq1_stabFixed`).

   Hence $`F_P \cong \prod_{\omega \in P/\operatorname{Aut}(P)} (\langle x_\omega \rangle + P^{\operatorname{Aut}(P)})`$ is an explicit direct product of finite cyclic groups.

4. **Theorem 4 (Complete Explicit Classification of Free Abelian Groups $\mathbb{Z}^n$ — `maGroup_freeAbelian_iso`):**
   For **every** $n \ge 1$,
   $$F_{\mathbb{Z}^n} \;\cong\; \mathbb{Z}^{\mathbb{N}_{>0}}$$
   (independent of $n$), via $c \mapsto (\varphi(0) = 0,\; \varphi(x) = c(\gcd(x)) \cdot (x/\gcd(x)))$.

5. **Correction of Two Oversights in Shtawzen (2022), p. 33 (`maGroup_Z2_iso`, `maGroup_Z2_prod_Z3_iso`):**
   - For $`G = \mathbb{Z}_2`$, $`\operatorname{Aut}(\mathbb{Z}_2) = \{\mathrm{id}\}`$, so $`F_{\mathbb{Z}_2} \cong \mathbb{Z}_2 \times \mathbb{Z}_2`$ (order $4$, not $2$).
   - For $`G = \mathbb{Z}_2 \times \mathbb{Z}_3 \cong \mathbb{Z}_6`$, Theorem 2 gives $`F_{\mathbb{Z}_6} \cong F_{\mathbb{Z}_2}^2 \times F_{\mathbb{Z}_3}^2 \cong \mathbb{Z}_2^4 \times \mathbb{Z}_3^2`$ (order $144$, refuting the claimed $`F_{\mathbb{Z}_6} \cong \mathbb{Z}_6`$ of order $6$ on p. 33).

## Files

- `ShtawzenMAGroupAbelian.lean` — Standalone `Init`-only Lean 4 (`v4.36.0`) formalization (zero external imports, zero custom axioms).
- `lean-toolchain` — `leanprover/lean4:v4.36.0`.
- `verify_all.py` — Portable Python 3 stdlib-only verification script (algebraic checks, live Lean 4 compilation, axiom & hygiene audit).
- `REPORT.md` — Detailed technical report, novelty audit, and verification summary.

## Verification

Run:

```bash
python verify_all.py
```

Expected final line: `ALL CHECKS PASSED`.

## Citation

- **Version DOI (`v1.0.0`):** [10.5281/zenodo.25543279](https://doi.org/10.5281/zenodo.25543279)
- **Concept DOI (all versions):** [10.5281/zenodo.25543278](https://doi.org/10.5281/zenodo.25543278)
- **Zenodo Record:** https://zenodo.org/record/25543279
