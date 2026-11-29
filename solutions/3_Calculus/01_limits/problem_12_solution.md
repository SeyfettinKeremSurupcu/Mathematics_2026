### Exercise 12. Exponential Function Limit

Compute

$$\lim_{x\to0}(1+3x)^{1/x}.$$

Connect the result with the limit from Exercise 5 and show the appropriate transformation.

#### Solution 12

Rewrite the exponent to match the standard form $\lim_{u\to0}(1+u)^{1/u}=e$ (the continuous counterpart of $\lim_{n\to\infty}\left(1+\frac{1}{n}\right)^n=e$ from Exercise 5):

$$(1+3x)^{1/x} = \left((1+3x)^{\frac{1}{3x}}\right)^3$$

Let $u = 3x$. As $x\to 0$, $u\to 0$:

$$\begin{aligned} \lim_{x\to0}(1+3x)^{1/x} &= \lim_{u\to0}\left((1+u)^{1/u}\right)^3 \\ &= e^3 \end{aligned}$$

---
