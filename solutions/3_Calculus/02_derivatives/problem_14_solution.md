### Problem 14. Continuity and Differentiability of a Piecewise Function

Investigate the behavior at $x=0$ of

$$
f(x)=
\begin{cases}
x^2, & x\ge0, \\
ax, & x<0.
\end{cases}
$$

For which values of $a$ is the function continuous? For which values do the one-sided derivatives exist and agree? For which value of $a$ is the function differentiable? Explain why continuity alone is not sufficient.

#### Solution 14

**1. Continuity at $x=0$:**

- Function value: $f(0) = 0^2 = 0$.
- Right-hand limit: $\lim_{x\to 0^+} f(x) = \lim_{x\to 0^+} x^2 = 0$.
- Left-hand limit: $\lim_{x\to 0^-} f(x) = \lim_{x\to 0^-} ax = 0$.

Since $\lim_{x\to 0^-} f(x) = \lim_{x\to 0^+} f(x) = f(0) = 0$ regardless of $a$, $f$ is continuous at $x=0$ for **all $a \in \mathbb{R}$**.

**2. One-sided derivatives at $x=0$:**

- Right-hand derivative:

$$
f'_+(0) = \lim_{h\to 0^+}\frac{f(h)-f(0)}{h} = \lim_{h\to 0^+}\frac{h^2 - 0}{h} = \lim_{h\to 0^+} h = 0
$$

- Left-hand derivative:

$$
f'_-(0) = \lim_{h\to 0^-}\frac{f(h)-f(0)}{h} = \lim_{h\to 0^-}\frac{ah - 0}{h} = \lim_{h\to 0^-} a = a
$$

Both one-sided derivatives exist for **all $a \in \mathbb{R}$**. They agree if and only if $a = 0$.

**3. Differentiability at $x=0$:** The function is differentiable at $x=0$ only for **$a = 0$**, in which case $f'(0) = 0$.

**Why continuity alone is not sufficient:** Continuity only guarantees that the two branches meet at $(0,0)$ without a jump. When $a \neq 0$, the graph meets at a sharp corner with slope $a$ on the left and slope $0$ on the right, so no single tangent line exists at $x=0$.

---
