### Problem 12. Several Rules at Once

For

$$
f(x)=(x^2+1)^3e^x
$$

compute the derivative. Before calculating, write down a plan: which rule applies to the whole expression and which rule applies to one of its factors. Finally, organize the result by factoring out common factors.

#### Solution 12

**Plan:**

1. The overall structure is a product of two functions, $u(x) = (x^2+1)^3$ and $v(x) = e^x$, so apply the **product rule** first.
2. When computing $u'(x)$, apply the **chain rule** to the composite factor $(x^2+1)^3$.

**Calculation:**

$$
\begin{aligned}
f'(x) &= \bigl((x^2+1)^3\bigr)' e^x + (x^2+1)^3 (e^x)' \\
&= 3(x^2+1)^2 (2x) e^x + (x^2+1)^3 e^x \\
&= 6x(x^2+1)^2 e^x + (x^2+1)^3 e^x
\end{aligned}
$$

Factor out the common factor $(x^2+1)^2 e^x$:

$$
\begin{aligned}
f'(x) &= (x^2+1)^2 e^x \bigl(6x + (x^2+1)\bigr) \\
&= (x^2+1)^2 (x^2+6x+1) e^x
\end{aligned}
$$

---
