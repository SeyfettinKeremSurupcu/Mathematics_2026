### Exercise 11. An n-th Root

Compute

$$\lim_{n\to\infty}\sqrt[n]{5^n+2^n}.$$

Explain which term dominates and why the transformation looks different from the case of a quotient of polynomials.

#### Solution 11

Factor out the dominant base $5^n$ inside the $n$-th root:

$$\begin{aligned} \sqrt[n]{5^n+2^n} &= \sqrt[n]{5^n\left(1+\left(\frac{2}{5}\right)^n\right)} \\ &= 5\sqrt[n]{1+\left(\frac{2}{5}\right)^n} \end{aligned}$$

Since $0 < \left(\frac{2}{5}\right)^n < 1$ for all $n \ge 1$:

$$5 = 5\sqrt[n]{1} \le 5\sqrt[n]{1+\left(\frac{2}{5}\right)^n} \le 5\sqrt[n]{2}$$

Because $\lim_{n\to\infty}\sqrt[n]{2} = 1$, the Squeeze Theorem yields

$$\lim_{n\to\infty}\sqrt[n]{5^n+2^n} = 5$$

**Explanation:** The term $5^n$ dominates $2^n$ because $\left(\frac{2}{5}\right)^n \to 0$. Unlike a polynomial quotient where dividing by the highest power $n^k$ leaves finite constants, here the $n$-th root acts on exponential terms, so factoring out $5^n$ pulls a constant $5$ outside the root and reduces the remaining factor to $\sqrt[n]{1+(2/5)^n} \to 1$.

---
