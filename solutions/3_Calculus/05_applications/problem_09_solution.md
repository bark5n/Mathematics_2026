### Essential Formulas

**Volume and Surface Area of a Right Circular Cylinder (radius $r$, height $h$):**

$$
V = \pi r^2 h, \qquad S = 2\pi r^2 + 2\pi r h
$$

---

### Problem Statement

**Problem 9. Minimizing the Material Used for a Can**

A closed cylinder has fixed volume $V$.

1. Write the volume constraint.
2. Eliminate one of the variables.
3. Express the surface area as a function of the radius $r$.
4. Find the relation between the height $h$ and the radius $r$ for which the material usage is minimal.

Interpret the obtained relation geometrically.

> **Why this problem:** it requires independent reduction of a problem with two variables to one objective function and control of the geometric constraint.

---

### Solution

**1. Write the volume constraint**

Let $r > 0$ be the base radius and $h > 0$ be the height of the closed cylinder. The fixed volume $V > 0$ gives the constraint:

$$
\pi r^2 h = V
$$

**2. Eliminate the height $h$**

Solve the volume constraint for $h$ in terms of $r$ and the constant $V$:

$$
h = \frac{V}{\pi r^2}
$$

**3. Express the total surface area $S(r)$ as a function of $r$**

A closed cylinder consists of two circular lids (each of area $\pi r^2$) and one lateral cylindrical wall (of area $2\pi r h$). Substituting $h = \frac{V}{\pi r^2}$:

$$
\begin{aligned}
S(r) &= 2\pi r^2 + 2\pi r \left(\frac{V}{\pi r^2}\right) \\
     &= 2\pi r^2 + \frac{2V}{r} \qquad (r > 0)
\end{aligned}
$$

**4. Find the relation between $h$ and $r$ that minimizes material usage**

Differentiate $S(r) = 2\pi r^2 + 2V r^{-1}$ with respect to $r > 0$:

$$
S'(r) = 4\pi r - \frac{2V}{r^2} = \frac{4\pi r^3 - 2V}{r^2}
$$

Set $S'(r) = 0$:

$$
4\pi r^3 - 2V = 0 \implies V = 2\pi r^3 \implies r = \sqrt[3]{\frac{V}{2\pi}}
$$

**Verify that this gives a global minimum:**
Compute the second derivative:

$$
S''(r) = 4\pi + \frac{4V}{r^3}
$$

Since $r > 0$ and $V > 0$, we have $S''(r) > 0$ on the entire domain $(0, +\infty)$ (and $S(r) \to +\infty$ as $r \to 0^+$ and as $r \to +\infty$). Thus $r = \sqrt[3]{\frac{V}{2\pi}}$ gives the **unique global minimum** of surface area.

Substitute $V = 2\pi r^3$ back into $h = \frac{V}{\pi r^2}$ to find the optimal relation between $h$ and $r$:

$$
h = \frac{2\pi r^3}{\pi r^2} = 2r
$$

**Geometric interpretation:**
Because $2r = d$ is the diameter of the circular base, the condition $h = 2r$ means that **the height of the can equals its base diameter**. Viewed in cross-section along its central axis, the optimal cylindrical can fits snugly inside a **square** of side length $h = 2r$.

---

### Final Answer

1. **Volume constraint:** $\pi r^2 h = V$.
2. **Eliminated variable:** $h = \frac{V}{\pi r^2}$.
3. **Surface area function:** $S(r) = 2\pi r^2 + \frac{2V}{r}$ ($r > 0$).
4. **Optimal relation and interpretation:** $h = 2r$; the cylinder's height equals its base diameter (a square axial cross-section).
