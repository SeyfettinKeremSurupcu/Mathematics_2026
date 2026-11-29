### Exercise 5. The Classical Limit Leading to the Number $e$

Compute

$$\lim_{n\to\infty}\left(1+\frac1n\right)^n.$$

Calculate several values for increasing $n$ and compare the observed behavior with the value of the limit. Explain why a few values do not constitute a proof.

#### Solution 5

By definition of Euler's number $e$:

$$\lim_{n\to\infty}\left(1+\frac{1}{n}\right)^n = e \approx 2.7182818$$

Selected numerical values:

| $n$ | $\left(1+\frac{1}{n}\right)^n$ |
| :--- | :--- |
| $1$ | $2.00000$ |
| $10$ | $2.59374$ |
| $100$ | $2.70481$ |
| $1000$ | $2.71692$ |
| $10000$ | $2.71815$ |

The computed terms increase monotonically and approach $e \approx 2.71828$.

**Why a few values are not a proof:** A limit depends on the behavior of the sequence for all sufficiently large $n$. Any finite table checks only a finite initial segment and cannot rule out divergence, oscillation, or a different asymptotic value for larger $n$. A proof requires an analytical argument (such as showing the sequence is monotonically increasing and bounded above).

---
