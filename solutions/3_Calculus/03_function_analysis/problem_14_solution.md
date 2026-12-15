### Problem 14. Reconstructing Information from the Derivative

It is known that

$$f'(x)=(x-1)(x+2).$$

Determine the monotonicity and the locations of the extrema, and sketch a possible qualitative shape of the function. Then, for

$$g(x)=\frac{x^3}{3}+\frac{x^2}{2}-2x$$

verify that $g'(x)=(x-1)(x+2)$, and compare the specific graph with the earlier qualitative sketch.

#### Solution 14

**1. Qualitative analysis from $f'(x) = (x-1)(x+2)$:**

The zeros of $f'$ are $x = -2$ and $x = 1$. Since $f'(x) = x^2 + x - 2$ opens upward:

- $f'(x) > 0$ on $(-\infty, -2)$ and $(1, \infty)$ ($f$ is strictly increasing).
- $f'(x) < 0$ on $(-2, 1)$ ($f$ is strictly decreasing).
- Local maximum at $x = -2$; local minimum at $x = 1$.

```text
          y
          ^
       *  |           (local max at x = -2)
      / \ |
     /   \|     /
    ------+----+----> x
    -2    |\ 1 /
          | '*'       (local min at x = 1)
```

**2. Verification for $g(x) = \frac{x^3}{3} + \frac{x^2}{2} - 2x$:**

$$
g'(x) = x^2 + x - 2 = (x-1)(x+2)
$$

**Comparison:** The specific function $g$ has the exact same monotonicity intervals and extremum $x$-coordinates as the qualitative sketch, but fixes the vertical position (constant of integration $C=0$): $g(0)=0$, local maximum $g(-2) = -\frac{8}{3} + 2 + 4 = \frac{10}{3}$, and local minimum $g(1) = \frac{1}{3} + \frac{1}{2} - 2 = -\frac{7}{6}$. Any other antiderivative $g(x) + C$ has the identical shape shifted vertically by $C$.

---
