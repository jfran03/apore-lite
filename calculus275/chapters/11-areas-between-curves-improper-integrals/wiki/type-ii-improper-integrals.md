# Type II Improper Integrals (Vertical Asymptotes)

## Definition
These occur when f(x) has a vertical asymptote somewhere in [a, b].
> Source: Math 275 Week 11 Complete Notes.pdf

**Convergence of a Type II integral:**
- **Case 1:** V.A. at x = b. ∫ₐᵇ f(x) dx = lim_{L→b⁻} ∫ₐᴸ f(x) dx.
- **Case 2:** V.A. at x = a. ∫ₐᵇ f(x) dx = lim_{M→a⁺} ∫ₘᵇ f(x) dx.
- **Case 3:** V.A. at x = c with a < c < b. ∫ₐᵇ f(x) dx = lim_{L→c⁻} ∫ₐᴸ f(x) dx + lim_{M→c⁺} ∫ₘᵇ f(x) dx.

If the limit exists and is finite (in Case 3: if **both** limits exist and are finite), the integral *converges*; otherwise it *diverges*.
> Source: Math 275 Week 11 Complete Notes.pdf

At a singular left endpoint a, use lim_{t↓a} ∫ₜᵇ f; at a singular right endpoint b, use lim_{t↑b} ∫ₐᵗ f. A singularity inside the interval requires two independent one-sided limits.
> Source: MATH275-Week12-Lecture-Notes.pdf

## Key Concepts
- **Split at an interior asymptote:** a V.A. at x = c inside [a, b] must be split there, with a separate one-sided limit on each side.
  > Source: Math 275 Week 11 Complete Notes.pdf, MATH275-Week12-Lecture-Notes.pdf
- **Only asymptotes inside [a, b] matter:** e.g. x/(x² − 1) has V.A.s at x = ±1, but only x = −1 is in [−1, 0].
  > Source: Math 275 Week 11 Complete Notes.pdf
- **Do not apply FTC II across an asymptote:** doing so can produce nonsense, such as a negative value for a positive function.
  > Source: Math 275 Week 11 Problems.pdf
- **If one piece diverges, the whole integral diverges.**
  > Source: Math 275 Week 11 Problems.pdf

## Examples
- **Asymptote at the right endpoint:** ∫₀¹ dx/(1 − x) = lim_{L→1⁻} ∫₀ᴸ dx/(1 − x) = lim [−ln|1 − x|] from 0 to L = lim (−ln|1 − L| + ln 1). As L → 1⁻, 1 − L → 0⁺, so ln|1 − L| → −∞. The integral is ∞: it **diverges**.
  > Source: Math 275 Week 11 Complete Notes.pdf
- **Asymptote at the left endpoint:** ∫₋₁⁰ x/(x² − 1) dx. There are V.A.s at x = ±1; only x = −1 is in [−1, 0]. = lim_{M→−1⁺} ∫ₘ⁰ x/(x² − 1) dx. Substitute u = x² − 1, du/2 = x dx, with u(0) = −1 and u(M) = M² − 1: = lim ½ ∫_{M²−1}^{−1} du/u = lim ½[ln|u|] = lim (½ ln|−1| − ½ ln|M² − 1|). As M → −1⁺, M² − 1 → 0, so ln|M² − 1| → −∞. The integral is ∞: it **diverges**.
  > Source: Math 275 Week 11 Complete Notes.pdf
- **Asymptote inside the interval:** ∫₋₁² dx/∛x. There is a V.A. at x = 0, so split there: lim_{L→0⁻} [(3/2)x^{2/3}] from −1 to L + lim_{M→0⁺} [(3/2)x^{2/3}] from M to 2 = (0 − (3/2)(−1)^{2/3}) + ((3/2) · 2^{2/3} − 0) = 3/∛2 − 3/2 ≈ 0.881. Both limits are finite, so the integral **converges**.
  > Source: Math 275 Week 11 Complete Notes.pdf
- **∫₀¹ dx/√x** = lim_{t→0⁺} [2√x] from t to 1 = lim (2 − 2√t) = 2.
  > Source: Math 275 Week 11 Problems.pdf
- **∫₀¹ dx/x diverges:** ∫ₜ¹ dx/x = −ln t → ∞ as t → 0⁺.
  > Source: Math 275 Week 11 Problems.pdf
- **∫₀¹ dx/∛x (M4):** the integrand is unbounded at x = 0, so this is lim_{c→0⁺} ∫꜀¹ x^{−1/3} dx = lim [(3/2)x^{2/3}] from c to 1 = 3/2.
  > Source: Math 275 Week 11 Problems.pdf
- **∫₀³ dx/(x − 1)^{2/3}:** the problem is at x = 1; split there. An antiderivative is 3(x − 1)^{1/3}. ∫₀¹ = 0 − (−3) = 3 and ∫₁³ = 3∛2 − 0. Total 3 + 3∛2 ≈ 6.78.
  > Source: Math 275 Week 11 Problems.pdf
- **∫₀¹ ln x dx:** by parts: [x ln x − x] from t to 1 = −1 − (t ln t − t) → −1, since t ln t → 0.
  > Source: Math 275 Week 11 Problems.pdf
- **∫₀¹ x ln x dx (M12):** the integrand is not defined at x = 0, so take a limit. By parts, ∫ x ln x dx = (x²/2) ln x − x²/4, and ∫꜀¹ x ln x dx = −¼ − (c²/2) ln c + c²/4. As c → 0⁺, c² ln c → 0 (by l'Hôpital's rule), so the integral converges to −¼. It is negative because ln x < 0 on (0, 1).
  > Source: Math 275 Week 11 Problems.pdf
- **∫₋₁¹ dx/x² (M9):** the integrand is unbounded at x = 0, inside the interval, so split: ∫₋₁⁰ + ∫₀¹. Now ∫꜀¹ dx/x² = 1/c − 1 → ∞ as c → 0⁺, so the integral **diverges**. Applying FTC II across the asymptote gives [−1/x] from −1 to 1 = −2, which is nonsense: a positive function cannot have a negative integral.
  > Source: Math 275 Week 11 Problems.pdf

## Common Misconceptions
- **∫₋₁¹ dx/x = 0 because 1/x is odd:** wrong. The integral is improper at 0, and ∫₀¹ dx/x diverges, so the whole integral diverges. Symmetry arguments need convergent integrals.
  > Source: Math 275 Week 11 Problems.pdf
- **Applying FTC II across an interior asymptote** (e.g. getting −2 for ∫₋₁¹ dx/x²).
  > Source: Math 275 Week 11 Problems.pdf

## Related Topics
- [p-Integrals (The Two Power Tests)](p-integrals.md)
- [Type I Improper Integrals](type-i-improper-integrals.md)
- [Classifying Improper Integrals](classifying-improper-integrals.md)
- [Areas of Infinite Regions](infinite-region-areas.md)
