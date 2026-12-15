### Problem 1. A Cubic Polynomial

Analyze the monotonicity and extrema of

$$f(x)=x^3-3x^2+2.$$

Sketch the graph based on the results and mark the critical points.

#### Solution 1

The domain is $\mathbb{R}$. Compute the first derivative:

$$f'(x) = 3x^2 - 6x = 3x(x-2)$$

Setting $f'(x) = 0$ gives the critical points $x=0$ and $x=2$.

- For $x \in (-\infty, 0)$: $f'(x) > 0$, so $f$ is strictly increasing.
- For $x \in (0, 2)$: $f'(x) < 0$, so $f$ is strictly decreasing.
- For $x \in (2, \infty)$: $f'(x) > 0$, so $f$ is strictly increasing.

**Extrema:**

- Local maximum at $x=0$ with value $f(0) = 2$.
- Local minimum at $x=2$ with value $f(2) = 2^3 - 3(2)^2 + 2 = -2$.

```text
          y
          ^
        2 +    * (0,2) local max
          |   / \
          |  /   \
    ------+-------+------> x
          | /     \   2
          |/       \ /
       -2 +         * (2,-2) local min
```

---
