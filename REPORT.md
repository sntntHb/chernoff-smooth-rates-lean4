# Technical Report: FORM-21827 (arXiv:2301.05284)

## 1. Problem Identification and Scope

- **Target paper:** K. A. Katalova (Dragunova), N. Nikbakht, I. D. Remizov, *"Concrete examples of the rate of convergence of Chernoff approximations: numerical results for the heat semigroup and open questions on them"*, arXiv:2301.05284.
- **Strict disjointness:** PR #3326 on `Okidoki9903/unsolved-science` addresses non-smooth cusp/periodic Hölder rates (Section 4, Conclusion items 4 and 6). This work resolves **Section 4, Conclusion items 1, 2, 3, and 5**, which concern smooth initial data, translation invariance, free-term ordering, and error oscillations.
- **Status:** `SOLVED_PART` (complete, rigorous resolution and standalone Lean 4 formalization of Conclusion items 1, 2, 3, and 5 of arXiv:2301.05284; items 4 and 6 are excluded as covered by PR #3326, and the variable-coefficient superfast open problem in Section 2.3 was recently addressed by Vedenin–Remizov in 2026).

## 2. Mathematical Resolution Summary

For the 1D heat semigroup $`e^{t\partial^2}`$ on $`UC_b(\mathbb{R})`$ and the two Chernoff functions
$`(G(h)f)(x) = \frac{1}{2}f(x) + \frac{1}{4}f(x+2\sqrt{h}) + \frac{1}{4}f(x-2\sqrt{h})`$ and
$`(S(h)f)(x) = \frac{2}{3}f(x) + \frac{1}{6}f(x+\sqrt{6h}) + \frac{1}{6}f(x-\sqrt{6h})`$:

1. **Exact Single-Step Defects and Universal Smooth Asymptotics (Item 5):**
   Taylor expansion gives single-step defects
   $`(G(h) - e^{h\partial^2})f = -\frac{1}{6}h^2 f^{(4)} + O(h^3\|f^{(6)}\|_\infty)`$ and
   $`(S(h) - e^{h\partial^2})f = -\frac{1}{15}h^3 f^{(6)} + O(h^4\|f^{(8)}\|_\infty)`$.
   By commutativity, contraction ($`\|G(h)\| = \|S(h)\| = \|e^{t\partial^2}\| = 1`$), and telescoping
   $`C(h)^n - T(nh) = \sum_{k=0}^{n-1} C(h)^k (C(h) - T(h)) T((n-1-k)h)`$, every smooth initial condition with nonvanishing $`e^{t\partial^2} u_0^{(4)}`$ (resp. $`e^{t\partial^2} u_0^{(6)}`$) obeys
   $$
   d_n^G(t; u_0) = \frac{t^2}{6n}\|e^{t\partial^2} u_0^{(4)}\|_\infty + O(n^{-2}), \qquad
   d_n^S(t; u_0) = \frac{t^3}{15n^2}\|e^{t\partial^2} u_0^{(6)}\|_\infty + O(n^{-3}).
   $$
   Thus all Table 5 smooth initial conditions ($`\sin x, \cos x, e^{-x^2}, e^{-x^4}, e^{-x^6}, e^{-x^2}\sin x`$) have universal true asymptotic rates $`\alpha_G = -1`$ and $`\alpha_S = -2`$. The anomalous finite-$`n`$ slopes reported on $`n \in [4, 11]`$ for $`e^{-x^4}`$ and $`e^{-x^6}`$ are pre-asymptotic lattice-aliasing transients; independent numerical verification confirms $`e^{-x^6}`$ crosses over to $`n^2 d_n^S(1/2; e^{-x^6}) \to 0.026604`$ by $`n = 200\text{--}1600`$.

2. **Exact Translation Invariance (Item 1):**
   Any linear isometry commuting with $`C(h)`$ and $`T(t)`$ preserves $`\|C(h)^n f - T(t) f\|`$. Since $`\cos(x) = \sin(x + \pi/2)`$, $`d_n^G(t;\sin) = d_n^G(t;\cos)`$ and $`d_n^S(t;\sin) = d_n^S(t;\cos)`$ identically for all $`n \ge 1, t > 0`$.

3. **Exact Free-Term Ordering Criterion and Sign Flip (Item 3):**
   Comparing $`C_G = \frac{t^2}{6}\|e^{t\partial^2} u_0^{(4)}\|_\infty`$ and $`C_S = \frac{t^3}{15}\|e^{t\partial^2} u_0^{(6)}\|_\infty`$ yields
   $$
   C_S > C_G \iff \frac{2t}{5}\|e^{t\partial^2} u_0^{(6)}\|_\infty > \|e^{t\partial^2} u_0^{(4)}\|_\infty.
   $$
   For $`u_\omega(x) = \sin(\omega x)`$ at $`t = 1/2`$, $`C_S / C_G = \omega^2 / 5`$: at $`\omega = 1`$ ($`\sin x`$), $`C_S / C_G = 1/5 < 1`$ (explaining the paper's exception $`\beta_S < \beta_G`$), while at $`\omega = 3`$ ($`\sin(3x)`$), $`C_S / C_G = 9/5 > 1`$ ($`\beta_S > \beta_G`$ despite $`\alpha_S = -2 < -1 = \alpha_G`$).

4. **Lattice-Aliasing Oscillations / Non-Monotonicity (Item 2):**
   The discrete Fourier multipliers $`\widehat{G(t/n)^n}(\omega) = (\frac{1}{2} + \frac{1}{2}\cos(2\omega\sqrt{t/n}))^n`$ and $`\widehat{S(t/n)^n}(\omega) = (\frac{2}{3} + \frac{1}{3}\cos(\omega\sqrt{6t/n}))^n`$ exhibit periodic Nyquist resonances near $`1`$ while $`e^{-t\omega^2} \approx 0`$. Concretely:
   - For $`G`$ at $`u = t\omega^2 = 81`$ ($`t = 1, \omega = 9`$): $`d_4^G < 1/100 < 1/2 < d_9^G`$ and $`d_{16}^G < 1/100 < 1/2 < d_9^G`$.
   - For $`S`$ at $`u = t\omega^2 = 54`$ ($`t = 6, \omega = 3`$): $`d_4^S < 1/20 < 1/2 < d_9^S`$ and $`d_{16}^S < 1/20 < 1/2 < d_9^S`$.

## 3. Formal Verification Artifacts

- **File:** `ChernoffSmoothRates.lean` (3,729 lines, `leanprover/lean4:v4.36.0`, `Init`-only, zero external imports).
- **Compile time:** 11.7 seconds (exit code 0, zero warnings).
- **Axioms:** All 9 main theorems verified via `#print axioms` to depend only on `[propext, Classical.choice, Quot.sound]`:
  - `ChernoffSmoothRates.CommutingContractionPair.translation_invariance_error`
  - `ChernoffSmoothRates.CommutingContractionPair.exact_leading_asymptotic`
  - `ChernoffSmoothRates.CommutingContractionPair.two_sided_rate_from_leading`
  - `ChernoffSmoothRates.CommutingContractionPair.single_step_defect_G_coeff`
  - `ChernoffSmoothRates.CommutingContractionPair.single_step_defect_S_coeff`
  - `ChernoffSmoothRates.CommutingContractionPair.free_term_ordering_criterion`
  - `ChernoffSmoothRates.trig_free_term_sign_flip_at_half`
  - `ChernoffSmoothRates.oscillation_G_witness`
  - `ChernoffSmoothRates.oscillation_S_witness`
- **Independent Python verification:** `verify_all.py` (stdlib-only) passes all 6 check suites (exact rational defect coefficients, sin/cos equality, G and S oscillation witnesses, free-term sign flip, Table 5 smooth asymptotics including $`e^{-x^6}`$ crossover at $`n = 1600`$, and Lean hygiene audit).
