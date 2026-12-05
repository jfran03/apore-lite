# Applications of Series

## Definition
Once a function has a known power series, the series can be used to (i) evaluate the sum of a numerical series by recognizing it as a known series at a particular x, (ii) read off high-order derivatives at the centre from coefficients, and (iii) evaluate limits by expanding and cancelling lower-order terms.
> Source: Math 275 Week 12 Complete Notes.pdf, MATH275-Week13-Lecture-Notes.pdf, Math 275 Week 12 Problems.pdf

## Key Concepts
- **Recognizing sums:** identify the known series and the x at which it is evaluated; check that x is inside the region where the series equals the function.
  > Source: Math 275 Week 12 Problems.pdf
- **Derivatives from coefficients:** the coefficient of (x − c)ⁿ equals f⁽ⁿ⁾(c)/n!, so f⁽ⁿ⁾(c) = n! × (coefficient). If the power does not appear, that derivative is 0. This avoids differentiating many times.
  > Source: Math 275 Week 12 Problems.pdf, MATH275-Week13-Lecture-Notes.pdf
- **Limits via Maclaurin polynomials:** the denominator tells you how many terms to retain. Use Taylor's theorem in the form eˣ = 1 + x + x²/2 + x³/6 + O(x⁴), where O(xᵏ) denotes a remainder bounded in absolute value by a constant times |x|ᵏ near zero. Lower-order terms cancel, leaving the limit.
  > Source: MATH275-Week13-Lecture-Notes.pdf
- **Comparison with l'Hôpital:** for (cos x − 1 + x²/2)/x⁴, l'Hôpital's rule would need four applications; the series gives the answer at once.
  > Source: Math 275 Week 12 Problems.pdf

## Examples
- **Sums:** Σ 1/n! = e¹ = e. Σ (−1)ⁿπ²ⁿ/(2n)! = cos π = −1. Σ_{n=1}^{∞} 1/(n2ⁿ): ln(1 + x) at x = −1/2 gives Σ(−1)ⁿ⁻¹(−1/2)ⁿ/n = −Σ 1/(n2ⁿ) = ln(1/2), so the sum is ln 2.
  > Source: Math 275 Week 12 Problems.pdf
- **Σ (ln 2)ⁿ/n!:** the Maclaurin series of eˣ (valid for all x) at x = ln 2, so the sum is e^(ln 2) = 2. 1/(1 − ln 2) would be the geometric series Σ(ln 2)ⁿ, without factorials.
  > Source: Math 275 Week 12 Problems.pdf
- **Σ (2/3)ⁿ:** geometric with x = 2/3, |x| < 1, so it converges to 1/(1 − 2/3) = 3. (2 would be the sum if the series started at n = 1.) Also 1 + 1/2 + 1/4 + 1/8 + ··· = 1/(1 − 1/2) = 2.
  > Source: Math 275 Week 12 Problems.pdf
- **f(x) = x³e^(x²):** Σ x²ⁿ⁺³/n!, only odd powers. The x⁹ term (n = 3) is x⁹/6, so f⁽⁹⁾(0)/9! = 1/6 and f⁽⁹⁾(0) = 9!/6 = 60 480. There is no x¹⁰ term, so f⁽¹⁰⁾(0) = 0.
  > Source: Math 275 Week 12 Problems.pdf
- **f(x) = x²e^(−x):** Σ (−1)ⁿxⁿ⁺²/n!. The x⁵ term comes from n = 3 with coefficient −1/3! = −1/6, so f⁽⁵⁾(0) = 5! · (−1/6) = −20. (−1/6 is the coefficient itself, not the derivative.)
  > Source: Math 275 Week 12 Problems.pdf
- **g(x) = 3/[(1 − x)(2 + x)]:** a₄ = 1 + 1/32 = 33/32 = g⁽⁴⁾(0)/4!, so g⁽⁴⁾(0) = 24 · 33/32 = 99/4.
  > Source: MATH275-Week13-Lecture-Notes.pdf
- **F(x) = ∫₀ˣ (1 − cos(t²))/t² dt:** the x⁷ term comes from k = 2 with coefficient −1/(7·4!), which equals F⁽⁷⁾(0)/7!, so F⁽⁷⁾(0) = −7!/(7·4!) = −30.
  > Source: MATH275-Week13-Lecture-Notes.pdf
- **lim_{x→0} (eˣ sin x − x − x²)/x³:** with eˣ = 1 + x + x²/2 + x³/6 + O(x⁴) and sin x = x − x³/6 + O(x⁵), eˣ sin x = x + x² + (1/2 − 1/6)x³ + O(x⁴). The cubic terms come from (x²/2)·x and 1·(−x³/6). Subtracting x + x² and dividing by x³ leaves 1/3 + O(x), so the limit is 1/3.
  > Source: MATH275-Week13-Lecture-Notes.pdf
- **lim (eˣ − 1 − x)/x²** = lim (x²/2 + x³/6 + ···)/x² = 1/2. **lim (sin x − x)/x³** = lim (−x³/6 + x⁵/120 − ···)/x³ = −1/6.
  > Source: Math 275 Week 12 Problems.pdf
- **lim (cos x − 1 + x²/2)/x⁴:** numerator x⁴/24 − x⁶/720 + ···, so the limit is 1/24.
  > Source: Math 275 Week 12 Problems.pdf

## Common Misconceptions
- **Reporting the coefficient as the derivative:** f⁽ⁿ⁾(c) = n! × coefficient.
  > Source: Math 275 Week 12 Problems.pdf
- **Starting index errors in geometric sums:** Σ_{n=0} xⁿ = 1/(1 − x); starting at n = 1 gives a different value.
  > Source: Math 275 Week 12 Problems.pdf

## Related Topics
- [Building New Series from Known Ones](building-series-from-known-series.md)
- [Term-by-Term Differentiation and Integration](term-by-term-differentiation-integration.md)
- [Taylor Polynomials](taylor-polynomials.md)
