# p-Integrals (The Two Power Tests)

## Definition
**The two power tests:** ∫₁^∞ x⁻ᵖ dx converges exactly when p > 1, while ∫₀¹ x⁻ᵖ dx converges exactly when p < 1. For p ≠ 1 the primitive is x^{1−p}/(1 − p): the power must vanish at the problematic end. At p = 1 the primitive ln x is unbounded at both ends.
> Source: MATH275-Week12-Lecture-Notes.pdf

## Key Concepts
- **Value at ∞:** ∫₁^∞ dx/xᵖ converges exactly when p > 1, and then equals 1/(p − 1).
  > Source: Math 275 Week 11 Problems.pdf
- **Derivation at ∞ (p > 0):** for p ≠ 1, ∫₁ᴿ x⁻ᵖ dx = (R^{1−p} − 1)/(1 − p), which → 1/(p − 1) if p > 1 and → ∞ if p < 1. For p = 1: ln R → ∞.
  > Source: Math 275 Week 11 Problems.pdf
- **Value at 0:** ∫ₜ¹ x⁻ᵖ dx = (1 − t^{1−p})/(1 − p) → 1/(1 − p) if p < 1; it diverges if p ≥ 1.
  > Source: Math 275 Week 11 Problems.pdf
- **At 0 the rule is the reverse of the rule at ∞.**
  > Source: Math 275 Week 11 Problems.pdf
- **No p works on (0, ∞):** ∫₀^∞ dx/xᵖ never converges, since ∫₀¹ needs p < 1 and ∫₁^∞ needs p > 1.
  > Source: Math 275 Week 11 Problems.pdf
- **Useful facts:** ∫₁^∞ dx/x diverges; ∫₁^∞ dx/x² converges.
  > Source: Math 275 Week 11 Complete Notes.pdf
- **Logarithmic version:** substituting u = ln x, du = dx/x turns ∫ₑ^∞ dx/(x(ln x)ᵖ) into ∫₁^∞ du/uᵖ, which converges exactly when p > 1. In particular p = 1 gives divergence: ∫ₑ^∞ dx/(x ln x) diverges, although the integrand is smaller than 1/x.
  > Source: Math 275 Week 11 Problems.pdf

## Examples
- **∫₁^∞ dx/x²** = lim_{R→∞} [−1/x] from 1 to R = lim (1 − 1/R) = 1.
  > Source: Math 275 Week 11 Problems.pdf
- **∫₁^∞ dx/√x diverges:** ∫₁ᴿ x^{−1/2} dx = 2√R − 2 → ∞.
  > Source: Math 275 Week 11 Problems.pdf
- **∫₁^∞ dx/x³ (M2):** lim_{R→∞} [−1/(2x²)] from 1 to R = lim (½ − 1/(2R²)) = ½.
  > Source: Math 275 Week 11 Problems.pdf
- **∫₀¹ dx/∛x:** p = ⅓ < 1, converges (to 3/2).
  > Source: Math 275 Week 11 Problems.pdf
- **∫₀¹ dx/x^{0.9}:** converges, since at 0 we need p < 1 and p = 0.9.
  > Source: Math 275 Week 11 Problems.pdf
- **∫₀^∞ dx/x²:** diverges: it is improper at both ends, and near 0 we have ∫₀¹ dx/x² with p = 2 ≥ 1.
  > Source: Math 275 Week 11 Problems.pdf
- **|x − 1|^{−2/3} near 1:** both one-sided limits are finite, as the near-zero power test predicts since 2/3 < 1 (see [Areas of Infinite Regions](infinite-region-areas.md)).
  > Source: MATH275-Week12-Lecture-Notes.pdf

## Related Topics
- [Type I Improper Integrals](type-i-improper-integrals.md)
- [Type II Improper Integrals](type-ii-improper-integrals.md)
- [The Comparison Test](comparison-test.md)
