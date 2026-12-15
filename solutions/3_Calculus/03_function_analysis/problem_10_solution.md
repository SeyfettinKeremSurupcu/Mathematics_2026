### Problem 10. Complete Function Analysis

Perform a complete analysis of

$$f(x)=\frac{x}{x^2+1}.$$

Include the domain, symmetry, zeros, limits, monotonicity, extrema, and convexity. Finally, produce a sketch based only on this information.

#### Solution 10

- **Domain:** $x^2+1 > 0$ for all $x \in \mathbb{R}$, so $D_f = \mathbb{R}$.
- **Symmetry:** $f(-x) = \frac{-x}{(-x)^2+1} = -f(x)$, so $f$ is an odd function (symmetric about the origin).
- **Zero:** $f(x) = 0 \iff x = 0$.
- **Limits and asymptotes:**

$$\lim_{x\to\pm\infty}\frac{x}{x^2+1} = \lim_{x\to\pm\infty}\frac{\frac{1}{x}}{1+\frac{1}{x^2}} = 0$$

The line $y=0$ is a horizontal asymptote at both ends; there are no vertical asymptotes.

- **Monotonicity and extrema:**

$$f'(x) = \frac{1\cdot(x^2+1) - x(2x)}{(x^2+1)^2} = \frac{1-x^2}{(x^2+1)^2}$$

  - $f'(x) < 0$ on $(-\infty, -1)$ and $(1, \infty)$ (strictly decreasing).
  - $f'(x) > 0$ on $(-1, 1)$ (strictly increasing).
  - Global minimum at $\left(-1, -\frac{1}{2}\right)$; global maximum at $\left(1, \frac{1}{2}\right)$.

- **Convexity and inflection points:**

$$f''(x) = \frac{-2x(x^2+1)^2 - (1-x^2)\cdot 2(x^2+1)(2x)}{(x^2+1)^4} = \frac{2x(x^2-3)}{(x^2+1)^3}$$

Zeros of $f''(x)$: $x = -\sqrt{3}$, $x = 0$, $x = \sqrt{3}$.
  - Concave down ($f'' < 0$): on $(-\infty, -\sqrt{3})$ and $(0, \sqrt{3})$.
  - Concave up ($f'' > 0$): on $(-\sqrt{3}, 0)$ and $(\sqrt{3}, \infty)$.
  - Inflection points: $\left(-\sqrt{3}, -\frac{\sqrt{3}}{4}\right)$, $(0,0)$, and $\left(\sqrt{3}, \frac{\sqrt{3}}{4}\right)$.

```text
               y
               ^
       1/2 +   |    * (1, 1/2) max
           |   |  /   o (sqrt(3), sqrt(3)/4)
    -------+---+-/------'-.____---> x
       ____.-' | /   1
    (-sqrt(3)) o/
           | * | (-1, -1/2) min
```

---
