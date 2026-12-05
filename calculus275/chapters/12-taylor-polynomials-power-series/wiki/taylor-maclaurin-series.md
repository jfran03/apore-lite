# Taylor and Maclaurin Series

## Definition
If f is infinitely differentiable at c, its Taylor series centered at c is

Σ_{n=0}^{∞} f⁽ⁿ⁾(c)/n! · (x − c)ⁿ.

When c = 0, the Taylor series is called the Maclaurin series.
> Source: Math 275 Week 12 Complete Notes.pdf

Its partial sum through degree n is Pn(x).
> Source: MATH275-Week13-Lecture-Notes.pdf

## Key Concepts
- **Where the coefficients come from:** suppose f(x) = Σ aₙ(x − c)ⁿ has radius of convergence R > 0. Then f is infinitely differentiable on the interval of convergence and can be differentiated term by term: f(c) = a₀; f′(x) = a₁ + 2a₂(x − c) + 3a₃(x − c)² + ···, so f′(c) = a₁; f″(x) = 2a₂ + 6a₃(x − c) + ···, so f″(c) = 2a₂; f‴(c) = 6a₃ = 3!a₃, f⁽⁴⁾(c) = 24a₄ = 4!a₄, ... This gives aₙ = f⁽ⁿ⁾(c)/n!, the Taylor coefficients.
  > Source: Math 275 Week 12 Complete Notes.pdf
- **Uniqueness:** if we can find any series representation f(x) = Σ aₙ(x − c)ⁿ, it must be the Taylor series: aₙ = f⁽ⁿ⁾(c)/n!.
  > Source: Math 275 Week 12 Complete Notes.pdf
- **When the series equals f:** for the functions in this course (eˣ, sin x, cos x, 1/(1 − x), ln(1 + x), ...), the Taylor series equals f(x) on the interval of convergence, but it may not hold on the entire domain of f. In general, equality holds exactly where the Taylor remainder tends to 0 as n → ∞. At a fixed x, the series sums to f(x) exactly when f(x) − Pn(x) → 0.
  > Source: Math 275 Week 12 Complete Notes.pdf, MATH275-Week13-Lecture-Notes.pdf
- **eˣ equals its Maclaurin series for every real x (remainder proof):** f⁽ⁿ⁺¹⁾(t) = eᵗ, and between 0 and x, eᵗ ≤ e^|x|. So |eˣ − Pn(x)| ≤ Bn = e^|x| |x|ⁿ⁺¹/(n + 1)!, with Bn+1 = Bn |x|/(n + 2). For fixed x, once n + 2 ≥ 2|x|, each new bound is at most half the preceding one, so Bn → 0.
  > Source: MATH275-Week13-Lecture-Notes.pdf
- **Geometric identity proof:** (1 − u) Σ_{n=0}^{N} uⁿ = 1 − u^(N+1); letting N → ∞ gives 1/(1 − u) = Σ uⁿ for |u| < 1.
  > Source: MATH275-Week13-Lecture-Notes.pdf
- **sin and cos:** their coefficients follow from their four-derivative cycles at 0; both remainders are bounded by |u|ⁿ⁺¹/(n + 1)!.
  > Source: MATH275-Week13-Lecture-Notes.pdf

## Standard Series (summary)
| Function | Series | Validity |
|---|---|---|
| 1/(1 − x) | Σ_{n=0}^{∞} xⁿ | R = 1, (−1, 1) |
| eˣ | Σ_{n=0}^{∞} xⁿ/n! | R = ∞, all x |
| sin x | Σ_{n=0}^{∞} (−1)ⁿx²ⁿ⁺¹/(2n + 1)! | R = ∞, all x |
| cos x | Σ_{n=0}^{∞} (−1)ⁿx²ⁿ/(2n)! | all x |
| ln(1 + x) | Σ_{n=1}^{∞} (−1)ⁿ⁻¹xⁿ/n | R = 1 |
> Source: Math 275 Week 12 Complete Notes.pdf, MATH275-Week13-Lecture-Notes.pdf

## Examples
- **Geometric series 1/(1 − x) at c = 0:** f′(x) = 1/(1 − x)², f″(x) = 2/(1 − x)³, f‴(x) = 3!/(1 − x)⁴, ..., f⁽ⁿ⁾(0) = n!, so aₙ = 1 and R = lim 1/1 = 1. So 1/(1 − x) = Σ xⁿ on (−1, 1) (the geometric summation formula). E.g. 1 + 1/3 + 1/9 + 1/27 + ··· = 1/(1 − 1/3) = 3/2.
  > Source: Math 275 Week 12 Complete Notes.pdf
- **eˣ:** f⁽ⁿ⁾(0) = 1, aₙ = 1/n!, R = lim (n + 1)!/n! = lim (n + 1) = ∞, so eˣ = Σ xⁿ/n! for all x.
  > Source: Math 275 Week 12 Complete Notes.pdf
- **sin x:** g(0) = 0, g′(0) = 1, g″(0) = 0, g‴(0) = −1, repeating every 4. So sin x = x − x³/3! + x⁵/5! − x⁷/7! + ··· = Σ (−1)ⁿx²ⁿ⁺¹/(2n + 1)!. R = ∞. The ratio formula can't be applied directly since every other coefficient is 0; instead the remainder theorem with |g⁽ⁿ⁺¹⁾(s)| ≤ 1 gives |sin x − Pn(x)| ≤ |x|ⁿ⁺¹/(n + 1)! → 0 for every x.
  > Source: Math 275 Week 12 Complete Notes.pdf
- **√x at c = 1:** a₂ = f″(1)/2! = (−1/4)/2 = −1/8.
  > Source: Math 275 Week 12 Problems.pdf

## Common Misconceptions
- **Assuming the Taylor series equals f on the whole domain of f:** for course functions it equals f on the interval of convergence, but it may not hold on the entire domain of f.
  > Source: Math 275 Week 12 Complete Notes.pdf

## Related Topics
- [Taylor Polynomials](taylor-polynomials.md)
- [Taylor's Remainder Theorem](taylor-remainder-theorem.md)
- [Building New Series from Known Ones](building-series-from-known-series.md)
- [Term-by-Term Differentiation and Integration](term-by-term-differentiation-integration.md)
