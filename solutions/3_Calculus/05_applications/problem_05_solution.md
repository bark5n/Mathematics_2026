### Essential Formulas

**Displacement vs. Total Distance Traveled:**
For a particle moving with continuous velocity $v(t)$ over $[a, b]$:

$$
\Delta s = \int_a^b v(t) \, dt \quad (\mathrm{displacement}), \qquad d = \int_a^b |v(t)| \, dt \quad (\mathrm{total\ distance\ traveled})
$$

---

### Problem Statement

**Problem 5. Distance from Velocity**

The velocity of a car during the first five seconds is described by the function

$$
v(t) = 4t + 2 \quad [\mathrm{m/s}].
$$

Compute the distance traveled and explain why the integral of velocity gives the change in position.

Then answer what would have to be changed in the reasoning if the velocity also took negative values.

> **Why this problem:** it connects the integral with accumulation and distinguishes displacement from the actual distance traveled.

---

### Solution

**Step 1: Verify the sign of $v(t)$ on $[0, 5]$ and compute the distance traveled**

For all $t \in [0, 5]$, $v(t) = 4t + 2 \ge 2 > 0$, meaning the car moves strictly forward throughout the entire five-second interval. Therefore, distance traveled equals net displacement:

$$
\begin{aligned}
d &= \int_0^5 (4t + 2) \, dt \\
  &= \left[ 2t^2 + 2t \right]_0^5 \\
  &= \big(2(5)^2 + 2(5)\big) - \big(2(0)^2 + 2(0)\big) \\
  &= (50 + 10) - 0 \\
  &= 60\,\mathrm{m}
\end{aligned}
$$

**Step 2: Explain why the integral of velocity gives the change in position**

1. **Fundamental Theorem of Calculus viewpoint:** Velocity is the derivative of position ($s'(t) = v(t)$). By the Fundamental Theorem of Calculus, integrating the derivative $s'(t)$ from $t = a$ to $t = b$ recovers the net change in position (displacement):
   $$
   \int_a^b v(t) \, dt = \int_a^b s'(t) \, dt = s(b) - s(a) = \Delta s
   $$
2. **Riemann-sum (accumulation) viewpoint:** Partitioning $[0, 5]$ into tiny subintervals of duration $\Delta t$, the car moves at an approximately constant velocity $v(t_i)$ during the $i$-th subinterval, covering an incremental displacement $\Delta s_i \approx v(t_i)\,\Delta t$. Summing these tiny displacements and taking the limit as $\Delta t \to 0$ yields the definite integral $\int_0^5 v(t)\,dt$ as the total accumulated change in position.

**Step 3: Explain what changes if velocity also took negative values**

If $v(t)$ took negative values during part of $[a, b]$, the car would reverse direction and move backward on intervals where $v(t) < 0$:
* The plain integral $\int_a^b v(t) \, dt = s(b) - s(a)$ would compute only **net displacement** (final position minus initial position), where backward motion cancels out forward motion.
* To find the **actual distance traveled** (odometer reading), we must integrate speed $|v(t)|$ instead of velocity $v(t)$:
  $$
  d = \int_a^b |v(t)| \, dt
  $$
  Practically, we must find all times where $v(t) = 0$, split $[a, b]$ at those sign-change points, and integrate $-v(t)$ on intervals where $v(t) < 0$ and $+v(t)$ on intervals where $v(t) > 0$.

---

### Final Answer

1. **Distance traveled:** $60\,\mathrm{m}$.
2. **Why the integral gives change in position:** Velocity is $s'(t)$, so $\int_0^5 v(t)\,dt = s(5) - s(0)$ sums all infinitesimal displacements $v(t)\,dt$.
3. **If velocity takes negative values:** The plain integral gives net displacement with cancellation, so total distance requires integrating $|v(t)|$ by splitting the interval wherever $v(t)$ changes sign.
