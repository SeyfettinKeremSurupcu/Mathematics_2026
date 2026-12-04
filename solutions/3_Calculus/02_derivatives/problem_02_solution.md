### Problem 2. Powers, Roots, and the Domain

For

$$
f(x)=2\sqrt{x}-\frac{3}{x^2}+x^{3/2}
$$

1. rewrite the function using powers,
2. determine the domain,
3. compute the derivative,
4. compare the domain of the function with the domain of its derivative.

#### Solution 2

1. **Power form:**

$$
f(x) = 2x^{1/2} - 3x^{-2} + x^{3/2}
$$

2. **Domain of $f$:** The terms $x^{1/2}$ and $x^{3/2}$ require $x \ge 0$, while $x^{-2}$ requires $x \neq 0$. Combining these conditions gives

$$
D_f = (0, \infty)
$$

3. **Derivative:** Apply the power rule to each term:

$$
\begin{aligned}
f'(x) &= 2\cdot\frac{1}{2}x^{-1/2} - 3(-2)x^{-3} + \frac{3}{2}x^{1/2} \\
&= x^{-1/2} + 6x^{-3} + \frac{3}{2}x^{1/2} \\
&= \frac{1}{\sqrt{x}} + \frac{6}{x^3} + \frac{3}{2}\sqrt{x}
\end{aligned}
$$

4. **Comparison of domains:** The derivative $f'(x)$ requires $x > 0$ for both $\frac{1}{\sqrt{x}}$ and $\frac{6}{x^3}$, so $D_{f'} = (0, \infty)$. In this case, $D_{f'} = D_f$ because $x=0$ was already excluded from $D_f$ by the term $-\frac{3}{x^2}$.

---
