### Problem 4. A Quotient and Domain Control

For

$$
f(x)=\frac{x^2+1}{x-1}
$$

determine the domain, compute the derivative, simplify the result, and explain why the restriction $x\neq1$ remains important.

#### Solution 4

- **Domain:** The denominator vanishes at $x=1$, so

$$
D_f = \mathbb{R} \setminus \{1\}
$$

- **Derivative:** Apply the quotient rule $\left(\frac{u}{v}\right)' = \frac{u'v - uv'}{v^2}$ with $u(x)=x^2+1$ and $v(x)=x-1$:

$$
\begin{aligned}
f'(x) &= \frac{(2x)(x-1) - (x^2+1)(1)}{(x-1)^2} \\
&= \frac{2x^2 - 2x - x^2 - 1}{(x-1)^2} \\
&= \frac{x^2 - 2x - 1}{(x-1)^2}
\end{aligned}
$$

- **Role of $x \neq 1$:** The restriction remains necessary because $f$ is undefined at $x=1$. Moreover, evaluating the numerator at $x=1$ gives $1^2+1=2 \neq 0$, so the factor $x-1$ does not cancel and the function has a vertical asymptote at $x=1$. The denominator $(x-1)^2$ of $f'(x)$ is also zero at $x=1$, and a function cannot be differentiable at a point outside its domain.

---
