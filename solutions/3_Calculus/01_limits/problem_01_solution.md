### Exercise 1. Dominant Terms in a Sequence

Compute

$$\lim_{n\to\infty}\frac{4n^2-3n+1}{2n^2+5n-7}.$$

Explain why the highest-degree terms determine the result.

#### Solution 1

Factor out $n^2$ from both the numerator and the denominator (equivalently, divide by $n^2$):

$$\begin{aligned} \lim_{n\to\infty}\frac{4n^2-3n+1}{2n^2+5n-7} &= \lim_{n\to\infty}\frac{4-\frac{3}{n}+\frac{1}{n^2}}{2+\frac{5}{n}-\frac{7}{n^2}} \\ &= \frac{4-0+0}{2+0-0} \\ &= 2 \end{aligned}$$

**Explanation:** As $n\to\infty$, every term with $n$ in the denominator ($\frac{3}{n}$, $\frac{1}{n^2}$, $\frac{5}{n}$, $\frac{7}{n^2}$) converges to $0$. Because lower-degree terms grow strictly slower than $n^2$, their relative contribution vanishes, leaving only the ratio of the leading coefficients $\frac{4}{2}=2$.

---
