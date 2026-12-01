### Essential Formulas

**Pythagorean Theorem:**

$$L_{\mathrm{water}} = \sqrt{w^2 + x^2}$$

**Total Cost Model:**

$$C(x) = c_{\mathrm{water}} L_{\mathrm{water}}(x) + c_{\mathrm{land}} L_{\mathrm{land}}(x)$$

---

### Problem Statement

**Problem 10. A Cable Through Water and Land**

Point $A$ lies on one bank of a river of width $100\,\mathrm{m}$, and point $B$ lies on the other bank, $500\,\mathrm{m}$ along the bank from the point directly opposite $A$.

The cost per meter of cable underwater is twice the cost per meter of cable on land.

Build a cost function depending on the point where the cable comes out of the water, determine the domain, and find the solution that minimizes the cost.

> **Why this problem:** it checks whether the student can independently translate a spatial description and two different costs into a single function to be optimized.

---

### Solution

**Step 1: Set up coordinates, geometry, and the cost function**

Let $O$ be the point on the opposite bank directly across from $A$ (so $AO = 100\,\mathrm{m}$ perpendicular to the river), and let $P$ be the point along that bank where the cable emerges from the water, at distance $x\,\mathrm{m}$ from $O$ toward $B$:

```text
       O <------- x -------> P <--------- 500 - x ---------> B  (Land bank)
       |                   .'  ==============================
  100m |                .'       Land cable: (500 - x) m
       |             .'  Water cable: sqrt(100^2 + x^2) m
       A ----------'------------------------------------------- (Opposite bank)
```

* **Underwater cable length ($AP$):** By the Pythagorean theorem on $\triangle AOP$:
  $$
  L_{\mathrm{water}}(x) = \sqrt{100^2 + x^2} = \sqrt{10000 + x^2}\,\mathrm{m}
  $$
* **On-land cable length ($PB$):**
  $$
  L_{\mathrm{land}}(x) = 500 - x\,\mathrm{m}
  $$
* **Total cost function $C(x)$:** Let $k > 0$ be the cost per meter on land (in currency units per meter), so the cost per meter underwater is $2k$:
  $$
  C(x) = 2k\sqrt{10000 + x^2} + k(500 - x) = k\left(2\sqrt{10000 + x^2} + 500 - x\right)
  $$

**Step 2: Determine the domain**

The landing point $P$ can lie anywhere between $O$ ($x = 0$, straight across the river) and $B$ ($x = 500$, all underwater directly to $B$), giving the closed physical domain:

$$
D_C = [0, 500] \quad (\mathrm{in\ m})
$$

**Step 3: Differentiate $C(x)$ and find the critical point**

Differentiate $C(x)$ with respect to $x \in (0, 500)$:

$$
\begin{aligned}
C'(x) &= k\left(2 \cdot \frac{2x}{2\sqrt{10000 + x^2}} - 1\right) \\
      &= k\left(\frac{2x}{\sqrt{10000 + x^2}} - 1\right)
\end{aligned}
$$

Set $C'(x) = 0$ (since $k > 0$):

$$
\frac{2x}{\sqrt{10000 + x^2}} - 1 = 0 \implies 2x = \sqrt{10000 + x^2}
$$

Since $x \ge 0$, square both sides:

$$
4x^2 = 10000 + x^2 \implies 3x^2 = 10000 \implies x^2 = \frac{10000}{3} \implies x = \frac{100}{\sqrt{3}} = \frac{100\sqrt{3}}{3}\,\mathrm{m} \approx 57.74\,\mathrm{m}
$$

Note that $x = \frac{100}{\sqrt{3}} \approx 57.74 \in (0, 500)$.

**Step 4: Verify that $x = \frac{100}{\sqrt{3}}$ yields the global minimum**

Compare $C(x)$ at the critical point and both endpoints of $[0, 500]$:
* **At $x = 0$:** $C(0) = k(2\sqrt{10000} + 500) = k(200 + 500) = 700k$.
* **At $x = \frac{100}{\sqrt{3}}$:**
  $$
  \sqrt{10000 + \frac{10000}{3}} = \sqrt{\frac{40000}{3}} = \frac{200}{\sqrt{3}}
  $$
  $$
  C\left(\frac{100}{\sqrt{3}}\right) = k\left(2 \cdot \frac{200}{\sqrt{3}} + 500 - \frac{100}{\sqrt{3}}\right) = k\left(500 + \frac{300}{\sqrt{3}}\right) = k\left(500 + 100\sqrt{3}\right) \approx 673.21k
  $$
* **At $x = 500$:** $C(500) = k\left(2\sqrt{10000 + 250000} + 0\right) = 200\sqrt{26}\,k \approx 1019.80k$.

Since $673.21k < 700k < 1019.80k$ (and $C''(x) = \frac{20000k}{(10000 + x^2)^{3/2}} > 0$ everywhere), the cost is minimized when the cable emerges from the water at $x = \frac{100}{\sqrt{3}}\,\mathrm{m} \approx 57.74\,\mathrm{m}$ downstream from $O$ (leaving $500 - \frac{100}{\sqrt{3}} \approx 442.26\,\mathrm{m}$ of cable on land).

---

### Final Answer

1. **Cost function:** $C(x) = k\left(2\sqrt{10000 + x^2} + 500 - x\right)$, where $x$ is the distance along the bank from the point opposite $A$ and $k > 0$ is the land cost per meter.
2. **Domain:** $D_C = [0, 500]$ ($\mathrm{m}$).
3. **Optimal landing point:** $x = \frac{100}{\sqrt{3}}\,\mathrm{m} \approx 57.74\,\mathrm{m}$ from the point directly opposite $A$ (minimum cost $k(500 + 100\sqrt{3}) \approx 673.21k$).
