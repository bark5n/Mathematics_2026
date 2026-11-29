### Essential Formulas

**Total Accumulated Quantity from a Rate Function:**

$$
Q = \int_a^b r(t) \, dt
$$

**Average Rate Over $[a, b]$:**

$$
r_{\mathrm{avg}} = \frac{1}{b - a} \int_a^b r(t) \, dt
$$

---

### Problem Statement

**Problem 8. Number of Requests Handled by a Server**

The rate at which requests arrive at a server during the first 5 minutes is described by the function

$$
r(t) = 100 + 20t \quad [\mathrm{requests/min}], \qquad 0 \le t \le 5.
$$

1. Compute the total number of requests that arrived during this time.
2. Compute the average rate of incoming requests over this interval.
3. Compare the average rate with the values $r(0)$ and $r(5)$.

> **Why this problem:** it shows the integral as summation of a varying rate in an example directly related to computer science.

---

### Solution

**1. Compute the total number of requests during $[0, 5]$**

Integrate the arrival rate $r(t) = 100 + 20t$ from $t = 0$ to $t = 5$:

$$
\begin{aligned}
N &= \int_0^5 (100 + 20t) \, dt \\
  &= \left[ 100t + 10t^2 \right]_0^5 \\
  &= \big(100(5) + 10(5)^2\big) - (0 + 0) \\
  &= 500 + 250 \\
  &= 750\,\mathrm{requests}
\end{aligned}
$$

**2. Compute the average rate of incoming requests over $[0, 5]$**

Divide the total number of requests ($750$) by the elapsed duration ($5 - 0 = 5\,\mathrm{min}$):

$$
r_{\mathrm{avg}} = \frac{1}{5 - 0} \int_0^5 r(t) \, dt = \frac{750}{5} = 150\,\mathrm{requests/min}
$$

**3. Compare the average rate with $r(0)$ and $r(5)$**

Evaluate $r(t)$ at the endpoints of $[0, 5]$:
* **Initial rate ($t = 0$):** $r(0) = 100 + 20(0) = 100\,\mathrm{requests/min}$.
* **Final rate ($t = 5$):** $r(5) = 100 + 20(5) = 200\,\mathrm{requests/min}$.

**Comparison:**

$$
r(0) = 100 < r_{\mathrm{avg}} = 150 < r(5) = 200
$$

Because $r(t) = 100 + 20t$ is a **linear** function of time, its average value over $[0, 5]$ equals the exact arithmetic midpoint of its initial and final rates:

$$
\frac{r(0) + r(5)}{2} = \frac{100 + 200}{2} = 150\,\mathrm{requests/min} = r_{\mathrm{avg}}
$$

(attained at the midpoint time $t = 2.5\,\mathrm{min}$).

---

### Final Answer

1. **Total requests:** $750\,\mathrm{requests}$.
2. **Average arrival rate:** $150\,\mathrm{requests/min}$.
3. **Comparison:** $r(0) = 100 < r_{\mathrm{avg}} = 150 < r(5) = 200$; because $r(t)$ is linear, $r_{\mathrm{avg}}$ equals the arithmetic mean $\frac{r(0) + r(5)}{2}$.
