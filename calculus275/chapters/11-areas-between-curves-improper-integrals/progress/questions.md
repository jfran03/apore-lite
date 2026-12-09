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
**Topic:** area-between-curves
**Focus Area:** the area theorem and its hypotheses
**Question:** State the theorem for the area between two curves f and g on [a, b] when f(x) ≤ g(x), including its hypotheses, and give the general formula that works without knowing which curve is on top.
**Answer:** If f(x) ≤ g(x) on [a, b] with f and g continuous, the area is ∫ₐᵇ (g(x) − f(x)) dx ("big minus small"). In general the area is ∫ₐᵇ |f(x) − g(x)| dx. See `area-between-curves.md`.

## Q002
**Status:** active
**Type:** short-answer
**Difficulty:** introductory
**Topic:** area-between-curves
**Focus Area:** one curve on top, finding the missing endpoint
**Question:** Compute the area bounded by y = x³ + 2, y = 1 and x = 2.
**Answer:** The left endpoint is where x³ + 2 = 1, so x = −1. Area = ∫₋₁² (x³ + 2 − 1) dx = [¼x⁴ + x] from −1 to 2 = (4 + 2) − (¼ − 1) = 27/4. See `area-between-curves.md` (Example 1.1).

## Q003
**Status:** active
**Type:** mcq
**Difficulty:** introductory
**Topic:** area-between-curves
**Focus Area:** enclosed region, big minus small
**Question:** The area of the region enclosed by y = x² and y = 2x is: (a) 2/3 (b) 4/3 (c) 2 (d) 8/3 (e) 4
**Answer:** (b) 4/3. The curves meet at x = 0 and x = 2, and the line is on top between them (at x = 1: 2 > 1). Area = ∫₀² (2x − x²) dx = 4 − 8/3 = 4/3. Option (d) is the area under the parabola alone. See `area-between-curves.md`.

## Q004
**Status:** active
**Type:** conceptual
**Difficulty:** intermediate
**Topic:** area-between-curves
**Focus Area:** signed areas cancel across a crossing
**Question:** The curves y = x³ and y = x enclose a region. Find its total area, and explain why ∫₋₁¹ (x − x³) dx is not the answer.
**Answer:** The curves cross at x = −1, 0, 1. x³ ≥ x on [−1, 0] and x ≥ x³ on [0, 1]; each piece has area ¼, so the total is ½. ∫₋₁¹ (x − x³) dx = 0 because the signed areas cancel: area needs top minus bottom on each piece. See `area-between-curves.md`.

## Q005
**Status:** active
**Type:** short-answer
**Difficulty:** intermediate
**Topic:** area-between-curves
**Focus Area:** curves that cross inside a given interval
**Question:** Compute the area bounded by y = x² + 8, y = 3x², x = −3 and x = 3.
**Answer:** Intersections: x² + 8 = 3x² ⟺ x = ±2. Area = ∫₋₃⁻² (2x² − 8) dx + ∫₋₂² (8 − 2x²) dx + ∫₂³ (2x² − 8) dx = 14/3 + 64/3 + 14/3 = 92/3. See `area-between-curves.md` (Example 1.2).

## Q006
**Status:** active
**Type:** short-answer
**Difficulty:** advanced
**Topic:** area-between-curves
**Focus Area:** factoring the difference to find crossings and signs
**Question:** Find the total area between y = sin x and y = sin(2x) on 0 ≤ x ≤ π.
**Answer:** sin(2x) − sin x = sin x(2 cos x − 1), so the curves meet at 0, π/3, π; sin(2x) is on top on (0, π/3) and sin x on (π/3, π). With H(x) = −cos(2x)/2 + cos x: H(0) = ½, H(π/3) = ¾, H(π) = −3/2. A = (¾ − ½) + (¾ + 3/2) = 5/2. See `area-between-curves.md`.

## Q007
**Status:** active
**Type:** mcq
**Difficulty:** intermediate
**Topic:** area-between-curves
**Focus Area:** symmetric region, multiple pieces
**Question:** The total area of the region enclosed by y = x³ − x and y = 3x is: (a) 16 (b) 8 (c) 4 (d) 2 (e) 0
**Answer:** (b) 8. The curves meet at x = −2, 0, 2. On (0, 2) the line is on top: ∫₀² (4x − x³) dx = 4; by symmetry the other piece also has area 4. Option (e) is ∫₋₂² (4x − x³) dx, where the pieces cancel. See `area-between-curves.md`.

## Q008
**Status:** active
**Type:** short-answer
**Difficulty:** intermediate
**Topic:** horizontal-slices
**Focus Area:** integrating with respect to y
**Question:** Find the area enclosed by x = 5 − y² and x = (y − 1)².
**Answer:** 5 − y² = y² − 2y + 1 gives (y − 2)(y + 1) = 0, so y = −1, 2. Between them (5 − y²) − (y − 1)² = 2(2 − y)(y + 1) > 0, so x = 5 − y² is on the right. A = ∫₋₁² (4 + 2y − 2y²) dy = 20/3 − (−7/3) = 9. See `horizontal-slices.md`.

## Q009
**Status:** active
**Type:** conceptual
**Difficulty:** intermediate
**Topic:** horizontal-slices
**Focus Area:** choosing the slice direction
**Question:** For the region enclosed by x = y² and x = y + 2, why is integrating with respect to y easier than with respect to x? Give the y-integral and its value.
**Answer:** With respect to x, the lower boundary changes at x = 1, so you would need two integrals. With respect to y, the right curve is always x = y + 2 and the left is always x = y², meeting at y = −1, 2: ∫₋₁² (y + 2 − y²) dy = 9/2. See `horizontal-slices.md`.

## Q010
**Status:** active
**Type:** mcq
**Difficulty:** intermediate
**Topic:** horizontal-slices
**Focus Area:** setting up y-bounds from intersections
**Question:** The area enclosed by x = y² and y = x − 6 equals: (a) 25/6 (b) 19/6 (c) 9/2 (d) 125/6 (e) 125/3
**Answer:** (d) 125/6. With respect to y, the right boundary is x = y + 6 and the left is x = y²; they meet where y² = y + 6, i.e. y = −2, 3. Area = ∫₋₂³ (y + 6 − y²) dy = 27/2 − (−22/3) = 125/6. See `horizontal-slices.md`.

## Q011
**Status:** active
**Type:** true-false
**Difficulty:** introductory
**Topic:** classifying-improper-integrals
**Focus Area:** asymptotes outside the interval
**Question:** True or false: ∫₀¹ dx/(x + 1) is an improper integral because 1/(x + 1) has a vertical asymptote.
**Answer:** False. The problem point x = −1 is outside [0, 1]. An integral is improper only if the interval is infinite or the integrand is unbounded somewhere on the interval. See `classifying-improper-integrals.md`.

## Q012
**Status:** active
**Type:** short-answer
**Difficulty:** intermediate
**Topic:** classifying-improper-integrals
**Focus Area:** Type I vs Type II vs both
**Question:** Without evaluating, classify each as proper, Type I, Type II, or both, and say where the problems are: (a) ∫₀^∞ e⁻ˣ/√x dx (b) ∫₀² dx/(x − 1) (c) ∫₁² dx/x (d) ∫₋∞^∞ dx/(1 + x²)
**Answer:** (a) Both: Type II at 0, Type I at ∞. (b) Type II at x = 1, inside the interval. (c) Proper. (d) Type I at both ends. See `classifying-improper-integrals.md`.

## Q013
**Status:** active
**Type:** short-answer
**Difficulty:** introductory
**Topic:** type-i-improper-integrals
**Focus Area:** definition of convergence
**Question:** Write the definition of ∫ₐ^∞ f(x) dx as a limit and state what it means for it to converge or diverge.
**Answer:** ∫ₐ^∞ f(x) dx = lim_{L→∞} ∫ₐᴸ f(x) dx. If the limit exists and is finite, the integral converges to that value; otherwise it diverges. See `type-i-improper-integrals.md`.

## Q014
**Status:** active
**Type:** conceptual
**Difficulty:** intermediate
**Topic:** type-i-improper-integrals
**Focus Area:** divergence by oscillation
**Question:** A student argues that ∫₀^∞ cos x dx = 0 because the positive and negative areas cancel. Is this right? Justify using the definition.
**Answer:** No. ∫₀^∞ cos x dx = lim_{L→∞} (sin L − sin 0), which does not exist because sin L keeps oscillating. So the integral diverges. See `type-i-improper-integrals.md`.

## Q015
**Status:** active
**Type:** short-answer
**Difficulty:** intermediate
**Topic:** type-i-improper-integrals
**Focus Area:** substitution with a limit to −∞
**Question:** Compute ∫₋∞⁻¹ x e^{−x²} dx, and check the sign of your answer.
**Answer:** = lim_{M→−∞} ∫ₘ⁻¹ x e^{−x²} dx. With u = −x², x dx = du/(−2): = lim −½[e⁻¹ − e^{−M²}] = −½e⁻¹, since e^{−M²} → 0. It converges, and is negative because the integrand is negative on (−∞, −1]. See `type-i-improper-integrals.md`.

## Q016
**Status:** active
**Type:** conceptual
**Difficulty:** advanced
**Topic:** type-i-improper-integrals
**Focus Area:** doubly infinite integrals, independent limits
**Question:** Explain the mistake in: "∫₋∞^∞ x dx = lim_{R→∞} ∫₋ᴿᴿ x dx = 0." What is the correct conclusion?
**Answer:** ∫₋∞^∞ is defined as ∫₋∞⁰ + ∫₀^∞ with independent limits, and converges only if both converge. Symmetric cutoffs do not test the two tails independently. Since ∫₀^∞ x dx diverges, the integral diverges. See `type-i-improper-integrals.md`.

## Q017
**Status:** active
**Type:** mcq
**Difficulty:** intermediate
**Topic:** type-i-improper-integrals
**Focus Area:** evaluating the lower limit
**Question:** ∫₀^∞ x e^{−x²} dx: (a) converges to 0 (b) converges to ½ (c) converges to 1 (d) converges to 2 (e) diverges
**Answer:** (b) ½. With u = x²: ∫₀ᴿ x e^{−x²} dx = [−½e^{−x²}] from 0 to R = ½ − ½e^{−R²} → ½. Option (a) forgets the lower limit, where e⁰ = 1. See `type-i-improper-integrals.md`.

## Q018
**Status:** active
**Type:** short-answer
**Difficulty:** advanced
**Topic:** type-i-improper-integrals
**Focus Area:** common finite cutoff before combining logarithms
**Question:** Evaluate ∫₁^∞ dx/(x(x + 2)), and explain why you must combine the logarithms before letting the cutoff go to ∞.
**Answer:** 1/[x(x + 2)] = ½/x − ½/(x + 2). ∫₁ᴮ = ½[ln(x/(x + 2))] from 1 to B = ½ ln(3B/(B + 2)) → ½ ln 3. Taking separate infinite limits of the two logarithmic integrals would give an undefined difference (∞ − ∞). See `type-i-improper-integrals.md`.

## Q019
**Status:** active
**Type:** short-answer
**Difficulty:** introductory
**Topic:** type-ii-improper-integrals
**Focus Area:** the three cases
**Question:** Write the limit definitions for ∫ₐᵇ f(x) dx when f has a vertical asymptote (1) at x = b, (2) at x = a, (3) at x = c with a < c < b. When does case 3 converge?
**Answer:** (1) lim_{L→b⁻} ∫ₐᴸ f dx. (2) lim_{M→a⁺} ∫ₘᵇ f dx. (3) lim_{L→c⁻} ∫ₐᴸ f dx + lim_{M→c⁺} ∫ₘᵇ f dx. Case 3 converges only if both limits exist and are finite. See `type-ii-improper-integrals.md`.

## Q020
**Status:** active
**Type:** mcq
**Difficulty:** intermediate
**Topic:** type-ii-improper-integrals
**Focus Area:** FTC II across an interior asymptote
**Question:** ∫₋₁¹ dx/x²: (a) converges to −2 (b) converges to 0 (c) converges to 2 (d) converges to 1 (e) diverges
**Answer:** (e) diverges. The integrand is unbounded at 0, inside the interval, so split: ∫꜀¹ dx/x² = 1/c − 1 → ∞ as c → 0⁺. Applying FTC II across the asymptote gives −2, which is nonsense: a positive function cannot have a negative integral. See `type-ii-improper-integrals.md`.

## Q021
**Status:** active
**Type:** short-answer
**Difficulty:** intermediate
**Topic:** type-ii-improper-integrals
**Focus Area:** splitting at an interior asymptote
**Question:** Determine whether ∫₋₁² dx/∛x converges, and if so find its value.
**Answer:** V.A. at x = 0; split there. lim_{L→0⁻} [(3/2)x^{2/3}] from −1 to L + lim_{M→0⁺} [(3/2)x^{2/3}] from M to 2 = (0 − 3/2) + ((3/2)·2^{2/3} − 0) = 3/∛2 − 3/2 ≈ 0.881. Both limits are finite, so it converges. See `type-ii-improper-integrals.md`.

## Q022
**Status:** active
**Type:** true-false
**Difficulty:** intermediate
**Topic:** type-ii-improper-integrals
**Focus Area:** symmetry needs convergent integrals
**Question:** True or false: ∫₋₁¹ dx/x = 0 because 1/x is an odd function.
**Answer:** False. The integral is improper at 0, and ∫₀¹ dx/x diverges, so the whole integral diverges. Symmetry arguments need convergent integrals. See `type-ii-improper-integrals.md`.

## Q023
**Status:** active
**Type:** mcq
**Difficulty:** intermediate
**Topic:** type-ii-improper-integrals
**Focus Area:** limit with integration by parts and l'Hôpital
**Question:** ∫₀¹ x ln x dx: (a) converges to −1 (b) converges to −½ (c) converges to −¼ (d) converges to ¼ (e) diverges
**Answer:** (c) −¼. Take a limit at 0: ∫꜀¹ x ln x dx = −¼ − (c²/2) ln c + c²/4, and c² ln c → 0 as c → 0⁺ (l'Hôpital). The value is negative because ln x < 0 on (0, 1). See `type-ii-improper-integrals.md`.

## Q024
**Status:** active
**Type:** short-answer
**Difficulty:** introductory
**Topic:** p-integrals
**Focus Area:** the two power tests
**Question:** For which p does ∫₁^∞ x⁻ᵖ dx converge, and for which p does ∫₀¹ x⁻ᵖ dx converge? What is ∫₁^∞ x⁻ᵖ dx when it converges?
**Answer:** ∫₁^∞ x⁻ᵖ dx converges exactly when p > 1, with value 1/(p − 1). ∫₀¹ x⁻ᵖ dx converges exactly when p < 1 (value 1/(1 − p)). At 0 the rule is the reverse of the rule at ∞. See `p-integrals.md`.

## Q025
**Status:** active
**Type:** conceptual
**Difficulty:** advanced
**Topic:** p-integrals
**Focus Area:** why the power tests work; p on (0, ∞)
**Question:** Using the primitive of x⁻ᵖ, explain why ∫₁^∞ x⁻ᵖ dx needs p > 1 but ∫₀¹ x⁻ᵖ dx needs p < 1. Is there any p for which ∫₀^∞ dx/xᵖ converges?
**Answer:** For p ≠ 1 the primitive is x^{1−p}/(1 − p): the power must vanish at the problematic end. At ∞, x^{1−p} → 0 needs p > 1; at 0, it needs p < 1. At p = 1 the primitive ln x is unbounded at both ends. No p works on (0, ∞): ∫₀¹ needs p < 1 and ∫₁^∞ needs p > 1. See `p-integrals.md`.

## Q026
**Status:** active
**Type:** mcq
**Difficulty:** advanced
**Topic:** p-integrals
**Focus Area:** logarithmic p-integral
**Question:** ∫ₑ^∞ dx/(x(ln x)ᵖ) converges exactly when: (a) p is any real number (b) p > 0 (c) p < 1 (d) p ≥ 1 (e) p > 1
**Answer:** (e) p > 1. Substituting u = ln x, du = dx/x gives ∫₁^∞ du/uᵖ, which converges exactly when p > 1. In particular p = 1 diverges even though 1/(x ln x) is smaller than 1/x. See `p-integrals.md`.

## Q027
**Status:** active
**Type:** short-answer
**Difficulty:** introductory
**Topic:** comparison-test
**Focus Area:** statement of the test
**Question:** State the comparison test for ∫ₐ^∞, including its hypotheses. Does it tell you the value of the integral?
**Answer:** Suppose f and g are continuous with 0 ≤ f(x) ≤ g(x) for x ≥ a. (i) If ∫ₐ^∞ g converges, so does ∫ₐ^∞ f. (ii) If ∫ₐ^∞ f diverges to ∞, so does ∫ₐ^∞ g. It does not tell you what value the integral converges to. See `comparison-test.md`.

## Q028
**Status:** active
**Type:** short-answer
**Difficulty:** intermediate
**Topic:** comparison-test
**Focus Area:** choosing a bound and direction
**Question:** Use the comparison test to decide whether each converges: (a) ∫₁^∞ dx/(x³ + 1) (b) ∫₁^∞ (2 + sin x)/x dx (c) ∫₁^∞ e^{−x²} dx
**Answer:** (a) 0 ≤ 1/(x³ + 1) ≤ 1/x³ and ∫₁^∞ x⁻³ converges: converges. (b) (2 + sin x)/x ≥ 1/x and ∫₁^∞ dx/x diverges: diverges. (c) For x ≥ 1, x² ≥ x so e^{−x²} ≤ e⁻ˣ, and ∫₁^∞ e⁻ˣ converges: converges. See `comparison-test.md`.

## Q029
**Status:** active
**Type:** conceptual
**Difficulty:** intermediate
**Topic:** comparison-test
**Focus Area:** an upper bound by a divergent integral
**Question:** A student shows 0 ≤ f(x) ≤ 1/x for x ≥ 1 and concludes ∫₁^∞ f(x) dx diverges. What is wrong? Give an example from the course where the integrand is below 1/x yet the integral still diverges.
**Answer:** An upper bound by a divergent integral gives no conclusion; divergence requires a lower bound by a divergent integral. Example: ∫ₑ^∞ dx/(x ln x) diverges although the integrand is smaller than 1/x. See `comparison-test.md`, `p-integrals.md`.

## Q030
**Status:** active
**Type:** mcq
**Difficulty:** advanced
**Topic:** comparison-test
**Focus Area:** what the bound tells you about the value
**Question:** Suppose f is continuous and 0 ≤ f(x) ≤ 1/x² for all x ≥ 1. Which must be true? (a) ∫₁^∞ f converges, with value at most 1 (b) ∫₁^∞ f converges to exactly 1 (c) ∫₁^∞ f diverges (d) ∫₁^∞ x f(x) dx converges (e) nothing can be said without a formula for f
**Answer:** (a). By comparison with ∫₁^∞ dx/x² = 1, ∫₁^∞ f converges to a value between 0 and 1. It need not be 1 (take f = 0). (d) can fail: f = 1/x² gives ∫₁^∞ dx/x, which diverges. See `comparison-test.md`.

## Q031
**Status:** active
**Type:** short-answer
**Difficulty:** advanced
**Topic:** comparison-test
**Focus Area:** different bounds at each end
**Question:** For which real p does ∫₀^∞ (2 + sin x)/(√x(1 + x)ᵖ) dx converge? Outline the comparisons at each end.
**Answer:** Split at 1. On (0, 1], (1 + x)⁻ᵖ ≤ max(1, 2⁻ᵖ) and 2 + sin x ≤ 3, so comparing with x^{−1/2} gives convergence there for every p. For x ≥ 1, the integrand lies between min(1, 2⁻ᵖ)x^{−(p+1/2)} and 3 max(1, 2⁻ᵖ)x^{−(p+1/2)}: the upper bound proves convergence if p + ½ > 1, the lower bound proves divergence if p + ½ ≤ 1. Answer: p > ½. See `comparison-test.md`.

## Q032
**Status:** active
**Type:** short-answer
**Difficulty:** advanced
**Topic:** infinite-region-areas
**Focus Area:** singularity inside a bounded region
**Question:** Find the area under y = |x − 1|^{−2/3} between x = −7 and x = 2.
**Answer:** Unbounded at x = 1; take independent one-sided limits. Left: lim_{a↑1} ∫₋₇ᵃ (1 − x)^{−2/3} dx = [3u^{1/3}] up to u = 8 → 6. Right: lim_{b↓1} ∫ᵦ² (x − 1)^{−2/3} dx → 3. Both finite (2/3 < 1), total area 9. See `infinite-region-areas.md`.

## Q033
**Status:** active
**Type:** conceptual
**Difficulty:** advanced
**Topic:** infinite-region-areas
**Focus Area:** finite area between two infinite graphs
**Question:** Find the area between y = 1/√x and y = 1/√(x + 1) for x > 0. Why do we split at x = 1?
**Answer:** The first graph is higher. Split at 1 to treat 0 and ∞ independently. H(x) = 2(√x − √(x + 1)) is a primitive of the difference; H(0⁺) = −2, and H(x) = −2/(√x + √(x + 1)) → 0 as x → ∞. A = (H(1) + 2) + (0 − H(1)) = 2. See `infinite-region-areas.md`.

## Q034
**Status:** active
**Type:** true-false
**Difficulty:** intermediate
**Topic:** infinite-region-areas
**Focus Area:** infinite region whose area is infinite
**Question:** True or false: the region between y = 1/x and y = 1/x² for x ≥ 1 has finite area, since both curves approach 0.
**Answer:** False. ∫₁^∞ (1/x − 1/x²) dx diverges, since ∫₁ᴿ dx/x → ∞ while ∫₁ᴿ dx/x² → 1. The area is infinite. See `infinite-region-areas.md`.

## Q035
**Status:** active
**Type:** short-answer
**Difficulty:** intermediate
**Topic:** comparison-test
**Focus Area:** choosing a bound and direction
**Question:** Use the comparison test to decide whether each converges, stating your bound: (a) ∫₁^∞ (3 + cos x)/√x dx (b) ∫₁^∞ e^{−2x²} dx
**Answer:** (a) 3 + cos x ≥ 2, so (3 + cos x)/√x ≥ 2/√x > 0, and ∫₁^∞ x^{−1/2} dx diverges (p = 1/2 ≤ 1): diverges. (b) For x ≥ 1, x² ≥ x so e^{−2x²} ≤ e^{−2x}, and ∫₁^∞ e^{−2x} dx = e^{−2}/2 converges: converges. See `comparison-test.md`.

## Q036
**Status:** active
**Type:** conceptual
**Difficulty:** intermediate
**Topic:** comparison-test
**Focus Area:** an upper bound by a divergent integral
**Question:** A student argues that ∫ₑ^∞ dx/(x ln x) converges because 1/(x ln x) ≤ 1/x for x ≥ e. What is wrong with this argument?
**Answer:** The bound 1/x has a divergent integral, and an upper bound by a divergent integral gives no conclusion. To prove convergence you need an upper bound whose integral converges. In fact ∫ₑ^∞ dx/(x ln x) diverges. See `comparison-test.md`.
