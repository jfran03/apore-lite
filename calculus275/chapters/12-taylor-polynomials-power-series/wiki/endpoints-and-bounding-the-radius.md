# Endpoints and Bounding the Radius

## Definition
At the endpoints x = c ± R, the radius of convergence theorem says nothing: the series may converge or diverge there, and this has to be checked separately. The radius alone does not decide either endpoint.
> Source: Math 275 Week 12 Complete Notes.pdf, MATH275-Week13-Lecture-Notes.pdf

The lecture notes distinguish the open interval of convergence (c − R, c + R) from the full set of convergence, which also includes any endpoint at which the series converges.
> Source: MATH275-Week13-Lecture-Notes.pdf

## Key Concepts
- **Distances from the centre decide everything:** what matters is |x − c|. A point at distance less than R converges (absolutely); a point at distance greater than R diverges.
  > Source: Math 275 Week 12 Problems.pdf, MATH275-Week13-Lecture-Notes.pdf
- **Convergence at a point bounds R from below:** if the series converges at a point at distance d₁ from c, we cannot have d₁ > R, so R ≥ d₁.
  > Source: Math 275 Week 12 Complete Notes.pdf
- **Divergence at a point bounds R from above:** if the series diverges at a point at distance d₂ from c, we cannot have d₂ < R, so R ≤ d₂.
  > Source: Math 275 Week 12 Complete Notes.pdf
- **Inequalities are not strict:** with convergence at distance d₁ and divergence at distance d₂, one gets d₁ ≤ R ≤ d₂, not d₁ < R < d₂, because a given point could be an endpoint at which the series happens to converge (or diverge).
  > Source: Math 275 Week 12 Complete Notes.pdf
- **The gray zone:** points at distance strictly between d₁ and d₂, and points at distance exactly d₁ on the opposite side, cannot be decided from the data alone.
  > Source: MATH275-Week13-Lecture-Notes.pdf, Math 275 Week 12 Problems.pdf

## Examples
- **Σ aₙ17ⁿ diverges, Σ aₙ(−9)ⁿ converges, about Σ aₙxⁿ:** c = 0. Convergence at −9 gives R ≥ 9; divergence at 17 gives R ≤ 17. So 9 ≤ R ≤ 17, and Σ aₙxⁿ converges for |x| < 9 and diverges for |x| > 17. We can't say 9 < R < 17: x = −9 could be an endpoint at which the series happens to converge.
  > Source: Math 275 Week 12 Complete Notes.pdf
- **Σ aₙ(x − 2)ⁿ converges at x = −1, diverges at x = 7:** distances from 2 are 3 and 5, so 3 ≤ R ≤ 5. At x = 4 (distance 2 < R) convergence is absolute. At x = 8 (distance 6 > R) it diverges. At x = 5 (distance 3): if R > 3 it converges; if R = 3, then 5 is the endpoint opposite −1. Σ_{n≥1}(x − 2)ⁿ/(n3ⁿ) converges at −1 by the alternating series test but diverges at 5 as the harmonic series, whereas Σ_{n≥0}((x − 2)/4)ⁿ converges at both. Both diverge at 7, so the data do not decide x = 5.
  > Source: MATH275-Week13-Lecture-Notes.pdf
- **Σ aₙ4ⁿ converges, Σ aₙ(−6)ⁿ diverges:** 4 ≤ R ≤ 6. Σ aₙ(−3)ⁿ converges (|−3| < 4 ≤ R); Σ aₙ7ⁿ diverges (7 > 6 ≥ R); Σ aₙ5ⁿ: can't tell.
  > Source: Math 275 Week 12 Problems.pdf
- **Σ aₙ(x − 1)ⁿ converges at x = 4, diverges at x = −4:** c = 1. Distance 3 forces R ≥ 3, distance 5 forces R ≤ 5. x = −1 (distance 2) must converge. x = 5 (distance 4) cannot be decided; x = −2 (distance 3) might converge or diverge. R = 3 is not forced.
  > Source: Math 275 Week 12 Problems.pdf
- **Endpoints of Σ_{n=1}^{∞} (2x + 2)ⁿ/(6ⁿ n(n + 1)):** rewrite (2x + 2)ⁿ/6ⁿ = (x + 1)ⁿ/3ⁿ, so c = −1, aₙ = 1/[3ⁿn(n + 1)], aₙ/aₙ₊₁ = 3(n + 2)/n → 3. R = 3, open interval (−4, 2). At x = 2, (x + 1)/3 = 1 and Σ 1/(n(n + 1)) telescopes: Σ_{n=1}^{N}(1/n − 1/(n + 1)) = 1 − 1/(N + 1) → 1. At x = −4, (x + 1)/3 = −1, and taking absolute values gives the same convergent series. Full set of convergence: [−4, 2].
  > Source: MATH275-Week13-Lecture-Notes.pdf
- **Endpoints of Σ_{n=1}^{∞} n²(x − 2)³ⁿ/8ⁿ:** open interval (0, 4). At x = 4 the terms are n²; at x = 0 they are (−1)ⁿn². Neither tends to zero, so both endpoint series diverge.
  > Source: MATH275-Week13-Lecture-Notes.pdf

## Common Misconceptions
- **Assuming strict bounds on R** from one convergent and one divergent point; the correct conclusion is d₁ ≤ R ≤ d₂.
  > Source: Math 275 Week 12 Complete Notes.pdf
- **Assuming the radius decides the endpoints:** it does not; each endpoint must be checked separately.
  > Source: Math 275 Week 12 Complete Notes.pdf, MATH275-Week13-Lecture-Notes.pdf

## Related Topics
- [Power Series and Radius of Convergence](power-series-radius-of-convergence.md)
