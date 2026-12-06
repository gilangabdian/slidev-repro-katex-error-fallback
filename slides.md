---
theme: default
---

# Control: Valid LaTeX with `<` and `{{` (works)

Inline inequality: $\frac{a<b}{c}$

Inline nested braces: $\frac{{1+1}}{2}$

---

# Case 1: Invalid LaTeX containing `<` (crashes Vue compiler)

Typo `\fracc` instead of `\frac` (inline):

$\fracc{a<b}{c}$

Same issue in block math:

$$
\fracc{a<b}{c}
$$

---

# Case 2: Invalid LaTeX containing `{{` (crashes Vue compiler)

Typo `\fracc` instead of `\frac` (inline):

$\fracc{{1+}}{2}$

Same issue in block math:

$$
\fracc{{1+}}{2}
$$
