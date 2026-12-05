# Term-by-Term Differentiation and Integration

## Definition
A power series can be differentiated or integrated term by term inside its open interval of convergence. For integration from 0 to x of a Maclaurin series, the antiderivative is fixed by its value at 0.
> Source: MATH275-Week13-Lecture-Notes.pdf

If f(x) = Σ aₙ(x − c)ⁿ has radius of convergence R > 0, then f is infinitely differentiable on the interval of convergence and can be differentiated term by term.
> Source: Math 275 Week 12 Complete Notes.pdf

## Key Concepts
- **Validity:** term-by-term integration is valid in the IoC (e.g. −1 < x < 1 for the geometric series).
  > Source: Math 275 Week 12 Complete Notes.pdf
- **Fixing the constant:** after integrating term by term, a constant C appears; evaluate both sides at the centre (e.g. x = 0) to find it.
  > Source: Math 275 Week 12 Complete Notes.pdf, Math 275 Week 12 Problems.pdf
- **Re-indexing:** after integrating Σ(−1)ⁿxⁿ⁺¹/(n + 1), shift the index to write Σ_{n=1}^{∞}(−1)ⁿ⁻¹xⁿ/n.
  > Source: Math 275 Week 12 Complete Notes.pdf
- **Removable singularities:** an integrand like (1 − cos(t²))/t² can be handled by dividing its series by t²; the resulting power series converges for every real t and its value at t = 0 gives the continuous extension, so term-by-term integration from 0 is allowed.
  > Source: MATH275-Week13-Lecture-Notes.pdf
- **Non-elementary antiderivatives:** e^(−x²) has no elementary antiderivative, but its series can be integrated term by term.
  > Source: Math 275 Week 12 Problems.pdf

## Examples
- **ln(1 + x):** ln(1 + x) = ∫ dx/(1 + x) = ∫ Σ(−1)ⁿxⁿ dx = Σ(−1)ⁿxⁿ⁺¹/(n + 1) + C. Setting x = 0 gives C = ln 1 = 0. Re-indexing: ln(1 + x) = Σ_{n=1}^{∞} (−1)ⁿ⁻¹xⁿ/n, c = 0, R = 1.
  > Source: Math 275 Week 12 Complete Notes.pdf
- **tan⁻¹x:** tan⁻¹x = ∫ Σ(−1)ⁿx²ⁿ dx = Σ (−1)ⁿx²ⁿ⁺¹/(2n + 1) + C, and C = tan⁻¹0 = 0. Valid on (−1, 1).
  > Source: Math 275 Week 12 Problems.pdf
- **cos x from sin x:** d/dx (x − x³/3! + x⁵/5! − ···) = 1 − x²/2! + x⁴/4! − ··· = Σ (−1)ⁿx²ⁿ/(2n)!. Check with aₙ = f⁽ⁿ⁾(0)/n!: cos 0 = 1, −cos 0/2! = −1/2, cos 0/4! = 1/24, which matches.
  > Source: Math 275 Week 12 Problems.pdf
- **Σ nxⁿ⁻¹ = 1/(1 − x)² for |x| < 1:** differentiate Σxⁿ = 1/(1 − x) term by term. Then Σ n/2ⁿ = (1/2)Σ n(1/2)ⁿ⁻¹ = (1/2) · 1/(1/2)² = 2.
  > Source: Math 275 Week 12 Problems.pdf
- **Σ nxⁿ = x/(1 − x)² for |x| < 1:** from differentiating the geometric series and multiplying by x. At x = 1/3 (inside the IoC): Σ n/3ⁿ = (1/3)/(2/3)² = 3/4.
  > Source: Math 275 Week 12 Problems.pdf
- **F(x) = ∫₀ˣ (1 − cos(t²))/t² dt:** (1 − cos(t²))/t² = Σ_{k=1}^{∞} (−1)ᵏ⁺¹t⁴ᵏ⁻²/(2k)! = t²/2! − t⁶/4! + ··· (t ≠ 0). Since ∫₀ˣ t⁴ᵏ⁻² dt = x⁴ᵏ⁻¹/(4k − 1), F(x) = Σ_{k=1}^{∞} (−1)ᵏ⁺¹x⁴ᵏ⁻¹/((4k − 1)(2k)!) = x³/(3·2!) − x⁷/(7·4!) + x¹¹/(11·6!) − ···.
  > Source: MATH275-Week13-Lecture-Notes.pdf
- **∫₀¹ e^(−x²) dx:** = Σ (−1)ⁿ/((2n + 1)n!). Five terms: 1 − 1/3 + 1/10 − 1/42 + 1/216 ≈ 0.7475 (true value 0.74682...).
  > Source: Math 275 Week 12 Problems.pdf

## Common Misconceptions
- **Forgetting the factor x:** Σ nxⁿ = x/(1 − x)²; using 1/(1 − x)² at x = 1/3 gives 9/4 instead of 3/4.
  > Source: Math 275 Week 12 Problems.pdf

## Related Topics
- [Building New Series from Known Ones](building-series-from-known-series.md)
- [Applications of Series](applications-of-series.md)
- [Taylor and Maclaurin Series](taylor-maclaurin-series.md)
