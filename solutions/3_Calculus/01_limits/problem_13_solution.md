### Exercise 13. Fundamental Trigonometric Limit

Using

$$\lim_{x\to0}\frac{\sin x}{x}=1,$$

compute

$$\lim_{x\to0}\frac{\sin5x}{x},\qquad \lim_{x\to0}\frac{\sin2x}{\sin3x}.$$

In each case, show how you reduce the expression to the fundamental limit.

#### Solution 13

**First limit:** Multiply and divide by $5$, then substitute $u=5x$ ($u\to 0$ as $x\to 0$):

$$\begin{aligned} \lim_{x\to0}\frac{\sin 5x}{x} &= \lim_{x\to0}5\cdot\frac{\sin 5x}{5x} \\ &= 5\lim_{u\to0}\frac{\sin u}{u} \\ &= 5 \cdot 1 \\ &= 5 \end{aligned}$$

**Second limit:** Rewrite using $\frac{\sin 2x}{2x}$ and $\frac{\sin 3x}{3x}$:

$$\begin{aligned} \lim_{x\to0}\frac{\sin 2x}{\sin 3x} &= \lim_{x\to0}\frac{2}{3}\cdot\frac{\frac{\sin 2x}{2x}}{\frac{\sin 3x}{3x}} \\ &= \frac{2}{3}\cdot\frac{1}{1} \\ &= \frac{2}{3} \end{aligned}$$

---
