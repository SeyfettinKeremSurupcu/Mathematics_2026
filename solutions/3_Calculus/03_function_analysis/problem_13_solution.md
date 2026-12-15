### Problem 13. A Logarithm and an Asymptote

Perform a complete analysis of

$$f(x)=\frac{\ln x}{x},\qquad x>0.$$

Find the maximum and the behavior at the ends of the domain. Explain which information is necessary for a correct sketch.

#### Solution 13

- **Domain:** $D_f = (0, \infty)$.
- **Zero:** $\ln x = 0 \implies x = 1$. Thus $f(x) < 0$ on $(0,1)$ and $f(x) > 0$ on $(1,\infty)$.
- **Behavior at the ends of the domain:**
  - As $x\to 0^+$: $\ln x \to -\infty$ and $\frac{1}{x} \to +\infty$, so

$$\lim_{x\to 0^+}\frac{\ln x}{x} = -\infty$$

The line $x=0$ is a vertical asymptote.
  - As $x\to\infty$: since $x$ grows faster than $\ln x$,

$$\lim_{x\to\infty}\frac{\ln x}{x} = 0$$

The line $y=0$ is a horizontal asymptote (approached from above).

- **Monotonicity and maximum:**

$$f'(x) = \frac{\frac{1}{x}\cdot x - \ln x \cdot 1}{x^2} = \frac{1 - \ln x}{x^2}$$

  - On $(0, e)$: $1 - \ln x > 0 \implies f'(x) > 0$ (strictly increasing).
  - On $(e, \infty)$: $1 - \ln x < 0 \implies f'(x) < 0$ (strictly decreasing).
  - Global maximum at $x=e$ with value $f(e) = \frac{1}{e}$.

**Necessary information for a correct sketch:** To draw the graph accurately, one needs the domain $(0,\infty)$, the vertical asymptote $x=0$ (descending to $-\infty$), the single zero at $(1,0)$, the global maximum at $\left(e, \frac{1}{e}\right)$, and the horizontal asymptote $y=0$ as $x\to\infty$ (showing the curve decays toward $0$ without crossing the $x$-axis again).

---
