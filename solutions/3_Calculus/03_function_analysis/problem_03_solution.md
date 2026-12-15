### Problem 3. A Rational Function

Analyze the domain, zeros, asymptotes, and monotonicity of

$$f(x)=\frac{x+1}{x-2}.$$

Finally, sketch a graph consistent with all the information obtained.

#### Solution 3

- **Domain:** $D_f = \mathbb{R} \setminus \{2\}$.
- **Zero:** $x+1 = 0 \implies x = -1$. The $y$-intercept is $f(0) = -\frac{1}{2}$.
- **Vertical asymptote:** At $x=2$, the numerator is $2+1=3 \neq 0$, so $x=2$ is a vertical asymptote:

$$\lim_{x\to 2^-}\frac{x+1}{x-2} = -\infty, \qquad \lim_{x\to 2^+}\frac{x+1}{x-2} = +\infty$$

- **Horizontal asymptote:**

$$\lim_{x\to\pm\infty}\frac{x+1}{x-2} = \lim_{x\to\pm\infty}\frac{1+\frac{1}{x}}{1-\frac{2}{x}} = 1$$

The line $y=1$ is a horizontal asymptote.

- **Monotonicity:**

$$f'(x) = \frac{1\cdot(x-2) - (x+1)\cdot 1}{(x-2)^2} = \frac{-3}{(x-2)^2} < 0$$

Since $f'(x) < 0$ for all $x \neq 2$, $f$ is strictly decreasing on $(-\infty, 2)$ and strictly decreasing on $(2, \infty)$. There are no extrema.

```text
                  y
                  ^         :
                  |         : |
                  |         : \
        1 - - - - + - - - - : -'-.____  y = 1
      ____        |         :
          '-.___  |         :
    ------------*-+---------:------------> x
               -1 |'.       : 2
                  |  \      :
                  |   |     : x = 2
```

---
