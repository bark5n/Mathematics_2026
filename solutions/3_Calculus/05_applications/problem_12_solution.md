### Essential Formulas

**Constrained Area Optimization:**
* Budget constraint: $C_{\mathrm{total}}(x, y) = B$
* Objective function: $A(x) = x \cdot y(x)$

---

### Problem Statement

**Problem 12. Complete Model and Computer Verification**

A museum wants to create a rectangular exhibition room next to an existing straight wall. The side along the wall does not need to be built. The remaining three sides are to be constructed to two different standards: the two sides perpendicular to the wall cost $300\,\mathrm{PLN/m}$ each, while the side parallel to the wall costs $500\,\mathrm{PLN/m}$. The budget is $30\,000\,\mathrm{PLN}$.

Build a model that maximizes the area of the room and prepare a complete analysis containing:

- definition of variables and units,
- mathematical model,
- domain resulting from the problem statement,
- computation of the derivative,
- determination and verification of the optimum,
- interpretation of the result,
- graph of the objective function,
- numerical verification of several values near the optimum found.

Finally, indicate which part of the solution required modeling the problem and which part was only the execution of the calculation. Produce the graph and computer calculations only after completing the mathematical solution, and treat them as verification.

> **Why this problem:** it checks full transfer to a new problem with unequal side costs and integrates the process from model construction to independent verification.

---

### Solution

**1. Definition of Variables and Units**

* Let $x$ be the length (in $\mathrm{m}$) of each of the two walls **perpendicular** to the existing museum wall (cost: $300\,\mathrm{PLN/m}$).
* Let $y$ be the length (in $\mathrm{m}$) of the single wall **parallel** to the existing museum wall (cost: $500\,\mathrm{PLN/m}$).
* Let $A$ be the floor area (in $\mathrm{m}^2$) of the rectangular exhibition room.

```text
  ===========================================  Existing Museum Wall (0 PLN)
         |                           |
   x (m) |       Area A = x y        | x (m)   (300 PLN/m each)
         |                           |
         +---------------------------+
                     y (m)                     (500 PLN/m)
```

**2. Mathematical Model**

* **Budget constraint:** Using the full $30\,000\,\mathrm{PLN}$ budget to maximize area:
  $$2(300x) + 500y = 30000 \implies 600x + 500y = 30000$$
  Divide by $100$ and express $y$ in terms of $x$:
  $$6x + 5y = 300 \implies y = \frac{300 - 6x}{5} = 60 - 1.2x$$
* **Objective function (Area):**
  $$A(x) = x y = x(60 - 1.2x) = 60x - 1.2x^2 \qquad (\mathrm{in\ m}^2)$$

**3. Domain Resulting from the Problem Statement**

Both physical dimensions of the room must be strictly positive:

$$x > 0 \qquad \mathrm{and} \qquad y = 60 - 1.2x > 0 \iff 1.2x < 60 \iff x < 50$$

Hence the physically meaningful domain is:

$$D_A = (0, 50) \quad (\mathrm{in\ m})$$

**4. Computation of the Derivative**

Differentiate $A(x) = 60x - 1.2x^2$ with respect to $x$:

$$A'(x) = 60 - 2.4x$$

**5. Determination and Verification of the Optimum**

Set $A'(x) = 0$:

$$60 - 2.4x = 0 \implies x = \frac{60}{2.4} = \frac{600}{24} = 25\,\mathrm{m} \in (0, 50)$$

Compute the corresponding parallel side $y$ and maximum area $A(25)$:

$$y = 60 - 1.2(25) = 60 - 30 = 30\,\mathrm{m}$$

$$A(25) = 25 \times 30 = 750\,\mathrm{m}^2$$

**Verification of maximum:**
* **Second derivative:** $A''(x) = -2.4 < 0$ for all $x \in (0, 50)$, so $A(x)$ is strictly concave across the entire domain.
* **First derivative sign:** $A'(x) = 2.4(25 - x) > 0$ on $(0, 25)$ and $A'(x) < 0$ on $(25, 50)$, proving $x = 25\,\mathrm{m}$ yields the **unique global maximum**.

**6. Interpretation of the Result**

To obtain the largest possible exhibition room ($750\,\mathrm{m}^2$) within the $30\,000\,\mathrm{PLN}$ budget, the museum should build the two perpendicular walls of length **$25\,\mathrm{m}$** each and the parallel wall of length **$30\,\mathrm{m}$**. Notice how the budget splits equally between the two cost directions:
* Cost of the two perpendicular walls: $2 \times 25\,\mathrm{m} \times 300\,\mathrm{PLN/m} = 15\,000\,\mathrm{PLN}$ ($50\%$ of budget).
* Cost of the parallel wall: $30\,\mathrm{m} \times 500\,\mathrm{PLN/m} = 15\,000\,\mathrm{PLN}$ ($50\%$ of budget).

**7. Graph of the Objective Function $A(x) = 60x - 1.2x^2$ on $(0, 50)$**

```text
      A(x) [m^2] ^
                 |
             750 + - - - - - - - - - * - - - - - - - - -  Global Max (25, 750)
                 |               . ' | ' .
             600 +           . '     |     ' .
                 |         .'        |        '.
             400 +       .'          |          '.
                 |     .'            |            '.
             200 +   .'              |              '.
                 | .'                |                '.
               0 +o------------------+------------------o--> x [m]
                 0                  25                 50
```

**8. Numerical Verification Near the Optimum ($x = 25\,\mathrm{m}$)**

Evaluating $A(x) = x(60 - 1.2x)$ and checking budget usage $600x + 500y$ at points around $x = 25\,\mathrm{m}$:

| Perpendicular Side $x$ ($\mathrm{m}$) | Parallel Side $y = 60 - 1.2x$ ($\mathrm{m}$) | Total Cost $600x + 500y$ ($\mathrm{PLN}$) | Room Area $A(x) = xy$ ($\mathrm{m}^2$) | Difference from Max $A(x) - 750$ |
| :--- | :--- | :--- | :--- | :--- |
| $20$ | $36.0$ | $30\,000$ | $720.00$ | $-30.00$ |
| $23$ | $32.4$ | $30\,000$ | $745.20$ | $-4.80$ |
| $24$ | $31.2$ | $30\,000$ | $748.80$ | $-1.20$ |
| **$25$** | **$30.0$** | **$30\,000$** | **$750.00$** | **$0.00$ (Optimum)** |
| $26$ | $28.8$ | $30\,000$ | $748.80$ | $-1.20$ |
| $27$ | $27.6$ | $30\,000$ | $745.20$ | $-4.80$ |
| $30$ | $24.0$ | $30\,000$ | $720.00$ | $-30.00$ |

Every tested perturbation around $x = 25\,\mathrm{m}$ yields a strictly smaller area, independently confirming the analytical maximum.

**9. Separation Between Modeling and Calculation**

* **Modeling steps (translating reality into mathematics):** Choosing variables $x, y$ with units ($\mathrm{m}$), recognizing that the existing wall has zero construction cost, translating the unit prices ($300$ and $500\,\mathrm{PLN/m}$) and $30\,000\,\mathrm{PLN}$ limit into $600x + 500y = 30000$, formulating the area objective $A(x) = x(60 - 1.2x)$, imposing the physical positivity domain $(0, 50)$, and interpreting $(25\,\mathrm{m}, 30\,\mathrm{m})$ back into room dimensions and budget allocation.
* **Pure calculation steps (routine execution):** Differentiating $A'(x) = 60 - 2.4x$, solving $60 - 2.4x = 0 \implies x = 25$, checking $A''(25) = -2.4 < 0$, and computing the verification table values.

---

### Final Answer

1. **Variables and model:** $x$ = perpendicular side ($\mathrm{m}$), $y$ = parallel side ($\mathrm{m}$); $A(x) = x(60 - 1.2x) = 60x - 1.2x^2$ on domain $D_A = (0, 50)$.
2. **Optimal dimensions and area:** Perpendicular sides **$25\,\mathrm{m}$** each, parallel side **$30\,\mathrm{m}$**, giving maximum area **$750\,\mathrm{m}^2$** (verified by $A''(25) = -2.4 < 0$ and numerical checks).
