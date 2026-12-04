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

**Why continuity alone is not sufficient:** Continuity only guarantees that the left-hand and right-hand limits of $f(x)$ match $f(0)$ at $x=0$. Differentiability additionally requires the two-sided limit of the difference quotient to exist. Whenever $a \neq 0$, the left-hand and right-hand derivatives are unequal ($f'_-(0) = a \neq 0 = f'_+(0)$), so $f'(0)$ does not exist even though $f$ is continuous at $x=0$.
