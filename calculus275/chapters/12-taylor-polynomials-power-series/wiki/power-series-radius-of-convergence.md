# Power Series and Radius of Convergence

## Definition
An expression of the form Σ_{n=0}^{∞} aₙ(x − c)ⁿ is called a power series centered at x = c. Its radius of convergence is

R = lim_{n→∞} |aₙ|/|aₙ₊₁|,

when this limit exists (we allow R = ∞).
> Source: Math 275 Week 12 Complete Notes.pdf

The lecture notes add the hypothesis: if the coefficients are eventually nonzero and the limit exists, then R = lim |aₙ/aₙ₊₁|.
> Source: MATH275-Week13-Lecture-Notes.pdf

## Key Concepts
- **Motivation:** Taylor polynomials give constants with f(x) ≈ a₀ + a₁(x − c) + ··· + aₙ(x − c)ⁿ. The goal is to let n → ∞ and replace ≈ with =, where "=" means f(x) = lim_{N→∞} Σ_{n=0}^{N} aₙ(x − c)ⁿ. Two questions: (i) for which x does the limit exist? (ii) when does equality with f(x) hold?
  > Source: Math 275 Week 12 Complete Notes.pdf
- **Radius of convergence theorem:** (i) Σ aₙ(x − c)ⁿ converges when |x − c| < R and diverges when |x − c| > R. (ii) If R = 0, the series converges only at x = c. (iii) If R = ∞, the series converges for all x. The lecture notes specify the convergence for |x − c| < R is absolute.
  > Source: Math 275 Week 12 Complete Notes.pdf, MATH275-Week13-Lecture-Notes.pdf
- **Value at the centre:** at x = c the series sums to a₀.
  > Source: MATH275-Week13-Lecture-Notes.pdf
- **Interval of convergence:** for R > 0, the solution of |x − c| < R is (c − R, c + R). In this course this is called the interval of convergence (it is ℝ when R = ∞); the lecture notes call it the open interval of convergence. These are the values of x for which Σ aₙ(x − c)ⁿ makes sense.
  > Source: Math 275 Week 12 Complete Notes.pdf, MATH275-Week13-Lecture-Notes.pdf
- **Rewrite to the form (x − c) first:** if the series is in powers of (kx + b), factor out k to get kⁿ(x + b/k)ⁿ. Then the centre is −b/k and the kⁿ becomes part of aₙ. The radius is the distance in x, so dividing by k changes it.
  > Source: Math 275 Week 12 Complete Notes.pdf, Math 275 Week 12 Problems.pdf
- **Missing powers:** when consecutive powers of (x − c) do not all appear, some consecutive coefficients are zero and the ratio formula cannot be applied directly. Substitute u for the power that does appear (e.g. u = (x − 2)³), find the radius in u, and translate back to x. For sin x, where every other coefficient is 0, the notes instead use the remainder theorem to show R = ∞.
  > Source: MATH275-Week13-Lecture-Notes.pdf, Math 275 Week 12 Complete Notes.pdf
- **Equivalent ratio test view:** |xⁿ⁺¹/3ⁿ⁺¹| / |xⁿ/3ⁿ| = |x|/3, and the series converges when this is less than 1, i.e. |x| < 3, so R = 3. (It is also a geometric series with ratio x/3.)
  > Source: Math 275 Week 12 Problems.pdf

## Examples
- **Σ_{n=1}^{∞} xⁿ/n³** (starts at n = 1, otherwise we divide by zero): aₙ = 1/n³, c = 0, R = lim ((n + 1)/n)³ = 1, IoC (−1, 1).
  > Source: Math 275 Week 12 Complete Notes.pdf
- **Σ (−1)ⁿ(x − 2)ⁿ/3ⁿ:** aₙ = (−1)ⁿ/3ⁿ, c = 2, R = lim 3ⁿ⁺¹/3ⁿ = 3, IoC (−1, 5).
  > Source: Math 275 Week 12 Complete Notes.pdf
- **Σ (3x + 1)ⁿ/6ⁿ:** 3x + 1 is not of the form x − c. Factor out 3: Σ 3ⁿ(x + 1/3)ⁿ/6ⁿ = Σ (x + 1/3)ⁿ/2ⁿ. Now c = −1/3, aₙ = 1/2ⁿ, R = 2, IoC (−7/3, 5/3).
  > Source: Math 275 Week 12 Complete Notes.pdf
- **Σ_{n=1}^{∞} (x − 2)³ⁿ n²/8ⁿ (only every third power):** set u = (x − 2)³, coefficients bₙ = n²/8ⁿ, radius in u is lim 8(n/(n + 1))² = 8. |u| < 8 means |x − 2| < 2, so c = 2, R = 2, open interval (0, 4).
  > Source: MATH275-Week13-Lecture-Notes.pdf
- **Σ xⁿ/n:** aₙ = 1/n, R = lim (n + 1)/n = 1, IoC (−1, 1).
  > Source: Math 275 Week 12 Problems.pdf
- **Σ n xⁿ/2ⁿ:** R = lim (n/2ⁿ)·(2ⁿ⁺¹/(n + 1)) = 2, IoC (−2, 2).
  > Source: Math 275 Week 12 Problems.pdf
- **Σ (x − 3)ⁿ/(n + 1)²:** c = 3, R = lim (n + 2)²/(n + 1)² = 1, IoC (2, 4).
  > Source: Math 275 Week 12 Problems.pdf
- **Σ n! xⁿ:** R = lim n!/(n + 1)! = lim 1/(n + 1) = 0, converges only at x = 0. **Σ xⁿ/n!:** R = ∞. **Σ 5ⁿxⁿ:** R = 1/5.
  > Source: Math 275 Week 12 Problems.pdf
- **Σ (2x − 1)ⁿ/(n3ⁿ):** (2x − 1)ⁿ = 2ⁿ(x − 1/2)ⁿ, so the series is Σ (2/3)ⁿ/n · (x − 1/2)ⁿ with c = 1/2. R = 3/2, IoC (−1, 2).
  > Source: Math 275 Week 12 Problems.pdf
- **Σ (n!)²/(2n)! · xⁿ:** aₙ/aₙ₊₁ = (2n + 2)(2n + 1)/(n + 1)² → 4, so R = 4.
  > Source: Math 275 Week 12 Problems.pdf
- **Σ n(3x − 1)ⁿ/2ⁿ:** ratio test gives (n + 1)/n · |3x − 1|/2 → |3x − 1|/2 < 1, so −1/3 < x < 1. The centre is 1/3 and the radius is 2/3, not 2: divide by the 3.
  > Source: Math 275 Week 12 Problems.pdf
- **Σ_{n=1}^{∞} nⁿxⁿ/n!:** the ratio of consecutive terms tends to e|x|, so R = 1/e. The radius is the reciprocal of the limit of the coefficient ratio aₙ₊₁/aₙ; forgetting this gives e.
  > Source: Math 275 Week 12 Problems.pdf

## Common Misconceptions
- **Not dividing by the coefficient of x:** for Σ n(3x − 1)ⁿ/2ⁿ, using centre 1/3 with radius 2 is wrong; the radius is 2/3.
  > Source: Math 275 Week 12 Problems.pdf
- **Inverting the ratio:** R = lim |aₙ|/|aₙ₊₁|, the reciprocal of lim |aₙ₊₁/aₙ|. For nⁿ/n!, the latter limit is e, so R = 1/e, not e.
  > Source: Math 275 Week 12 Problems.pdf
- **Applying the ratio formula with zero coefficients:** when powers are missing, substitute first.
  > Source: MATH275-Week13-Lecture-Notes.pdf

## Related Topics
- [Endpoints and Bounding the Radius](endpoints-and-bounding-the-radius.md)
- [Taylor and Maclaurin Series](taylor-maclaurin-series.md)
