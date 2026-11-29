### Essential Formulas

**Chain Rule for Exponential Functions:**

$$\frac{d}{dt}\left(N_0 e^{kt}\right) = N_0 e^{kt} \cdot k$$

**Inverse Relationship Between Exponential and Natural Logarithm:**

$$e^u = 2 \iff u = \ln 2$$

---

### Problem Statement

**Problem 7. Exponential Growth**

Assume the model

$$N(t) = N_0 e^{kt}, \qquad k > 0.$$

1. Verify by differentiation that the model satisfies the relation $N'(t) = k N(t)$.
2. Find the population doubling time.
3. Explain why the doubling time does not depend on $N_0$.

> **Why this problem:** it shows the connection between the exponential function and a growth rate proportional to the current value, without introducing a separate technique for solving differential equations.

---

### Solution

**1. Verify by differentiation that $N'(t) = k N(t)$**

Differentiate $N(t) = N_0 e^{kt}$ with respect to $t$ (treating $N_0$ and $k$ as constants) using the chain rule:

$$\begin{aligned} N'(t) &= N_0 \cdot \frac{d}{dt}\left(e^{kt}\right) \\ &= N_0 \cdot e^{kt} \cdot \frac{d}{dt}(kt) \\ &= N_0 e^{kt} \cdot k \\ &= k \left(N_0 e^{kt}\right) \\ &= k N(t) \end{aligned}$$

Thus $N(t)$ satisfies the differential equation $N'(t) = k N(t)$ for all $t$.

**2. Find the population doubling time $T_2$**

Assuming $N_0 > 0$, the doubling time $T_2$ is the elapsed time at which the population reaches twice its initial size, $N(T_2) = 2 N_0$:

$$N_0 e^{k T_2} = 2 N_0$$

Divide both sides by $N_0 \neq 0$:

$$e^{k T_2} = 2$$

Take the natural logarithm of both sides and divide by $k > 0$:

$$k T_2 = \ln 2 \implies T_2 = \frac{\ln 2}{k}$$

**3. Explain why the doubling time does not depend on $N_0$**

* **Algebraic reason:** $N_0$ appears purely as a multiplicative scaling factor in $N(t) = N_0 e^{kt}$, so it cancels completely from both sides of $N_0 e^{k T_2} = 2 N_0$, leaving the ratio condition $e^{k T_2} = 2$.
* **Mechanistic reason:** Because the instantaneous growth rate $N'(t) = k N(t)$ is directly proportional to the current population size, a population that is twice as large also grows twice as fast at every moment. Every individual contributes the same per-capita growth rate $k$, so the time required for *any* starting population to multiply by $2$ (or by any fixed factor) depends solely on $k$, not on the initial count $N_0$.

---

### Final Answer

1. **Verification:** $N'(t) = N_0 e^{kt} \cdot k = k N(t)$.
2. **Doubling time:** $T_2 = \frac{\ln 2}{k}$.
3. **Independence from $N_0$:** $N_0$ cancels out of $N_0 e^{k T_2} = 2 N_0$ because per-capita growth rate $k$ is constant—a larger initial population grows proportionally faster.
