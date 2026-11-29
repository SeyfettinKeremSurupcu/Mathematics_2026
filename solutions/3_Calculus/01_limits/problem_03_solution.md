### Exercise 3. A Square Root and Removing an Indeterminate Form

Compute

$$\lim_{n\to\infty}\left(\sqrt{n^2+5n}-n\right).$$

Use the conjugate expression and explain why this transformation removes the difficulty.

#### Solution 3

The expression has the indeterminate form $\infty-\infty$. Multiply and divide by the conjugate $\sqrt{n^2+5n}+n$:

$$\begin{aligned} \lim_{n\to\infty}\left(\sqrt{n^2+5n}-n\right) &= \lim_{n\to\infty}\frac{(\sqrt{n^2+5n}-n)(\sqrt{n^2+5n}+n)}{\sqrt{n^2+5n}+n} \\ &= \lim_{n\to\infty}\frac{(n^2+5n)-n^2}{\sqrt{n^2+5n}+n} \\ &= \lim_{n\to\infty}\frac{5n}{\sqrt{n^2+5n}+n} \\ &= \lim_{n\to\infty}\frac{5}{\sqrt{1+\frac{5}{n}}+1} \\ &= \frac{5}{\sqrt{1+0}+1} \\ &= \frac{5}{2} \end{aligned}$$

**Explanation:** Multiplying by the conjugate converts the difference of two large quantities ($\infty-\infty$) into a quotient where the $n^2$ terms cancel in the numerator and the denominator becomes a sum ($\infty+\infty$), allowing standard dominant-term division by $n$.

---
