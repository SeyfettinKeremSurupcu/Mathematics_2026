
### Problem 4. A Function with Two Vertical Asymptotes

Analyze

$$f(x)=\frac1{x^2-1}.$$

Determine the domain, asymptotes, sign, and monotonicity on the intervals of the domain. Explain why each interval must be analyzed separately.

#### Solution 4

- **Domain:** $x^2-1 = (x-1)(x+1) = 0 \implies x = \pm 1$, so

$$D_f = (-\infty, -1) \cup (-1, 1) \cup (1, \infty)$$

- **Asymptotes:**
  - Vertical asymptotes at $x=-1$ and $x=1$ (numerator is $1 \neq 0$):
    - $\lim_{x\to -1^-} f(x) = +\infty$ and $\lim_{x\to -1^+} f(x) = -\infty$.
    - $\lim_{x\to 1^-} f(x) = -\infty$ and $\lim_{x\to 1^+} f(x) = +\infty$.
  - Horizontal asymptote $y=0$, since $\lim_{x\to\pm\infty} \frac{1}{x^2-1} = 0$.

- **Sign:**
  - $f(x) > 0$ on $(-\infty, -1)$ and $(1, \infty)$.
  - $f(x) < 0$ on $(-1, 1)$.

- **Monotonicity:**

$$f'(x) = \frac{-2x}{(x^2-1)^2}$$

Since $(x^2-1)^2 > 0$ on $D_f$, the sign of $f'(x)$ is determined by $-2x$:
  - On $(-\infty, -1)$: $f'(x) > 0$ (strictly increasing).
  - On $(-1, 0)$: $f'(x) > 0$ (strictly increasing).
  - On $(0, 1)$: $f'(x) < 0$ (strictly decreasing).
  - On $(1, \infty)$: $f'(x) < 0$ (strictly decreasing).
  - Local maximum at $x=0$ with $f(0) = -1$.

**Why each interval must be analyzed separately:** Monotonicity theorems derived from the sign of $f'$ apply only on connected intervals where $f$ is continuous. Across a vertical asymptote, the function jumps between $+\infty$ and $-\infty$; for example, $f$ is increasing on $(-\infty, -1)$ and on $(-1, 0)$, yet $f(-2) = \frac{1}{3} > -\frac{4}{3} = f\left(-\frac{1}{2}\right)$, so $f$ is not increasing on $(-\infty, -1) \cup (-1, 0)$.

---
