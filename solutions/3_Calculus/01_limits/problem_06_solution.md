### Exercise 6. From a Sequence to a Function — Limit at Infinity

Compute

$$\lim_{x\to\infty}\frac{3x^2-x+1}{5x^2+4x-2}.$$

Compare the method with Exercise 1. Explain what changes when moving from $n$ to a real variable $x$, and what stays the same.

#### Solution 6

Divide numerator and denominator by $x^2$:

$$\begin{aligned} \lim_{x\to\infty}\frac{3x^2-x+1}{5x^2+4x-2} &= \lim_{x\to\infty}\frac{3-\frac{1}{x}+\frac{1}{x^2}}{5+\frac{4}{x}-\frac{2}{x^2}} \\ &= \frac{3-0+0}{5+0-0} \\ &= \frac{3}{5} \end{aligned}$$

**Comparison with Exercise 1:**

- **What stays the same:** The algebraic technique is identical—factoring out the highest power ($x^2$) isolates the dominant terms, and all reciprocal powers vanish as the argument grows without bound.
- **What changes:** The discrete index $n \in \mathbb{N}$ is replaced by a continuous real variable $x \in \mathbb{R}$. The condition must hold for all real $x$ beyond some threshold $M$, not only for integer values.

---
