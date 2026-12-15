### Problem 9. An Oblique Asymptote

Analyze the asymptotes of

$$f(x)=\frac{x^2+1}{x-1}.$$

Perform polynomial division and explain why the remainder term vanishes for large $\vert{}x\vert{}$.

#### Solution 9

The domain is $\mathbb{R} \setminus \{1\}$.

- **Vertical asymptote:** At $x=1$, the denominator is $0$ and the numerator is $1^2+1=2 \neq 0$, so $x=1$ is a vertical asymptote ($\lim_{x\to 1^-} f(x) = -\infty$, $\lim_{x\to 1^+} f(x) = +\infty$).
- **Polynomial division:**

$$\frac{x^2+1}{x-1} = \frac{(x^2-1)+2}{x-1} = x + 1 + \frac{2}{x-1}$$

- **Oblique asymptote:** Computing the difference between $f(x)$ and the line $y = x+1$:

$$\lim_{x\to\pm\infty}\bigl(f(x) - (x+1)\bigr) = \lim_{x\to\pm\infty}\frac{2}{x-1} = 0$$

Therefore, $y = x+1$ is an oblique asymptote as $x\to\pm\infty$.

**Why the remainder term vanishes:** In $\frac{2}{x-1}$, the numerator is a fixed constant ($2$) while the denominator grows without bound in magnitude as $\vert{}x\vert{}\to\infty$. Consequently, the fraction tends to $0$, meaning $f(x)$ becomes arbitrarily close to the linear part $x+1$ for large $\vert{}x\vert{}$.

---
