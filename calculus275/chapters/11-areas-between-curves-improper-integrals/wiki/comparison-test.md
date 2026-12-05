# The Comparison Test

## Definition
**Theorem (comparison test):** Suppose f and g are continuous with 0 ≤ f(x) ≤ g(x) for x ≥ a.
- (i) If ∫ₐ^∞ g(x) dx converges, so does ∫ₐ^∞ f(x) dx.
- (ii) If ∫ₐ^∞ f(x) dx diverges to ∞, so does ∫ₐ^∞ g(x) dx.

This also works for integrals of the form ∫₋∞ᵇ and ∫₋∞^∞. It does not tell you what value the integral converges to.
> Source: Math 275 Week 11 Complete Notes.pdf

Near a problematic endpoint, suppose 0 ≤ f ≤ g. Convergence of ∫ g implies convergence of ∫ f; divergence of ∫ f implies divergence of ∫ g. An upper bound by a divergent integral gives no conclusion.
> Source: MATH275-Week12-Lecture-Notes.pdf

## Key Concepts
- **Picture:** a smaller function under a finite area has finite area; a larger function over an infinite area has infinite area.
  > Source: Math 275 Week 11 Complete Notes.pdf
- **Which direction gives a conclusion:** to prove convergence, bound the integrand *above* by something whose integral converges. To prove divergence, bound it *below* by something whose integral diverges. Bounding above by a divergent integral (or below by a convergent one) proves nothing.
  > Source: MATH275-Week12-Lecture-Notes.pdf, Math 275 Week 11 Complete Notes.pdf
- **Use when there is no elementary antiderivative:** e.g. |cos x|/x², e^{−x²}.
  > Source: Math 275 Week 11 Complete Notes.pdf, Math 275 Week 11 Problems.pdf
- **Bound the value too:** if 0 ≤ f(x) ≤ 1/x² for x ≥ 1, then ∫₁^∞ f converges to a value between 0 and 1 (since ∫₁^∞ dx/x² = 1). It need not equal 1.
  > Source: Math 275 Week 11 Problems.pdf
- **Large-x behaviour as a quick guide:** e.g. for large x, x/(x² + 1) behaves like 1/x and x/(x² + 1)² like 1/x³.
  > Source: Math 275 Week 11 Problems.pdf
- **Different bounds at each end:** when an integral is improper at both ends, split it and compare each piece separately.
  > Source: MATH275-Week12-Lecture-Notes.pdf

## Examples
- **∫₁^∞ |cos x|/x² dx converges** (the integrand has no elementary antiderivative): since 0 ≤ |cos x|/x² ≤ 1/x² and ∫₁^∞ dx/x² converges, the comparison test implies our integral converges as well.
  > Source: Math 275 Week 11 Complete Notes.pdf
- **∫₁^∞ dx/(x³ + 1):** 0 ≤ 1/(x³ + 1) ≤ 1/x³, and ∫₁^∞ x⁻³ dx converges: converges.
  > Source: Math 275 Week 11 Problems.pdf
- **∫₁^∞ (2 + sin x)/x dx:** (2 + sin x)/x ≥ 1/x, and ∫₁^∞ dx/x diverges: diverges.
  > Source: Math 275 Week 11 Problems.pdf
- **∫₁^∞ e^{−x²} dx:** for x ≥ 1, x² ≥ x so e^{−x²} ≤ e⁻ˣ, and ∫₁^∞ e⁻ˣ dx converges: converges.
  > Source: Math 275 Week 11 Problems.pdf
- **∫₂^∞ dx/ln x diverges:** for x ≥ 2, 0 < ln x < x, so 1/ln x > 1/x, and ∫₂^∞ dx/x diverges.
  > Source: Math 275 Week 11 Problems.pdf
- **∫₁^∞ (2 + sin x)/x² dx converges:** 0 ≤ (2 + sin x)/x² ≤ 3/x².
  > Source: Math 275 Week 11 Problems.pdf
- **∫₁^∞ dx/(x + eˣ) converges:** 0 ≤ 1/(x + eˣ) ≤ e⁻ˣ.
  > Source: Math 275 Week 11 Problems.pdf
- **M15 (how many converge):** ∫₀^∞ dx/x² diverges (improper at both ends; near 0, p = 2 ≥ 1); ∫₁^∞ (2 + sin x)/x² dx converges by comparison with 3/x²; ∫₀¹ dx/x^{0.9} converges (p = 0.9 < 1); ∫₁^∞ dx/(x + eˣ) converges by comparison with e⁻ˣ. Exactly three converge.
  > Source: Math 275 Week 11 Problems.pdf
- **M6:** I₁ = ∫₁^∞ x/(x² + 1) dx and I₂ = ∫₁^∞ x/(x² + 1)² dx. Substitute u = x² + 1 in both. ∫₁ᴿ x/(x² + 1) dx = ½ ln(R² + 1) − ½ ln 2 → ∞, so I₁ diverges. ∫₁ᴿ x/(x² + 1)² dx = ¼ − 1/(2(R² + 1)) → ¼, so I₂ converges.
  > Source: Math 275 Week 11 Problems.pdf
- **M10:** suppose f is continuous and 0 ≤ f(x) ≤ 1/x² for all x ≥ 1. Then ∫₁^∞ f(x) dx converges, and its value is at most 1. It need not equal 1 (take f = 0). The statement "∫₁^∞ x f(x) dx converges" can fail: for f(x) = 1/x² we get ∫₁^∞ dx/x, which diverges.
  > Source: Math 275 Week 11 Problems.pdf
- **A different bound at each end:** for which real p does ∫₀^∞ (2 + sin x)/(√x(1 + x)ᵖ) dx converge? Split at 1. On (0, 1], the positive continuous function (1 + x)⁻ᵖ is bounded above by max(1, 2⁻ᵖ), and 2 + sin x ≤ 3; comparison with x^{−1/2} gives convergence for every p near zero. For x ≥ 1, write (1 + x)⁻ᵖ = x⁻ᵖ(1 + 1/x)⁻ᵖ. Since 1 ≤ 1 + 1/x ≤ 2 and 1 ≤ 2 + sin x ≤ 3, the integrand lies between min(1, 2⁻ᵖ)x^{−(p+1/2)} and 3 max(1, 2⁻ᵖ)x^{−(p+1/2)}. The upper bound proves convergence if p + ½ > 1; the lower bound proves divergence if p + ½ ≤ 1. Thus the answer is p > ½.
  > Source: MATH275-Week12-Lecture-Notes.pdf

## Common Misconceptions
- **Upper bound by a divergent integral:** gives no conclusion.
  > Source: MATH275-Week12-Lecture-Notes.pdf
- **"Smaller than 1/x, so it converges":** ∫ₑ^∞ dx/(x ln x) diverges although the integrand is smaller than 1/x.
  > Source: Math 275 Week 11 Problems.pdf
- **"The comparison gives the value":** the test does not tell you what value the integral converges to.
  > Source: Math 275 Week 11 Complete Notes.pdf, Math 275 Week 11 Problems.pdf

## Related Topics
- [p-Integrals (The Two Power Tests)](p-integrals.md)
- [Type I Improper Integrals](type-i-improper-integrals.md)
