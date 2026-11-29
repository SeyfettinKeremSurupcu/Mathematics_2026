### Exercise 8. A Square Root in a Function Limit

Compute

$$\lim_{x\to4}\frac{\sqrt{x}-2}{x-4}$$

by rationalizing the numerator. Compare the idea with Exercise 3 involving a sequence.

#### Solution 8

The expression has the indeterminate form $\frac{0}{0}$. Multiply numerator and denominator by $\sqrt{x}+2$:

$$\begin{aligned} \lim_{x\to4}\frac{\sqrt{x}-2}{x-4} &= \lim_{x\to4}\frac{(\sqrt{x}-2)(\sqrt{x}+2)}{(x-4)(\sqrt{x}+2)} \\ &= \lim_{x\to4}\frac{x-4}{(x-4)(\sqrt{x}+2)} \\ &= \lim_{x\to4}\frac{1}{\sqrt{x}+2} \\ &= \frac{1}{\sqrt{4}+2} \\ &= \frac{1}{4} \end{aligned}$$

**Comparison with Exercise 3:** Both limits use the conjugate identity $(a-b)(a+b)=a^2-b^2$ to eliminate a square root that causes an indeterminate form ($\infty-\infty$ in Exercise 3 and $\frac{0}{0}$ here). In both cases, rationalization exposes a cancellation ($n^2-n^2$ in Exercise 3, $\frac{x-4}{x-4}$ here) that resolves the limit.

---
