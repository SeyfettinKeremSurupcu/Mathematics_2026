### Problem 5. The Chain Rule as Working Through Layers

For

$$
f(x)=(3x^2-2x+1)^5
$$

identify the inner and outer functions, compute their derivatives, and combine the result according to the chain rule. Explain the origin of the additional factor.

#### Solution 5

- **Inner function:** $u(x) = 3x^2 - 2x + 1$, with derivative $u'(x) = 6x - 2$.
- **Outer function:** $g(u) = u^5$, with derivative $g'(u) = 5u^4$.

Combine using the chain rule $f'(x) = g'(u(x)) \cdot u'(x)$:

$$
\begin{aligned}
f'(x) &= 5(3x^2-2x+1)^4 (6x-2) \\
&= 10(3x-1)(3x^2-2x+1)^4
\end{aligned}
$$

**Origin of the additional factor:** The outer derivative $5u^4$ measures the rate of change of $f$ with respect to $u$, not with respect to $x$. Multiplying by $u'(x) = 6x-2$ converts this into the rate of change with respect to $x$, accounting for how fast the inner expression itself changes as $x$ varies.

---
