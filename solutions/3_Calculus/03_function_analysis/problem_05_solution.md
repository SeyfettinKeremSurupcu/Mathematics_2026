### Problem 5. An Exponential Function with a Maximum

Analyze the monotonicity and extrema of

$$f(x)=xe^{-x}.$$

Also examine the behavior as $x\to\infty$ and explain how the limit affects the shape of the graph on the right-hand side.

#### Solution 5

The domain is $\mathbb{R}$. Compute the derivative using the product rule:

$$f'(x) = 1\cdot e^{-x} + x(-e^{-x}) = (1-x)e^{-x}$$

Since $e^{-x} > 0$ for all $x \in \mathbb{R}$, the sign of $f'(x)$ matches the sign of $1-x$:

- For $x \in (-\infty, 1)$: $f'(x) > 0$, so $f$ is strictly increasing.
- For $x \in (1, \infty)$: $f'(x) < 0$, so $f$ is strictly decreasing.

**Extremum:** Global maximum at $x=1$ with value

$$f(1) = e^{-1} = \frac{1}{e}$$

**Behavior as $x\to\infty$:**

$$\lim_{x\to\infty} xe^{-x} = \lim_{x\to\infty}\frac{x}{e^x} = 0$$

**Effect on the right-hand side of the graph:** For $x > 1$, the function decreases monotonically while remaining strictly positive ($xe^{-x} > 0$). Because the limit as $x\to\infty$ is $0$, the graph flattens out and approaches the positive $x$-axis ($y=0$) asymptotically from above without ever crossing it.

---
