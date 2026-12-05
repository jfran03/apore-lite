# Type I Improper Integrals (Infinite Intervals)

## Definition
**Convergence of a Type I integral:** define
∫ₐ^∞ f(x) dx = lim_{L→∞} ∫ₐᴸ f(x) dx,  ∫₋∞ᵇ f(x) dx = lim_{M→−∞} ∫ₘᵇ f(x) dx.
If the limit exists and is finite, we say the improper integral *converges* to that value. Otherwise, we say it *diverges*.
> Source: Math 275 Week 11 Complete Notes.pdf

For continuous f on [a, ∞), define ∫ₐ^∞ f = lim_{B→∞} ∫ₐᴮ f. The integral converges if this limit is finite. At −∞, use a lower cutoff A → −∞.
> Source: MATH275-Week12-Lecture-Notes.pdf

**Doubly infinite integrals:** for integrals of the form ∫₋∞^∞ f(x) dx we use the definition
∫₋∞^∞ f(x) dx = lim_{L→∞} ∫₀ᴸ f(x) dx + lim_{M→−∞} ∫ₘ⁰ f(x) dx.
This integral converges if and only if **both** limits exist and are finite. (Any split point works in place of 0.)
> Source: Math 275 Week 11 Complete Notes.pdf

On the whole real line, split at a finite point and require both tails to converge independently.
> Source: MATH275-Week12-Lecture-Notes.pdf

## Key Concepts
- **Geometric picture:** compute the area up to L, then let L → ∞.
  > Source: Math 275 Week 11 Complete Notes.pdf
- **Divergence includes oscillation:** if the limit does not exist (not only if it is infinite), the integral diverges.
  > Source: Math 275 Week 11 Complete Notes.pdf
- **Use a common finite cutoff before combining logarithms:** when partial fractions give a difference of logarithms, combine them at a finite cutoff B and only then take B → ∞. Taking separate infinite limits of the two logarithmic integrals would give an undefined difference (ln(R − 1) and ln(R + 1) both tend to ∞, which wrongly suggests divergence).
  > Source: MATH275-Week12-Lecture-Notes.pdf, Math 275 Week 11 Problems.pdf
- **Symmetry cannot decide convergence:** oddness gives zero on every symmetric *finite* interval, but symmetric cutoffs ∫₋ᴿᴿ do not test the two tails independently. ∫₋∞^∞ is defined as ∫₋∞⁰ + ∫₀^∞ with independent limits. Symmetry arguments need convergent integrals.
  > Source: MATH275-Week12-Lecture-Notes.pdf, Math 275 Week 11 Problems.pdf
- **Sign check:** the value cannot be negative when the integrand is positive (and is negative when the integrand is negative).
  > Source: Math 275 Week 11 Problems.pdf, Math 275 Week 11 Complete Notes.pdf

## Examples
- **∫₁^∞ (1/x) dx** = lim_{L→∞} [ln|x|] from 1 to L = lim (ln L − ln 1) = ∞, so this **diverges**.
  > Source: Math 275 Week 11 Complete Notes.pdf
- **∫₄^∞ (1/x²) dx** = lim_{L→∞} [−1/x] from 4 to L = lim (−1/L + ¼) = ¼, so this **converges**.
  > Source: Math 275 Week 11 Complete Notes.pdf
- **∫₀^∞ cos x dx** (intuition says this should be zero, since the positive and negative areas "cancel") = lim_{L→∞} (sin L − sin 0), which does not exist (sin L keeps oscillating). So this is a **divergent** integral.
  > Source: Math 275 Week 11 Complete Notes.pdf
- **An integral to −∞:** ∫₋∞⁻¹ x e^{−x²} dx = lim_{M→−∞} ∫ₘ⁻¹ x e^{−x²} dx. Substitute u = −x², du/(−2) = x dx, with u(−1) = −1 and u(M) = −M²: = lim −½ ∫_{−M²}^{−1} eᵘ du = lim −½ [e⁻¹ − e^{−M²}] = −½e⁻¹, since −M² → −∞ and so e^{−M²} → 0. The integral converges (and is negative, as the integrand is negative on (−∞, −1]).
  > Source: Math 275 Week 11 Complete Notes.pdf
- **A doubly infinite integral:** ∫₋∞^∞ 1/(1 + x²) dx = lim_{L→∞} [tan⁻¹ L − tan⁻¹ 0] + lim_{M→−∞} [tan⁻¹ 0 − tan⁻¹ M] = π/2 − (−π/2) = π, since tan⁻¹ L → π/2 and tan⁻¹ M → −π/2. This converges.
  > Source: Math 275 Week 11 Complete Notes.pdf, Math 275 Week 11 Problems.pdf
- **∫₀^∞ e^{−2x} dx** = lim_{R→∞} ½(1 − e^{−2R}) = ½.
  > Source: Math 275 Week 11 Problems.pdf
- **∫₀^∞ e^{−3x} dx (M3):** ∫₀ᴿ e^{−3x} dx = [−⅓e^{−3x}] from 0 to R = ⅓ − ⅓e^{−3R}, which tends to ⅓. Answering −⅓ forgets the contribution of the lower limit; the answer cannot be negative, because the integrand is positive.
  > Source: Math 275 Week 11 Problems.pdf
- **∫₀^∞ x e^{−x²} dx (M8):** substitute u = x²: ∫₀ᴿ x e^{−x²} dx = [−½e^{−x²}] from 0 to R = ½ − ½e^{−R²} → ½. Answering 0 forgets the lower limit, where e⁰ = 1.
  > Source: Math 275 Week 11 Problems.pdf
- **∫₀^∞ x e⁻ˣ dx:** by parts: [−(x + 1)e⁻ˣ] from 0 to R = 1 − (R + 1)e⁻ᴿ → 1.
  > Source: Math 275 Week 11 Problems.pdf
- **∫ₑ^∞ dx/(x(ln x)²):** u = ln x: ∫₁^∞ du/u² = 1.
  > Source: Math 275 Week 11 Problems.pdf
- **∫₀^∞ e⁻ˣ sin x dx:** by parts twice: ∫ e⁻ˣ sin x dx = −(e⁻ˣ/2)(sin x + cos x) + C. As R → ∞ this → 0; at 0 it is −½. So the value is ½.
  > Source: Math 275 Week 11 Problems.pdf
- **∫₁^∞ (ln x)/x² dx:** by parts: [−(ln x)/x − 1/x] from 1 to R → 0 − (0 − 1) = 1, using (ln R)/R → 0.
  > Source: Math 275 Week 11 Problems.pdf
- **Cancellation within an integrand:** ∫₁^∞ dx/(x(x + 2)). Write 1/[x(x + 2)] = P/x + Q/(x + 2); clearing denominators 1 = P(x + 2) + Qx, so P = ½, Q = −½. ∫₁ᴮ dx/(x(x + 2)) = ½[ln(x/(x + 2))] from 1 to B = ½ ln(3B/(B + 2)) → ½ ln 3.
  > Source: MATH275-Week12-Lecture-Notes.pdf
- **∫₂^∞ dx/(x² − 1) (M13):** partial fractions 1/(x² − 1) = ½(1/(x − 1) − 1/(x + 1)), with antiderivative ½ ln((x − 1)/(x + 1)) for x > 1. As R → ∞, (R − 1)/(R + 1) → 1 and its logarithm tends to 0, so the integral is 0 − ½ ln ⅓ = ½ ln 3.
  > Source: Math 275 Week 11 Problems.pdf
- **Can symmetry decide convergence? ∫₋∞^∞ x/(4 + x²) dx:** on the right half-line, u = 4 + x² gives ∫₀ᴮ x/(4 + x²) dx = ½ ln((4 + B²)/4) → +∞. On the left, ∫ₐ⁰ x/(4 + x²) dx = ½ ln(4/(4 + A²)) → −∞. Neither half is finite, so the integral diverges.
  > Source: MATH275-Week12-Lecture-Notes.pdf
- **n! as an integral:** integrate by parts (u = xⁿ, dv = e⁻ˣ dx) to show ∫₀^∞ xⁿe⁻ˣ dx = n∫₀^∞ x^{n−1}e⁻ˣ dx for n ≥ 1; the boundary term [−xⁿe⁻ˣ] from 0 to R → 0. Repeating: n(n − 1)⋯1 · ∫₀^∞ e⁻ˣ dx = n!.
  > Source: Math 275 Week 11 Problems.pdf

## Common Misconceptions
- **"Positive and negative areas cancel, so ∫₀^∞ cos x dx = 0":** the limit lim sin L does not exist, so the integral diverges.
  > Source: Math 275 Week 11 Complete Notes.pdf
- **∫₋∞^∞ x dx = lim_{R→∞} ∫₋ᴿᴿ x dx = 0:** wrong. ∫₋∞^∞ is defined as ∫₋∞⁰ + ∫₀^∞ with independent limits; ∫₀^∞ x dx diverges, so it diverges.
  > Source: Math 275 Week 11 Problems.pdf
- **Forgetting the lower limit** (e.g. getting −⅓ for ∫₀^∞ e^{−3x} dx, or 0 for ∫₀^∞ xe^{−x²} dx).
  > Source: Math 275 Week 11 Problems.pdf
- **Splitting log terms before taking the limit** (ln(R − 1) and ln(R + 1) separately both → ∞), which wrongly suggests divergence.
  > Source: Math 275 Week 11 Problems.pdf, MATH275-Week12-Lecture-Notes.pdf

## Related Topics
- [p-Integrals (The Two Power Tests)](p-integrals.md)
- [The Comparison Test](comparison-test.md)
- [Type II Improper Integrals](type-ii-improper-integrals.md)
- [Classifying Improper Integrals](classifying-improper-integrals.md)
