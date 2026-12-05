# Taylor's Remainder Theorem

## Definition
Suppose f is n + 1 times differentiable on an open interval I containing c. Then for each x in I, there is some s between c and x so that

f(x) = Pn(x) + f⁽ⁿ⁺¹⁾(s)/(n + 1)! · (x − c)ⁿ⁺¹,

where the last term is the Taylor remainder. In particular, if |f⁽ⁿ⁺¹⁾(s)| ≤ M for all s between c and x, then

|f(x) − Pn(x)| ≤ M/(n + 1)! · |x − c|ⁿ⁺¹.

The left side is the size of the error; the right side is typically very small for large n.
> Source: Math 275 Week 12 Complete Notes.pdf

The lecture notes state it as: if f has n + 1 continuous derivatives between c and x, then for x ≠ c and some s strictly between them, Rn(x) = f(x) − Pn(x) = f⁽ⁿ⁺¹⁾(s)/(n + 1)! · (x − c)ⁿ⁺¹.
> Source: MATH275-Week13-Lecture-Notes.pdf

## Key Concepts
- **Purpose:** the theorem tells us how good an approximation Pn(x) is to f(x).
  > Source: Math 275 Week 12 Complete Notes.pdf
- **Bounding the error (key idea):** we never need to compute Pn(x) itself, only the remainder. Find an upper bound M for |f⁽ⁿ⁺¹⁾(s)| over all possible s (often with the closed interval method), and an upper bound for |x − c|.
  > Source: Math 275 Week 12 Complete Notes.pdf
- **Uniform bound on an interval:** for a bound valid on an entire interval containing c, choose M ≥ |f⁽ⁿ⁺¹⁾(s)| there and d ≥ |x − c| there. Then |Rn(x)| ≤ M dⁿ⁺¹/(n + 1)!.
  > Source: MATH275-Week13-Lecture-Notes.pdf
- **Where s lives:** s is unknown, but it lies between c and x. If x ranges over an interval containing c, then s ranges over that same interval, so M must bound |f⁽ⁿ⁺¹⁾| over the whole interval.
  > Source: Math 275 Week 12 Complete Notes.pdf
- **Use the (n + 1)st derivative:** the bound for |f − Pn| uses f⁽ⁿ⁺¹⁾, not f⁽ⁿ⁾. For e²ˣ, remember the chain rule factors (e.g. f‴(x) = 8e²ˣ, with 2³ = 8).
  > Source: Math 275 Week 12 Problems.pdf
- **Sign of the error:** the remainder's sign can be read from the sign of f⁽ⁿ⁺¹⁾(s) and of (x − c)ⁿ⁺¹. If the remainder is positive, Pn(x) is below f(x).
  > Source: MATH275-Week13-Lecture-Notes.pdf
- **Choosing a better n when Pn = Pn+1:** for sin x, P3 = P4 = x − x³/6. Treating it as P3 uses |f⁽⁴⁾| = |sin s| ≤ 1; treating it as P4 uses |f⁽⁵⁾| = |cos s| ≤ 1 and the higher power of |x|, giving a better bound.
  > Source: Math 275 Week 12 Problems.pdf
- **Remainder and series:** at a fixed x, the Taylor series sums to f(x) exactly when the error f(x) − Pn(x) tends to zero.
  > Source: MATH275-Week13-Lecture-Notes.pdf, Math 275 Week 12 Complete Notes.pdf

## Examples
- **f(x) = xe^(x−1), P3 at c = 1 on [0, 2]:** the remainder uses f⁽⁴⁾. f′ = e^(x−1) + xe^(x−1), f″ = 2e^(x−1) + xe^(x−1), f‴ = 3e^(x−1) + xe^(x−1), f⁽⁴⁾ = 4e^(x−1) + xe^(x−1). Since s is between 1 and x ∈ [0, 2], bound |f⁽⁴⁾(s)| for s in [0, 2]. f⁽⁵⁾(x) = 5e^(x−1) + xe^(x−1) > 0 on [0, 2], so f⁽⁴⁾ is increasing and positive there, maximized at x = 2: |f⁽⁴⁾(s)| ≤ f⁽⁴⁾(2) = 6e. Also |x − 1| ≤ 1. So |f(x) − P3(x)| ≤ 6e/4! · 1⁴ = e/4 ≈ 0.68 for all x ∈ [0, 2].
  > Source: Math 275 Week 12 Complete Notes.pdf
- **f(x) = tan⁻¹x, P2 at c = 0 on [−1, 1]:** |f(x) − P2(x)| = |f‴(s)|/3! · |x|³ with −1 ≤ s ≤ 1, and |x|³ ≤ 1. f′ = 1/(1 + x²), f″ = −2x/(1 + x²)², f‴ = (6x² − 2)/(1 + x²)³. Closed interval method: f⁽⁴⁾(x) = −24x(x² − 1)/(1 + x²)⁴ = 0 at x = 0, ±1; f‴(±1) = 4/8 = 1/2, f‴(0) = −2. So |f‴(s)| ≤ 2, and |f(x) − P2(x)| ≤ 2/3! · 1 = 1/3.
  > Source: Math 275 Week 12 Complete Notes.pdf
- **How many terms for cos x, c = π, on [0, 2π] with error ≤ 1/1000:** s ∈ [0, 2π] and |x − π| ≤ π. Every derivative is one of ±cos x, ±sin x, so |f⁽ⁿ⁺¹⁾(s)| ≤ 1 and |cos x − Pn(x)| ≤ π^(n+1)/(n + 1)!. Values: n = 1: ≈ 4.93, n = 2: ≈ 5.17, n = 3: ≈ 4.06, n = 4: ≈ 2.55, ..., n = 11: ≈ 0.0019, n = 12: ≈ 0.00047. So n = 12. (Numerically P11 = P10 has maximum error ≈ 0.0018 on [0, 2π], so n = 12 really is the least.)
  > Source: Math 275 Week 12 Complete Notes.pdf
- **f(x) = (x + 2)e^(−x), P2 at c = 2 on [1, 3]:** f′(t) = −(t + 1)e^(−t), f″(t) = te^(−t), f‴(t) = (1 − t)e^(−t). On [1, 3], |f‴(t)| = (t − 1)e^(−t), whose derivative (2 − t)e^(−t) is positive before 2 and negative after, so the maximum is at t = 2: M = e^(−2). With |x − 2| ≤ 1, |f(x) − P2(x)| ≤ e^(−2)/3! · |x − 2|³ ≤ e^(−2)/6.
  > Source: MATH275-Week13-Lecture-Notes.pdf
- **Least n for e^(−3x) Maclaurin on 0 ≤ x ≤ 1/6 with bound < 10⁻⁴:** each differentiation introduces a factor −3, so |f⁽ⁿ⁺¹⁾(s)| = 3ⁿ⁺¹e^(−3s) ≤ 3ⁿ⁺¹ (equality at s = 0). Then |Rn(x)| ≤ Bn := 3ⁿ⁺¹(1/6)ⁿ⁺¹/(n + 1)! = 1/(2ⁿ⁺¹(n + 1)!). Bn+1/Bn = 1/[2(n + 2)] < 1. B4 = 1/3840 > 1/10000, B5 = 1/46080 < 1/10000, so n = 5.
  > Source: MATH275-Week13-Lecture-Notes.pdf
- **e^0.5 ≈ P3(0.5):** error ≤ M/4! · (0.5)⁴ with M = max on [0, 0.5] of eˢ = e^0.5 < 2, so error < 2/(24·16) = 1/192 ≈ 0.0052.
  > Source: Math 275 Week 12 Problems.pdf
- **sin(0.2) ≈ 0.2 − (0.2)³/6:** with n = 3, |f⁽⁴⁾| = |sin s| ≤ 1, error ≤ (0.2)⁴/24 ≈ 6.7 × 10⁻⁵. With n = 4, |f⁽⁵⁾| = |cos s| ≤ 1, error ≤ (0.2)⁵/120 ≈ 2.7 × 10⁻⁶, which is better.
  > Source: Math 275 Week 12 Problems.pdf
- **Pn(1) ≈ e with error < 10⁻⁴ (using e < 3):** |e − Pn(1)| ≤ 3/(n + 1)!. Need (n + 1)! > 30 000: 7! = 5040 is too small, 8! = 40 320 works, so n = 7.
  > Source: Math 275 Week 12 Problems.pdf
- **ln(1.1) via P3 of ln(1 + x):** P3 = x − x²/2 + x³/3, so ln 1.1 ≈ 0.1 − 0.005 + 0.000333 = 0.095333. f⁽⁴⁾(s) = −6/(1 + s)⁴, so |f⁽⁴⁾| ≤ 6 for 0 ≤ s ≤ 0.1, and the error is at most 6/24 · (0.1)⁴ = 2.5 × 10⁻⁵.
  > Source: Math 275 Week 12 Problems.pdf
- **|sin x − x| ≤ |x|³/6 for all x:** for sin x, P2(x) = x and |f‴(s)| = |cos s| ≤ 1. This guarantees |sin x − x| < 0.001 when |x|³/6 < 0.001, i.e. |x| < ∛0.006 ≈ 0.182.
  > Source: Math 275 Week 12 Problems.pdf
- **e²ˣ, P2 at 0 on [−1, 1]:** f‴(x) = 8e²ˣ, largest at x = 1, so M = 8e²; |x|³ ≤ 1; error ≤ 8e²/6 = 4e²/3.
  > Source: Math 275 Week 12 Problems.pdf

## Common Misconceptions
- **Using the nth instead of the (n + 1)st derivative,** or dropping chain rule factors, when bounding |f − Pn|.
  > Source: Math 275 Week 12 Problems.pdf
- **Thinking you must compute Pn first:** the error bound only needs the remainder term, not Pn itself.
  > Source: Math 275 Week 12 Complete Notes.pdf

## Related Topics
- [Taylor Polynomials](taylor-polynomials.md)
- [Taylor and Maclaurin Series](taylor-maclaurin-series.md)
