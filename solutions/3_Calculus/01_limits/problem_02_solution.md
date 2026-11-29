### Exercise 2. Different Growth Rates

Compute

$$\lim_{n\to\infty}\frac{3n+1}{n^2+4},\qquad \lim_{n\to\infty}\frac{2n^3-n}{5n^2+1}.$$

Compare the two cases and formulate a general observation about the degrees of the polynomials in the numerator and denominator.

#### Solution 2

**First limit:** Divide numerator and denominator by $n^2$:

$$\begin{aligned} \lim_{n\to\infty}\frac{3n+1}{n^2+4} &= \lim_{n\to\infty}\frac{\frac{3}{n}+\frac{1}{n^2}}{1+\frac{4}{n^2}} \\ &= \frac{0+0}{1+0} \\ &= 0 \end{aligned}$$

**Second limit:** Divide numerator and denominator by $n^2$:

$$\begin{aligned} \lim_{n\to\infty}\frac{2n^3-n}{5n^2+1} &= \lim_{n\to\infty}\frac{2n-\frac{1}{n}}{5+\frac{1}{n^2}} \\ &= +\infty \end{aligned}$$

**General observation:** For a quotient of polynomials $\frac{P(n)}{Q(n)}$ as $n\to\infty$:

- If $\deg P < \deg Q$, the denominator grows faster and the limit is $0$.
- If $\deg P = \deg Q$, both grow at the same rate and the limit is the ratio of their leading coefficients.
- If $\deg P > \deg Q$, the numerator grows faster and the sequence diverges to $+\infty$ or $-\infty$ depending on the signs of the leading coefficients.

---
