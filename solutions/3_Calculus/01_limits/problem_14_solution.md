### Exercise 14. A $0/0$ Limit with Trigonometry

Compute

$$\lim_{x\to0}\frac{1-\cos x}{x^2}.$$

Justify the result without using l'Hôpital's rule, using a trigonometric identity and the fundamental limit.

#### Solution 14

Use the half-angle identity $1-\cos x = 2\sin^2\left(\frac{x}{2}\right)$:

$$\begin{aligned} \lim_{x\to0}\frac{1-\cos x}{x^2} &= \lim_{x\to0}\frac{2\sin^2\left(\frac{x}{2}\right)}{x^2} \\ &= \lim_{x\to0}\frac{2}{4}\left(\frac{\sin\left(\frac{x}{2}\right)}{\frac{x}{2}}\right)^2 \\ &= \frac{1}{2}\cdot 1^2 \\ &= \frac{1}{2} \end{aligned}$$

---
