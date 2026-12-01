### Essential Formulas

**Volume of a Solid of Revolution About the $x$-Axis (Disk Method):**
If $y = f(x) \ge 0$ is continuous on $[a, b]$, rotating the region under $y = f(x)$ around the $x$-axis generates a solid of volume:

$$
V = \pi \int_a^b \big(f(x)\big)^2 \, dx = \int_a^b \pi y^2 \, dx
$$

---

### Problem Statement

**Problem 11. Volume of a Solid of Revolution**

The region under the graph

$$
y = \sqrt{x}, \qquad x \in [0, 4],
$$

is rotated about the $x$-axis.

1. Construct the integral describing the volume using the disk method.
2. Compute the volume.
3. Explain where the factor $\pi y^2$ in the integral comes from.

> **Why this problem:** it teaches how to construct an integral from the geometry of cross-sections instead of applying a volume formula without understanding its origin.

---

### Solution

**1. Construct the volume integral using the disk method**

Rotating the region bounded by $y = \sqrt{x}$, $y = 0$, $x = 0$, and $x = 4$ about the $x$-axis produces a paraboloid opening along the positive $x$-axis from $x = 0$ to $x = 4$. At each position $x \in [0, 4]$, the radius of the cross-section is $r(x) = y = \sqrt{x}$, so the volume integral is:

$$
V = \int_0^4 \pi \left(\sqrt{x}\right)^2 \, dx = \pi \int_0^4 x \, dx
$$

**2. Compute the volume**

Evaluate the definite integral from $0$ to $4$:

$$
\begin{aligned}
V &= \pi \int_0^4 x \, dx \\
  &= \pi \left[ \frac{x^2}{2} \right]_0^4 \\
  &= \pi \left(\frac{4^2}{2} - \frac{0^2}{2}\right) \\
  &= \pi \left(\frac{16}{2} - 0\right) \\
  &= 8\pi \approx 25.13
\end{aligned}
$$

**3. Explain where the factor $\pi y^2$ in the integral comes from**

Slice the solid perpendicular to the $x$-axis (the axis of rotation) at a point $x$ into thin circular disks of infinitesimal thickness $dx$:
* Because the region lies between the $x$-axis ($y = 0$) and the curve $y = f(x)$, rotating a vertical segment of height $y$ around the $x$-axis sweeps out a **circle of radius $r = y$**.
* The cross-sectional area of that circular face is $A(x) = \pi r^2 = \pi y^2$.
* Multiplying the cross-sectional area $\pi y^2$ by the thin slice thickness $dx$ gives the volume element $dV = \pi y^2 \, dx$ of one thin cylinder (disk). Integrating $\int_a^b \pi y^2 \, dx$ sums the volumes of all infinitesimal disks along $[a, b]$.

---

### Final Answer

1. **Volume integral:** $V = \pi \int_0^4 (\sqrt{x})^2 \, dx = \pi \int_0^4 x \, dx$.
2. **Volume value:** $V = 8\pi$.
3. **Origin of $\pi y^2$:** Each perpendicular slice at $x$ is a thin circular disk of radius $r = y$ and thickness $dx$, so its cross-sectional area is $\pi r^2 = \pi y^2$ and its slice volume is $dV = \pi y^2 \, dx$.
