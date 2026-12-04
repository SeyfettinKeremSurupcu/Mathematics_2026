### Problem 9. A Logarithm and the Chain Rule

For

$$
f(x)=\ln(x^2+1)
$$

compute the derivative. Then determine the sign of $f'(x)$ for $x<0$, $x=0$, and $x>0$, and describe qualitatively how the function behaves around zero.

#### Solution 9

Since $x^2+1 > 0$ for all $x \in \mathbb{R}$, the function is defined everywhere. By the chain rule:

$$
f'(x) = \frac{1}{x^2+1}\cdot 2x = \frac{2x}{x^2+1}
$$

Because the denominator $x^2+1$ is always strictly positive, the sign of $f'(x)$ matches the sign of $2x$:

- For $x < 0$: $f'(x) < 0$ ($f$ is strictly decreasing).
- For $x = 0$: $f'(0) = 0$ (horizontal tangent).
- For $x > 0$: $f'(x) > 0$ ($f$ is strictly increasing).

**Behavior around zero:** As $x$ passes through $0$ from left to right, $f(x)$ decreases to $f(0) = \ln 1 = 0$ and then increases, forming a smooth local (and global) minimum at $(0,0)$.

---
