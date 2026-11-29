### Exercise 4. Powers and Oscillation

Analyze

$$\left(\frac23\right)^n,\qquad \left(\frac32\right)^n,\qquad (-1)^n,\qquad \frac{(-1)^n}{n}.$$

For each sequence, describe the type of behavior and justify your answer.

#### Solution 4

1. **$\left(\frac{2}{3}\right)^n$:** Converges to $0$. Since $\left\vert{}\frac{2}{3}\right\vert{}<1$, each step multiplies the term by a factor strictly less than $1$, so the terms decrease monotonically to $0$.
2. **$\left(\frac{3}{2}\right)^n$:** Diverges to $+\infty$. Since $\frac{3}{2}>1$, the terms grow exponentially without bound.
3. **$(-1)^n$:** Diverges by oscillation. The terms alternate between $-1$ and $1$ forever and never stay arbitrarily close to any single real number.
4. **$\frac{(-1)^n}{n}$:** Converges to $0$ with damped oscillation. Although the sign alternates, the magnitude satisfies

$$-\frac{1}{n} \le \frac{(-1)^n}{n} \le \frac{1}{n}$$

Since both $-\frac{1}{n}\to 0$ and $\frac{1}{n}\to 0$, the Squeeze Theorem gives $\lim_{n\to\infty}\frac{(-1)^n}{n}=0$.

---
