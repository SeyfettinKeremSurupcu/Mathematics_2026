### Exercise 7. Limit at a Point and Canceling a Factor

Compute

$$\lim_{x\to3}\frac{x^2-4x+3}{x-3}.$$

Explain why the value of the function at $x=3$ is not needed to compute the limit.

#### Solution 7

Factor the numerator:

$$x^2-4x+3 = (x-3)(x-1)$$

For $x \neq 3$, cancel the common factor $x-3$:

$$\begin{aligned} \lim_{x\to3}\frac{x^2-4x+3}{x-3} &= \lim_{x\to3}\frac{(x-3)(x-1)}{x-3} \\ &= \lim_{x\to3}(x-1) \\ &= 2 \end{aligned}$$

**Explanation:** The limit as $x\to 3$ examines the behavior of $f(x)$ for values of $x$ arbitrarily close to $3$ with $x \neq 3$. Because $x=3$ is excluded from the limit process, the division by $x-3$ is valid for all relevant points, and the fact that $f(3)$ is undefined does not affect the limit.

---
