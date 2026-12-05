# Question Bank

> Generated from `wiki/` during the compile step. Extended on wrong-answer targeting and graduation.
> Do not edit manually — all changes are made by Claude during compile and session flows.

---

<!-- Question format (do not delete this comment):

## Q{NNN}
**Status:** active | retired
**Type:** mcq | short-answer | conceptual | true-false
**Difficulty:** introductory | intermediate | advanced
**Topic:** {topic-slug}
**Focus Area:** {specific concept or sub-topic}
**Question:** {question text}
**Answer:** {model answer — sourced from wiki only}

-->

## Q001
**Status:** active
**Type:** short-answer
**Difficulty:** introductory
**Topic:** taylor-polynomials
**Focus Area:** definition of Pn and its hypothesis
**Question:** State the definition of the Taylor polynomial of degree n of f centred at x = c, including the hypothesis on f and the conventions used. What is it called when c = 0?
**Answer:** If f is n times differentiable at c, Pn(x) = Σ_{j=0}^{n} f⁽ʲ⁾(c)/j! (x − c)ʲ = f(c) + f′(c)(x − c) + f″(c)/2!(x − c)² + ··· + f⁽ⁿ⁾(c)/n!(x − c)ⁿ, with f⁽⁰⁾(c) = f(c) and 0! = 1! = 1. When c = 0 it is a Maclaurin polynomial. See `taylor-polynomials.md`.

## Q002
**Status:** active
**Type:** conceptual
**Difficulty:** intermediate
**Topic:** taylor-polynomials
**Focus Area:** why the coefficient is f⁽ʲ⁾(c)/j!
**Question:** Explain why, in Pn(x) = a₀ + a₁(x − c) + ··· + aₙ(x − c)ⁿ, matching f⁽ʲ⁾(c) forces aⱼ = f⁽ʲ⁾(c)/j!.
**Answer:** Differentiate Pn j times and set x = c. Powers lower than j have been differentiated away, and every higher power still contains a factor of (x − c), so it vanishes at c. Only aⱼ(x − c)ʲ contributes, giving Pn⁽ʲ⁾(c) = j! aⱼ. Setting this equal to f⁽ʲ⁾(c) gives aⱼ = f⁽ʲ⁾(c)/j!. See `taylor-polynomials.md`.

## Q003
**Status:** active
**Type:** short-answer
**Difficulty:** introductory
**Topic:** taylor-polynomials
**Focus Area:** computing a Taylor polynomial at a non-zero centre
**Question:** Find the Taylor polynomial P3(x) of f(x) = ln x centred at c = 1.
**Answer:** f(1) = 0, f′(1) = 1, f″(1) = −1, f‴(1) = 2, so P3 = (x − 1) − (x − 1)²/2 + (x − 1)³/3 (since 2/3! = 1/3). See `taylor-polynomials.md`.

## Q004
**Status:** active
**Type:** mcq
**Difficulty:** introductory
**Topic:** taylor-polynomials
**Focus Area:** dividing by n!
**Question:** The Maclaurin polynomial P2(x) of f(x) = e²ˣ is: (a) 1 + 2x + 4x² (b) 1 + 2x + 2x² (c) 1 + x + x²/2 (d) 1 + 2x + x² (e) 2 + 2x + 2x²
**Answer:** (b). f(0) = 1, f′(0) = 2, f″(0) = 4, and the x² coefficient is 4/2! = 2. (a) forgets to divide by 2!; (c) is P2 for eˣ. See `taylor-polynomials.md`.

## Q005
**Status:** active
**Type:** mcq
**Difficulty:** intermediate
**Topic:** taylor-polynomials
**Focus Area:** reading derivatives from coefficients
**Question:** The third degree Maclaurin polynomial of f is P3(x) = 2 − x + 4x² − 6x³. What is f‴(0)? (a) −36 (b) −18 (c) −6 (d) −1 (e) 6
**Answer:** (a). The x³ coefficient is f‴(0)/3!, so f‴(0)/6 = −6 and f‴(0) = −36. (c) confuses the coefficient with the derivative. See `taylor-polynomials.md`.

## Q006
**Status:** active
**Type:** short-answer
**Difficulty:** intermediate
**Topic:** taylor-polynomials
**Focus Area:** quadratic approximation and direction of error
**Question:** Find the quadratic Taylor polynomial of f(x) = ∛x at c = 8, use it to estimate ∛8.24, and decide whether the estimate is above or below the true value. Justify the direction.
**Answer:** f(8) = 2, f′(8) = 1/12, f″(8) = −1/144, so P2(x) = 2 + (x − 8)/12 − (x − 8)²/288 and P2(8.24) = 2 + 0.0200 − 0.0002 = 2.0198. Since f‴(t) = (10/27)t^(−8/3) > 0 on [8, 8.24], the remainder f‴(s)(0.24)³/3! (8 < s < 8.24) is positive, so the estimate is below the true value. See `taylor-polynomials.md`, `taylor-remainder-theorem.md`.

## Q007
**Status:** active
**Type:** mcq
**Difficulty:** advanced
**Topic:** taylor-polynomials
**Focus Area:** local behaviour from the Taylor polynomial
**Question:** f has third degree Taylor polynomial at c = 2 given by P3(x) = 5 − 4(x − 2)³. Which is true? (a) f has a local max at 2 (b) f has a local min at 2 (c) f‴(2) = −4 (d) f has a critical point at 2 that is neither a local max nor min (e) f″(2) = −4
**Answer:** (d). From aₙ = f⁽ⁿ⁾(2)/n!: f(2) = 5, f′(2) = 0, f″(2) = 0, f‴(2) = 3!·(−4) = −24. So 2 is a critical point, the second derivative test is inconclusive, and near 2 f behaves like 5 − 4(x − 2)³, decreasing through x = 2: an inflection point with horizontal tangent. See `taylor-polynomials.md`.

## Q008
**Status:** active
**Type:** true-false
**Difficulty:** intermediate
**Topic:** taylor-polynomials
**Focus Area:** degree of Pn
**Question:** True or false: for f(x) = sin x at c = 0, P4(x) has degree exactly 4.
**Answer:** False. The x⁴ coefficient is sin(0)/4! = 0, so P3(x) = P4(x) = x − x³/6. Pn has degree at most n. See `taylor-polynomials.md`.

## Q009
**Status:** active
**Type:** short-answer
**Difficulty:** introductory
**Topic:** taylor-remainder-theorem
**Focus Area:** statement and hypotheses
**Question:** State Taylor's remainder theorem, including the hypothesis on f, where s lies, and the resulting error bound in terms of M.
**Answer:** If f is n + 1 times differentiable on an open interval I containing c, then for each x in I there is some s between c and x with f(x) = Pn(x) + f⁽ⁿ⁺¹⁾(s)/(n + 1)! · (x − c)ⁿ⁺¹. If |f⁽ⁿ⁺¹⁾(s)| ≤ M for all s between c and x, then |f(x) − Pn(x)| ≤ M/(n + 1)! · |x − c|ⁿ⁺¹. See `taylor-remainder-theorem.md`.

## Q010
**Status:** active
**Type:** conceptual
**Difficulty:** introductory
**Topic:** taylor-remainder-theorem
**Focus Area:** strategy for bounding the error
**Question:** To bound |f(x) − Pn(x)| on an interval, do you need to compute Pn(x)? What two quantities must you bound?
**Answer:** No; only the remainder is needed. Bound M ≥ |f⁽ⁿ⁺¹⁾(s)| over all possible s (often with the closed interval method) and bound |x − c| (by some d), giving |Rn(x)| ≤ M dⁿ⁺¹/(n + 1)!. See `taylor-remainder-theorem.md`.

## Q011
**Status:** active
**Type:** short-answer
**Difficulty:** advanced
**Topic:** taylor-remainder-theorem
**Focus Area:** closed interval method for M
**Question:** Find an upper bound for |f(x) − P2(x)| for all x ∈ [−1, 1], where f(x) = tan⁻¹x and c = 0.
**Answer:** |f − P2| = |f‴(s)|/3! · |x|³ with −1 ≤ s ≤ 1 and |x|³ ≤ 1. f‴(x) = (6x² − 2)/(1 + x²)³; f⁽⁴⁾(x) = −24x(x² − 1)/(1 + x²)⁴ = 0 at 0, ±1. f‴(±1) = 1/2, f‴(0) = −2, so |f‴(s)| ≤ 2 and the error is ≤ 2/3! = 1/3. See `taylor-remainder-theorem.md`.

## Q012
**Status:** active
**Type:** short-answer
**Difficulty:** advanced
**Topic:** taylor-remainder-theorem
**Focus Area:** monotonicity argument for M
**Question:** Determine an upper bound for the error in approximating f(x) = xe^(x−1) by P3(x) centred at c = 1 on [0, 2].
**Answer:** f⁽⁴⁾(x) = 4e^(x−1) + xe^(x−1). For s ∈ [0, 2], f⁽⁵⁾ = 5e^(x−1) + xe^(x−1) > 0, so f⁽⁴⁾ is increasing and positive, max f⁽⁴⁾(2) = 6e. |x − 1| ≤ 1. Error ≤ 6e/4! = e/4 ≈ 0.68. See `taylor-remainder-theorem.md`.

## Q013
**Status:** active
**Type:** short-answer
**Difficulty:** intermediate
**Topic:** taylor-remainder-theorem
**Focus Area:** how many terms are needed
**Question:** Find the least n for which the remainder theorem guarantees |cos x − Pn(x)| ≤ 1/1000 for all x ∈ [0, 2π], with c = π.
**Answer:** s ∈ [0, 2π], |x − π| ≤ π, and every derivative is ±sin or ±cos, so |f⁽ⁿ⁺¹⁾(s)| ≤ 1. Hence the error ≤ π^(n+1)/(n + 1)!. This is ≈ 0.0019 at n = 11 and ≈ 0.00047 at n = 12, so n = 12. See `taylor-remainder-theorem.md`.

## Q014
**Status:** active
**Type:** short-answer
**Difficulty:** intermediate
**Topic:** taylor-remainder-theorem
**Focus Area:** least n with an exponential
**Question:** On 0 ≤ x ≤ 1/6, find the least n for which the uniform Taylor remainder bound for the Maclaurin polynomial of e^(−3x) is less than 10⁻⁴.
**Answer:** |f⁽ⁿ⁺¹⁾(s)| = 3ⁿ⁺¹e^(−3s) ≤ 3ⁿ⁺¹ (equality at s = 0), so |Rn| ≤ Bn = 3ⁿ⁺¹(1/6)ⁿ⁺¹/(n + 1)! = 1/(2ⁿ⁺¹(n + 1)!). B4 = 1/3840 > 10⁻⁴, B5 = 1/46080 < 10⁻⁴, so n = 5. See `taylor-remainder-theorem.md`.

## Q015
**Status:** active
**Type:** mcq
**Difficulty:** intermediate
**Topic:** taylor-remainder-theorem
**Focus Area:** using the (n+1)st derivative
**Question:** Let f(x) = e²ˣ and P2 its degree 2 Maclaurin polynomial. On [−1, 1], the remainder theorem gives which bound on |f(x) − P2(x)|? (a) 4e²/3 (b) 8e² (c) e²/6 (d) 4e/3 (e) 2e²
**Answer:** (a). Use f‴(x) = 8e²ˣ, largest at x = 1: M = 8e². |x|³ ≤ 1. Bound: 8e²/3! = 4e²/3. See `taylor-remainder-theorem.md`.

## Q016
**Status:** active
**Type:** conceptual
**Difficulty:** advanced
**Topic:** taylor-remainder-theorem
**Focus Area:** choosing n when Pn = Pn+1
**Question:** For sin x, P3 = P4 = x − x³/6. Bound the error in sin(0.2) ≈ 0.2 − (0.2)³/6 using n = 3 and using n = 4. Which is better, and why are both legitimate?
**Answer:** n = 3: |f⁽⁴⁾| = |sin s| ≤ 1, error ≤ (0.2)⁴/24 ≈ 6.7 × 10⁻⁵. n = 4: |f⁽⁵⁾| = |cos s| ≤ 1, error ≤ (0.2)⁵/120 ≈ 2.7 × 10⁻⁶, which is better. Both are legitimate because the same polynomial is both P3 and P4, so the theorem may be applied with either n. See `taylor-remainder-theorem.md`.

## Q017
**Status:** active
**Type:** short-answer
**Difficulty:** intermediate
**Topic:** taylor-remainder-theorem
**Focus Area:** a global inequality
**Question:** Use the remainder theorem with n = 2 to show |sin x − x| ≤ |x|³/6 for all x. For which x does this guarantee |sin x − x| < 0.001?
**Answer:** For sin x, P2(x) = x and |f‴(s)| = |cos s| ≤ 1, so |sin x − x| ≤ |x|³/3!. Need |x|³/6 < 0.001, i.e. |x| < ∛0.006 ≈ 0.182. See `taylor-remainder-theorem.md`.

## Q018
**Status:** active
**Type:** short-answer
**Difficulty:** introductory
**Topic:** power-series-radius-of-convergence
**Focus Area:** radius theorem
**Question:** State what the radius of convergence R tells you about Σ aₙ(x − c)ⁿ, including the cases R = 0 and R = ∞. What does it say at |x − c| = R?
**Answer:** The series converges (absolutely) when |x − c| < R and diverges when |x − c| > R. If R = 0 it converges only at x = c; if R = ∞ it converges for all x. At |x − c| = R the theorem says nothing; endpoints must be checked separately. See `power-series-radius-of-convergence.md`, `endpoints-and-bounding-the-radius.md`.

## Q019
**Status:** active
**Type:** short-answer
**Difficulty:** introductory
**Topic:** power-series-radius-of-convergence
**Focus Area:** computing R with the ratio formula
**Question:** Find the radius and interval of convergence of Σ (−1)ⁿ(x − 2)ⁿ/3ⁿ.
**Answer:** c = 2, aₙ = (−1)ⁿ/3ⁿ, R = lim |aₙ|/|aₙ₊₁| = lim 3ⁿ⁺¹/3ⁿ = 3. IoC (−1, 5). See `power-series-radius-of-convergence.md`.

## Q020
**Status:** active
**Type:** short-answer
**Difficulty:** intermediate
**Topic:** power-series-radius-of-convergence
**Focus Area:** series in powers of (kx + b)
**Question:** Find the radius and interval of convergence of Σ (3x + 1)ⁿ/6ⁿ.
**Answer:** Factor out 3: Σ 3ⁿ(x + 1/3)ⁿ/6ⁿ = Σ (x + 1/3)ⁿ/2ⁿ. So c = −1/3, aₙ = 1/2ⁿ, R = 2, IoC (−7/3, 5/3). See `power-series-radius-of-convergence.md`.

## Q021
**Status:** active
**Type:** mcq
**Difficulty:** intermediate
**Topic:** power-series-radius-of-convergence
**Focus Area:** reciprocal of the coefficient ratio
**Question:** The radius of convergence of Σ_{n=1}^{∞} nⁿxⁿ/n! is: (a) 0 (b) 1 (c) e (d) ∞ (e) 1/e
**Answer:** (e). The ratio of consecutive terms tends to e|x| (since (1 + 1/n)ⁿ → e), so the series converges when e|x| < 1: R = 1/e. R is the reciprocal of lim aₙ₊₁/aₙ; forgetting this gives (c). See `power-series-radius-of-convergence.md`.

## Q022
**Status:** active
**Type:** short-answer
**Difficulty:** advanced
**Topic:** power-series-radius-of-convergence
**Focus Area:** missing powers
**Question:** Find the centre, radius and open interval of convergence of Σ_{n=1}^{∞} n²(x − 2)³ⁿ/8ⁿ. Why can't you apply R = lim |aₙ/aₙ₊₁| directly in the variable (x − 2)?
**Answer:** Consecutive powers of (x − 2) do not all appear, so some consecutive coefficients are zero. Set u = (x − 2)³: coefficients bₙ = n²/8ⁿ, radius in u = lim 8(n/(n + 1))² = 8. |u| < 8 means |x − 2| < 2: c = 2, R = 2, open interval (0, 4). See `power-series-radius-of-convergence.md`.

## Q023
**Status:** active
**Type:** true-false
**Difficulty:** introductory
**Topic:** power-series-radius-of-convergence
**Focus Area:** R = 0
**Question:** True or false: Σ n! xⁿ converges only at x = 0.
**Answer:** True. R = lim n!/(n + 1)! = lim 1/(n + 1) = 0, so it converges only at the centre x = 0. See `power-series-radius-of-convergence.md`.

## Q024
**Status:** active
**Type:** short-answer
**Difficulty:** advanced
**Topic:** endpoints-and-bounding-the-radius
**Focus Area:** checking endpoints
**Question:** For Σ_{n=1}^{∞} (2x + 2)ⁿ/(6ⁿ n(n + 1)), find the centre, radius, open interval, and the full set of convergence.
**Answer:** (2x + 2)ⁿ/6ⁿ = (x + 1)ⁿ/3ⁿ, so c = −1, aₙ = 1/[3ⁿn(n + 1)], aₙ/aₙ₊₁ = 3(n + 2)/n → 3. R = 3, open interval (−4, 2). At x = 2: Σ 1/(n(n + 1)) telescopes to 1 − 1/(N + 1) → 1, converges. At x = −4: absolute values give the same convergent series. Full set [−4, 2]. See `endpoints-and-bounding-the-radius.md`.

## Q025
**Status:** active
**Type:** short-answer
**Difficulty:** intermediate
**Topic:** endpoints-and-bounding-the-radius
**Focus Area:** bounding R from known values
**Question:** Σ aₙ17ⁿ diverges but Σ aₙ(−9)ⁿ converges. What can you say about Σ aₙxⁿ? Why can't you conclude 9 < R < 17?
**Answer:** Convergence at −9 means R ≥ 9; divergence at 17 means R ≤ 17. So 9 ≤ R ≤ 17, and the series converges for |x| < 9, diverges for |x| > 17. The inequalities are not strict because, e.g., x = −9 could be an endpoint at which the series happens to converge. See `endpoints-and-bounding-the-radius.md`.

## Q026
**Status:** active
**Type:** mcq
**Difficulty:** advanced
**Topic:** endpoints-and-bounding-the-radius
**Focus Area:** distances from a non-zero centre
**Question:** Σ aₙ(x − 1)ⁿ converges at x = 4 and diverges at x = −4. Which must be true? (a) converges at x = 5 (b) diverges at x = 5 (c) converges at x = −1 (d) diverges at x = −2 (e) R = 3
**Answer:** (c). Distances from c = 1: convergence at distance 3 gives R ≥ 3; divergence at distance 5 gives R ≤ 5. x = −1 is at distance 2 < 3 ≤ R, so it converges. x = 5 (distance 4) is undecided; x = −2 (distance 3) might go either way. See `endpoints-and-bounding-the-radius.md`.

## Q027
**Status:** active
**Type:** conceptual
**Difficulty:** advanced
**Topic:** endpoints-and-bounding-the-radius
**Focus Area:** undecidable points
**Question:** Σ aₙ(x − 2)ⁿ converges at x = −1 and diverges at x = 7. Is convergence at x = 5 determined? Justify with the example series from the notes.
**Answer:** No. 3 ≤ R ≤ 5. At 5 (distance 3): if R > 3 it converges, but if R = 3 then 5 is the endpoint opposite −1. Σ_{n≥1}(x − 2)ⁿ/(n3ⁿ) converges at −1 (alternating series test) but diverges at 5 (harmonic), while Σ_{n≥0}((x − 2)/4)ⁿ converges at both. Both diverge at 7, so the data don't decide x = 5. See `endpoints-and-bounding-the-radius.md`.

## Q028
**Status:** active
**Type:** short-answer
**Difficulty:** intermediate
**Topic:** taylor-maclaurin-series
**Focus Area:** coefficients via term-by-term differentiation
**Question:** Suppose f(x) = Σ aₙ(x − c)ⁿ with R > 0. Show how to derive aₙ = f⁽ⁿ⁾(c)/n!, and state the consequence for any series representation of f.
**Answer:** f is infinitely differentiable on the IoC and can be differentiated term by term: f(c) = a₀, f′(c) = a₁, f″(c) = 2a₂, f‴(c) = 3!a₃, ..., so f⁽ⁿ⁾(c) = n!aₙ. Consequently any series representation f(x) = Σ aₙ(x − c)ⁿ must be the Taylor series. See `taylor-maclaurin-series.md`.

## Q029
**Status:** active
**Type:** conceptual
**Difficulty:** advanced
**Topic:** taylor-maclaurin-series
**Focus Area:** when the Taylor series equals f
**Question:** At a fixed x, under what condition does the Taylor series of f sum to f(x)? Use it to show the Maclaurin series of eˣ sums to eˣ for every real x.
**Answer:** Exactly when f(x) − Pn(x) → 0. For eˣ, f⁽ⁿ⁺¹⁾(t) = eᵗ ≤ e^|x| between 0 and x, so |eˣ − Pn(x)| ≤ Bn = e^|x||x|ⁿ⁺¹/(n + 1)!, with Bn+1 = Bn|x|/(n + 2). Once n + 2 ≥ 2|x|, each bound is at most half the previous, so Bn → 0. See `taylor-maclaurin-series.md`, `taylor-remainder-theorem.md`.

## Q030
**Status:** active
**Type:** short-answer
**Difficulty:** intermediate
**Topic:** taylor-maclaurin-series
**Focus Area:** sin x series and why R = ∞
**Question:** Derive the Maclaurin series of sin x. Why can't the ratio formula for R be applied directly, and how does the course show R = ∞?
**Answer:** Derivatives at 0 cycle 0, 1, 0, −1, so sin x = x − x³/3! + x⁵/5! − ··· = Σ (−1)ⁿx²ⁿ⁺¹/(2n + 1)!. Every other coefficient is 0, so |aₙ/aₙ₊₁| is undefined. Instead, |g⁽ⁿ⁺¹⁾(s)| ≤ 1 gives |sin x − Pn(x)| ≤ |x|ⁿ⁺¹/(n + 1)! → 0 for every x. See `taylor-maclaurin-series.md`.

## Q031
**Status:** active
**Type:** true-false
**Difficulty:** intermediate
**Topic:** taylor-maclaurin-series
**Focus Area:** domain vs interval of convergence
**Question:** True or false: for the functions in this course, the Taylor series equals f(x) on the entire domain of f.
**Answer:** False. It equals f(x) on the interval of convergence, but it may not hold on the entire domain of f. See `taylor-maclaurin-series.md`.

## Q032
**Status:** active
**Type:** short-answer
**Difficulty:** intermediate
**Topic:** building-series-from-known-series
**Focus Area:** rewriting into 1/(1 − u)
**Question:** Find the Maclaurin series of 1/(4x + 3) and its radius and interval of convergence.
**Answer:** 1/(4x + 3) = (1/3) · 1/(1 − (−(4/3)x)) = Σ (−1)ⁿ4ⁿ/3ⁿ⁺¹ · xⁿ. R = lim (4ⁿ/3ⁿ⁺¹)/(4ⁿ⁺¹/3ⁿ⁺²) = 3/4, IoC (−3/4, 3/4). See `building-series-from-known-series.md`.

## Q033
**Status:** active
**Type:** short-answer
**Difficulty:** intermediate
**Topic:** building-series-from-known-series
**Focus Area:** changing the centre
**Question:** Find a power series for 1/(5 − x) centred at c = 2, and its interval of convergence.
**Answer:** 5 − x = 3 − (x − 2), so 1/(5 − x) = (1/3) · 1/(1 − (x − 2)/3) = Σ (x − 2)ⁿ/3ⁿ⁺¹. R = 3, IoC (−1, 5). See `building-series-from-known-series.md`.

## Q034
**Status:** active
**Type:** short-answer
**Difficulty:** advanced
**Topic:** building-series-from-known-series
**Focus Area:** partial fractions and combined radius
**Question:** Find the Maclaurin series of g(x) = 3/[(1 − x)(2 + x)] and its radius of convergence.
**Answer:** 3 = P(2 + x) + Q(1 − x); x = 1, x = −2 give P = Q = 1. g = 1/(1 − x) + (1/2)/(1 − (−x/2)) = Σ (1 + (−1)ⁿ/2ⁿ⁺¹)xⁿ. The pieces need |x| < 1 and |x| < 2; the combined coefficients tend to 1, so |aₙ/aₙ₊₁| → 1 and R = 1. See `building-series-from-known-series.md`.

## Q035
**Status:** active
**Type:** short-answer
**Difficulty:** introductory
**Topic:** building-series-from-known-series
**Focus Area:** substitution
**Question:** Substitute into the series for eᵘ to find the Maclaurin series of e^(−x²). Where is it valid, and why?
**Answer:** u = −x²: Σ (−1)ⁿx²ⁿ/n!, valid for all x since eᵘ's series has R = ∞. See `building-series-from-known-series.md`.

## Q036
**Status:** active
**Type:** short-answer
**Difficulty:** intermediate
**Topic:** term-by-term-differentiation-integration
**Focus Area:** integrating the geometric series
**Question:** Derive the Maclaurin series of ln(1 + x) from the geometric series, including how the constant is fixed, and state R.
**Answer:** 1/(1 + x) = Σ(−1)ⁿxⁿ on (−1, 1). Integrate term by term (valid in the IoC): ln(1 + x) = Σ (−1)ⁿxⁿ⁺¹/(n + 1) + C. At x = 0, C = ln 1 = 0. Re-index: Σ_{n=1}^{∞} (−1)ⁿ⁻¹xⁿ/n, R = 1. See `term-by-term-differentiation-integration.md`.

## Q037
**Status:** active
**Type:** short-answer
**Difficulty:** intermediate
**Topic:** term-by-term-differentiation-integration
**Focus Area:** arctan series
**Question:** Find the Maclaurin series of tan⁻¹x by integrating a series term by term. Where is it valid?
**Answer:** 1/(1 + x²) = Σ(−1)ⁿx²ⁿ for x² < 1. Integrate: Σ (−1)ⁿx²ⁿ⁺¹/(2n + 1) + C, with C = tan⁻¹0 = 0. Valid on (−1, 1). See `term-by-term-differentiation-integration.md`.

## Q038
**Status:** active
**Type:** short-answer
**Difficulty:** advanced
**Topic:** term-by-term-differentiation-integration
**Focus Area:** removable singularity and integration
**Question:** Let F(x) = ∫₀ˣ (1 − cos(t²))/t² dt (integrand defined by continuity at 0). Find its Maclaurin series and justify integrating term by term from 0.
**Answer:** 1 − cos(t²) = t⁴/2! − t⁸/4! + ···, so (1 − cos(t²))/t² = Σ_{k≥1} (−1)ᵏ⁺¹t⁴ᵏ⁻²/(2k)!. This power series converges for every real t and equals 0 at t = 0, the continuous extension, so term-by-term integration is allowed: F(x) = Σ_{k≥1} (−1)ᵏ⁺¹x⁴ᵏ⁻¹/((4k − 1)(2k)!) = x³/(3·2!) − x⁷/(7·4!) + ···. See `term-by-term-differentiation-integration.md`.

## Q039
**Status:** active
**Type:** mcq
**Difficulty:** intermediate
**Topic:** term-by-term-differentiation-integration
**Focus Area:** differentiated geometric series
**Question:** Using Σ_{n=1}^{∞} nxⁿ = x/(1 − x)² for |x| < 1, the sum Σ_{n=1}^{∞} n/3ⁿ is: (a) 3/4 (b) 3/2 (c) 1/2 (d) 9/4 (e) 1/4
**Answer:** (a). x = 1/3 is inside the IoC: (1/3)/(2/3)² = 3/4. (d) is 1/(1 − x)², forgetting the factor x. See `term-by-term-differentiation-integration.md`.

## Q040
**Status:** active
**Type:** mcq
**Difficulty:** introductory
**Topic:** applications-of-series
**Focus Area:** recognizing a sum
**Question:** The sum of Σ_{n=0}^{∞} (ln 2)ⁿ/n! is: (a) ln 2 (b) e (c) e² (d) 1/(1 − ln 2) (e) 2
**Answer:** (e). It is the series of eˣ (valid for all x) at x = ln 2: e^(ln 2) = 2. (d) would be the geometric series without factorials. See `applications-of-series.md`.

## Q041
**Status:** active
**Type:** short-answer
**Difficulty:** advanced
**Topic:** applications-of-series
**Focus Area:** derivatives from coefficients
**Question:** Let f(x) = x³e^(x²). Use a Maclaurin series to find f⁽⁹⁾(0) and f⁽¹⁰⁾(0).
**Answer:** x³e^(x²) = Σ x²ⁿ⁺³/n!, only odd powers. The x⁹ term (n = 3) is x⁹/6, so f⁽⁹⁾(0) = 9!/6 = 60 480. There is no x¹⁰ term, so f⁽¹⁰⁾(0) = 0. See `applications-of-series.md`.

## Q042
**Status:** active
**Type:** mcq
**Difficulty:** intermediate
**Topic:** applications-of-series
**Focus Area:** coefficient vs derivative
**Question:** Let f(x) = x²e^(−x). Using a Maclaurin series, f⁽⁵⁾(0) is: (a) −120 (b) −60 (c) −20 (d) −1/6 (e) 20
**Answer:** (c). f = Σ (−1)ⁿxⁿ⁺²/n!; the x⁵ term is n = 3 with coefficient −1/6 = f⁽⁵⁾(0)/5!, so f⁽⁵⁾(0) = −120/6 = −20. (d) is the coefficient itself. See `applications-of-series.md`.

## Q043
**Status:** active
**Type:** short-answer
**Difficulty:** advanced
**Topic:** applications-of-series
**Focus Area:** limits by series with cancellation
**Question:** Evaluate lim_{x→0} (eˣ sin x − x − x²)/x³ using Maclaurin polynomials. How do you decide how many terms to keep?
**Answer:** The denominator x³ says to keep everything through x³. eˣ = 1 + x + x²/2 + x³/6 + O(x⁴), sin x = x − x³/6 + O(x⁵), so eˣ sin x = x + x² + (1/2 − 1/6)x³ + O(x⁴) (cubic terms from (x²/2)·x and 1·(−x³/6)). Subtract x + x², divide by x³: 1/3 + O(x) → 1/3. See `applications-of-series.md`.

## Q044
**Status:** active
**Type:** mcq
**Difficulty:** intermediate
**Topic:** applications-of-series
**Focus Area:** limits by series
**Question:** Using Maclaurin series, lim_{x→0} (cos x − 1 + x²/2)/x⁴ equals: (a) 0 (b) 1/24 (c) 1/12 (d) 1/6 (e) −1/24
**Answer:** (b). cos x = 1 − x²/2 + x⁴/24 − x⁶/720 + ···, so the numerator is x⁴/24 − x⁶/720 + ··· and the quotient → 1/24. (L'Hôpital would need four applications.) See `applications-of-series.md`.

## Q045
**Status:** active
**Type:** short-answer
**Difficulty:** advanced
**Topic:** applications-of-series
**Focus Area:** recognizing a logarithm series
**Question:** Find Σ_{n=1}^{∞} 1/(n2ⁿ) by recognizing a known series.
**Answer:** ln(1 + x) = Σ(−1)ⁿ⁻¹xⁿ/n at x = −1/2 gives Σ(−1)ⁿ⁻¹(−1/2)ⁿ/n = −Σ 1/(n2ⁿ) = ln(1/2). So the sum is ln 2. See `applications-of-series.md`.
