# Taylor Polynomials

## Definition
Suppose f is n times differentiable at x = c. The Taylor polynomial of degree n centered at x = c is

Pn(x) = f(c) + f′(c)(x − c) + f″(c)/2! (x − c)² + ··· + f⁽ⁿ⁾(c)/n! (x − c)ⁿ = Σ_{j=0}^{n} f⁽ʲ⁾(c)/j! (x − c)ʲ,

with the conventions f⁽⁰⁾(c) = f(c), 0! = 1! = 1 and n! = n(n − 1)(n − 2)···2·1.
> Source: Math 275 Week 12 Complete Notes.pdf, MATH275-Week13-Lecture-Notes.pdf

When c = 0, Pn(x) is also called a Maclaurin polynomial.
> Source: Math 275 Week 12 Complete Notes.pdf, MATH275-Week13-Lecture-Notes.pdf

## Key Concepts
- **Matching derivatives at the centre:** Pn(x) is the unique polynomial of degree at most n with the same value and the same first n derivatives at x = c as f: f(c) = Pn(c) (both contain (c, f(c))), f′(c) = Pn′(c) (same rate of change), f″(c) = Pn″(c) (same concavity), ..., f⁽ⁿ⁾(c) = Pn⁽ⁿ⁾(c) (same higher analogues of curvature).
  > Source: Math 275 Week 12 Complete Notes.pdf, MATH275-Week13-Lecture-Notes.pdf
- **Why the coefficient is f⁽ʲ⁾(c)/j!:** The tangent line L(x) = f(c) + f′(c)(x − c) matches value and slope at c. To also match the second derivative, write Q(x) = L(x) + a₂(x − c)². The added term and its first derivative vanish at c, so Q(c) = f(c) and Q′(c) = f′(c); Q″(c) = 2a₂, so choosing a₂ = f″(c)/2 gives Q″(c) = f″(c). In general, for Pn(x) = a₀ + a₁(x − c) + ··· + aₙ(x − c)ⁿ, differentiate j times and set x = c: lower powers have disappeared, every higher power still contains a factor of x − c, so only aⱼ(x − c)ʲ contributes, giving Pn⁽ʲ⁾(c) = j! aⱼ. Matching f⁽ʲ⁾(c) forces aⱼ = f⁽ʲ⁾(c)/j!.
  > Source: MATH275-Week13-Lecture-Notes.pdf
- **Low-degree names:** P1 is the linear approximation to f at x = c (Week 3). P2 and P3 are called the quadratic and cubic approximations for f at c.
  > Source: Math 275 Week 12 Complete Notes.pdf
- **Reading derivatives off a Taylor polynomial:** the coefficient of (x − c)ⁿ is f⁽ⁿ⁾(c)/n!, not f⁽ⁿ⁾(c). If the third degree Maclaurin polynomial is P3(x) = 2 − x + 4x² − 6x³, then f‴(0)/6 = −6, so f‴(0) = −36.
  > Source: Math 275 Week 12 Problems.pdf
- **Pn need not have degree exactly n:** for sin x, the x⁴ coefficient is sin(0)/4! = 0, so P3(x) = P4(x) = x − x³/6.
  > Source: Math 275 Week 12 Problems.pdf

## Examples
- **eˣ at c = 0:** every derivative of eˣ is eˣ, so f⁽ʲ⁾(0) = 1 for all j. P1 = 1 + x, P2 = 1 + x + x²/2, P3 = 1 + x + x²/2 + x³/6, P4 = 1 + x + x²/2 + x³/6 + x⁴/24 (6 = 3!, 24 = 4!). In general Pn(x) = 1 + x + x²/2! + ··· + xⁿ/n!. Each one hugs eˣ over a wider range. Using P3, e^0.1 ≈ 1.105167.
  > Source: Math 275 Week 12 Complete Notes.pdf, Math 275 Week 12 Problems.pdf
- **ln(1 − x) at c = 0:** f(0) = 0, f′(x) = −1/(1 − x), f″(x) = −1/(1 − x)², f‴(x) = −2/(1 − x)³, f⁽⁴⁾(x) = −6/(1 − x)⁴, ..., f⁽ⁿ⁾(x) = −(n − 1)!/(1 − x)ⁿ, so f⁽ⁿ⁾(0) = −(n − 1)!. Using (n − 1)!/n! = 1/n, Pn(x) = −x − x²/2 − x³/3 − ··· − xⁿ/n = Σ_{j=1}^{n} −xʲ/j.
  > Source: Math 275 Week 12 Complete Notes.pdf
- **Cube root near a perfect cube:** for f(x) = ∛x at c = 8, f′(x) = (1/3)x^(−2/3), f″(x) = −(2/9)x^(−5/3). Since 8^(1/3) = 2, 8^(2/3) = 4, 8^(5/3) = 32: f(8) = 2, f′(8) = 1/12, f″(8) = −1/144. Dividing by 2! gives P2(x) = 2 + (x − 8)/12 − (x − 8)²/288. Then P2(8.24) = 2 + 0.0200 − 0.0002 = 2.0198. Since f‴(t) = (10/27)t^(−8/3) > 0 on [8, 8.24], the remainder f‴(s)(0.24)³/3! is positive, so the estimate is below the true cube root.
  > Source: MATH275-Week13-Lecture-Notes.pdf
- **cos x at c = 0:** derivatives at 0 are 1, 0, −1, 0, 1, so P4 = 1 − x²/2 + x⁴/24.
  > Source: Math 275 Week 12 Problems.pdf
- **ln x at c = 1:** f(1) = 0, f′(1) = 1, f″(1) = −1, f‴(1) = 2, so P3 = (x − 1) − (x − 1)²/2 + (x − 1)³/3.
  > Source: Math 275 Week 12 Problems.pdf
- **√x at c = 4:** f(4) = 2, f′(4) = 1/4, f″(4) = −(1/4)·4^(−3/2) = −1/32, so P2 = 2 + (x − 4)/4 − (x − 4)²/64, and √4.2 ≈ 2 + 0.05 − 0.000625 = 2.049375.
  > Source: Math 275 Week 12 Problems.pdf
- **1/x at c = 1:** f⁽ⁿ⁾(x) = (−1)ⁿ n! x^(−n−1), so f⁽ⁿ⁾(1)/n! = (−1)ⁿ. P3 = 1 − (x − 1) + (x − 1)² − (x − 1)³, and in general Pn = Σ_{k=0}^{n} (−1)ᵏ(x − 1)ᵏ.
  > Source: Math 275 Week 12 Problems.pdf
- **sin x at c = π/6:** sin(π/6) = 1/2, cos(π/6) = √3/2, so P3 = 1/2 + (√3/2)(x − π/6) − (1/4)(x − π/6)² − (√3/12)(x − π/6)³.
  > Source: Math 275 Week 12 Problems.pdf
- **e²ˣ at c = 0:** f(0) = 1, f′(0) = 2, f″(0) = 4, so P2 = 1 + 2x + 2x². (Equivalently substitute u = 2x into 1 + u + u²/2.)
  > Source: Math 275 Week 12 Problems.pdf
- **Local behaviour from P3:** if P3(x) = 5 − 4(x − 2)³ at c = 2, then f(2) = 5, f′(2) = 0, f″(2) = 0 and f‴(2) = 3!·(−4) = −24. So x = 2 is a critical point, the second derivative test is inconclusive, and near x = 2 the function behaves like 5 − 4(x − 2)³, decreasing through x = 2. The critical point is neither a maximum nor a minimum; it is an inflection point with a horizontal tangent.
  > Source: Math 275 Week 12 Problems.pdf

## Common Misconceptions
- **Forgetting to divide by n!:** for e²ˣ, writing P2 = 1 + 2x + 4x² forgets to divide f″(0) = 4 by 2!. Similarly, the coefficient of x³ is f‴(0)/3!, not f‴(0): "the coefficient is not the derivative."
  > Source: Math 275 Week 12 Problems.pdf
- **Confusing coefficients:** for √x at c = 1, a₂ = f″(1)/2! = (−1/4)/2 = −1/8; −1/4 is f″(1) without the factorial, and 1/2 is a₁.
  > Source: Math 275 Week 12 Problems.pdf

## Related Topics
- [Taylor's Remainder Theorem](taylor-remainder-theorem.md)
- [Taylor and Maclaurin Series](taylor-maclaurin-series.md)
