# Building New Series from Known Ones

## Definition
New power series representations are obtained from the known series (geometric, eᵘ, sin u, cos u) by algebraic manipulation: substituting an expression for u, multiplying by a power of x or a constant, rewriting into the form 1/(1 − u), and splitting into partial fractions. By uniqueness, any such representation is the Taylor series.
> Source: Math 275 Week 12 Complete Notes.pdf, MATH275-Week13-Lecture-Notes.pdf, Math 275 Week 12 Problems.pdf

## Key Concepts
- **Substitution:** replace u in a known series by an expression in x. The new series is valid where the substituted expression satisfies the old condition (e.g. |u| < 1 for the geometric series; all u for eᵘ, sin u, cos u).
  > Source: Math 275 Week 12 Complete Notes.pdf, Math 275 Week 12 Problems.pdf
- **Rewrite to look like 1/(1 − u):** factor the constant term out of the denominator, then identify u.
  > Source: Math 275 Week 12 Complete Notes.pdf
- **Changing the centre:** to expand about c, write the denominator in terms of (x − c), e.g. 5 − x = 3 − (x − 2).
  > Source: Math 275 Week 12 Problems.pdf
- **Partial fractions then add:** a rational function can be split into pieces, each expanded as a geometric series. Each expansion has its own validity condition; the combined series' radius can be confirmed from the combined coefficients.
  > Source: MATH275-Week13-Lecture-Notes.pdf

## Examples
- **1/(1 + x):** evaluate the geometric series at −x: 1/(1 − (−x)) = Σ(−x)ⁿ = Σ(−1)ⁿxⁿ, aₙ = (−1)ⁿ, R = 1.
  > Source: Math 275 Week 12 Complete Notes.pdf
- **1/(4x + 3):** = 1/(3((4/3)x + 1)) = (1/3) · 1/(1 − (−(4/3)x)) = (1/3)Σ(−(4/3)x)ⁿ = Σ (−1)ⁿ4ⁿ/3ⁿ⁺¹ · xⁿ. aₙ = (−1)ⁿ4ⁿ/3ⁿ⁺¹, R = lim (4ⁿ/3ⁿ⁺¹)/(4ⁿ⁺¹/3ⁿ⁺²) = 3/4, IoC (−3/4, 3/4).
  > Source: Math 275 Week 12 Complete Notes.pdf
- **1/(1 − 2x):** Σ(2x)ⁿ = Σ 2ⁿxⁿ, valid for |2x| < 1, R = 1/2.
  > Source: Math 275 Week 12 Problems.pdf
- **e^(−x²):** substitute u = −x² into eᵘ = Σuⁿ/n!: Σ (−1)ⁿx²ⁿ/n!, valid for all x (since eᵘ's series has R = ∞).
  > Source: Math 275 Week 12 Problems.pdf
- **x/(1 + x²):** 1/(1 + x²) = Σ(−x²)ⁿ for x² < 1; multiply by x: Σ (−1)ⁿx²ⁿ⁺¹ on (−1, 1).
  > Source: Math 275 Week 12 Problems.pdf
- **1/(5 − x) at c = 0:** (1/5) · 1/(1 − x/5) = Σ xⁿ/5ⁿ⁺¹; R = 5, IoC (−5, 5). **At c = 2:** 1/(3 − (x − 2)) = Σ (x − 2)ⁿ/3ⁿ⁺¹; R = 3, IoC (−1, 5).
  > Source: Math 275 Week 12 Problems.pdf
- **g(x) = 3/[(1 − x)(2 + x)]:** write g = P/(1 − x) + Q/(2 + x); clearing denominators gives 3 = P(2 + x) + Q(1 − x); x = 1 and x = −2 give P = Q = 1. So g(x) = 1/(1 − x) + (1/2)/(1 − (−x/2)) = Σ (1 + (−1)ⁿ/2ⁿ⁺¹) xⁿ for |x| < 1. The first expansion requires |x| < 1, the second |x| < 2. The combined coefficients tend to 1, so |aₙ/aₙ₊₁| → 1 and R = 1.
  > Source: MATH275-Week13-Lecture-Notes.pdf
- **1 − cos(t²):** put u = t² in the cosine series; the constant term cancels: t⁴/2! − t⁸/4! + t¹²/6! − ···.
  > Source: MATH275-Week13-Lecture-Notes.pdf
- **x³e^(x²):** = Σ x²ⁿ⁺³/n!, which has only odd powers.
  > Source: Math 275 Week 12 Problems.pdf
- **x²e^(−x):** multiply the series for e^(−x) by x²: Σ (−1)ⁿxⁿ⁺²/n!.
  > Source: Math 275 Week 12 Problems.pdf
- **sinh x and cosh x:** sinh x = (eˣ − e^(−x))/2 keeps the odd terms: Σ x²ⁿ⁺¹/(2n + 1)!. cosh x keeps the even terms: Σ x²ⁿ/(2n)!. Both are valid for all x. They are the same series as sin and cos, but without the alternating signs. Differentiating: d/dx x²ⁿ⁺¹/(2n + 1)! = x²ⁿ/(2n)!, so sinh′ = cosh.
  > Source: Math 275 Week 12 Problems.pdf

## Related Topics
- [Taylor and Maclaurin Series](taylor-maclaurin-series.md)
- [Term-by-Term Differentiation and Integration](term-by-term-differentiation-integration.md)
- [Applications of Series](applications-of-series.md)
