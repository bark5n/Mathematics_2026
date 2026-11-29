### Essential Formulas

**Average Value of a Continuous Function on $[a, b]$:**

$$
f_{\mathrm{avg}} = \frac{1}{b - a} \int_a^b f(x) \, dx
$$

**Mean Value Theorem for Integrals:**
If $f$ is continuous on $[a, b]$, there exists at least one $c \in [a, b]$ such that:

$$
f(c) = \frac{1}{b - a} \int_a^b f(x) \, dx
$$

---

### Problem Statement

**Problem 6. Average Value of a Function**

Compute the average value of the function

$$
f(x) = x^2
$$

on the interval $[0, 3]$.

Find a point $c \in [0, 3]$ for which $f(c)$ is equal to this average value, and interpret the result geometrically.

> **Why this problem:** it gives the integral the interpretation of an average value and connects the numerical result with a level of the function on the graph.

---

### Solution

**Step 1: Compute the average value $f_{\mathrm{avg}}$ on $[0, 3]$**

Using $a = 0$, $b = 3$, and $f(x) = x^2$:

$$
\begin{aligned}
f_{\mathrm{avg}} &= \frac{1}{3 - 0} \int_0^3 x^2 \, dx \\
                 &= \frac{1}{3} \left[ \frac{x^3}{3} \right]_0^3 \\
                 &= \frac{1}{3} \left(\frac{3^3}{3} - \frac{0^3}{3}\right) \\
                 &= \frac{1}{3} (9 - 0) \\
                 &= 3
\end{aligned}
$$

**Step 2: Find $c \in [0, 3]$ such that $f(c) = f_{\mathrm{avg}}$**

Solve $f(c) = 3$:

$$
c^2 = 3 \implies c = \pm \sqrt{3}
$$

Since only the positive root lies inside $[0, 3]$ ($0 < \sqrt{3} \approx 1.732 < 3$), the unique point in $[0, 3]$ is:

$$
c = \sqrt{3}
$$

**Step 3: Interpret the result geometrically**

* **Equal-area rectangle interpretation:** The definite integral $\int_0^3 x^2 \, dx = 9$ represents the area under the parabola $y = x^2$ over $[0, 3]$. Replacing the curved region by a rectangle with the exact same base width ($3 - 0 = 3$) and the exact same area ($9$) requires a constant height of $f_{\mathrm{avg}} = \frac{9}{3} = 3$.
* **Meaning of $c = \sqrt{3}$:** The horizontal line $y = 3$ intersects the parabola $y = x^2$ at $x = \sqrt{3}$. Geometrically, at $x = \sqrt{3}$ the curve crosses its mean height so that the area of the curved region lying *above* the line $y = 3$ on $[\sqrt{3}, 3]$ exactly balances the empty gap *below* the line $y = 3$ on $[0, \sqrt{3}]$.

---

### Final Answer

1. **Average value:** $f_{\mathrm{avg}} = 3$.
2. **Point $c \in [0, 3]$:** $c = \sqrt{3} \approx 1.732$.
3. **Geometric interpretation:** A rectangle of base $3$ and constant height $3$ has the exact same area ($9$) as the region under $y = x^2$ on $[0, 3]$, and the curve crosses this average height at $x = \sqrt{3}$.
