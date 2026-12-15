### Problem 6. A Logarithmic Function

Analyze the domain, zero, and monotonicity of

$$f(x)=\ln x-x+1.$$

Explain why the analysis must begin with the domain.

#### Solution 6

- **Domain:** The logarithm $\ln x$ is defined only for $x > 0$, so

$$D_f = (0, \infty)$$

- **Monotonicity:** Differentiate on $(0, \infty)$:

$$f'(x) = \frac{1}{x} - 1 = \frac{1-x}{x}$$

Since $x > 0$ on $D_f$, the sign of $f'(x)$ is determined by $1-x$:
  - On $(0, 1)$: $f'(x) > 0$, so $f$ is strictly increasing.
  - On $(1, \infty)$: $f'(x) < 0$, so $f$ is strictly decreasing.

- **Zero:** At $x=1$, $f$ attains its unique global maximum with value

$$f(1) = \ln 1 - 1 + 1 = 0$$

Because $f$ strictly increases to $0$ on $(0,1)$ and strictly decreases from $0$ on $(1,\infty)$, $x=1$ is the unique zero of $f$.

**Why the analysis must begin with the domain:** The algebraic formula for $f'(x) = \frac{1-x}{x}$ is defined for $x < 0$, where $f$ itself does not exist. Without restricting to $D_f = (0,\infty)$ first, one would falsely include negative intervals in the sign chart and monotonicity analysis.

---
