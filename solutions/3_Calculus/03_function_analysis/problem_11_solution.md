### Problem 11. A Parameter and the Number of Extrema

For

$$f_a(x)=x^3-3ax$$

depending on $a$, determine the number of critical points and their character. Separate the parameter cases and justify why the structure of the graph changes.

#### Solution 11

Compute the first derivative:

$$f_a'(x) = 3x^2 - 3a = 3(x^2 - a)$$

The number of real solutions to $x^2 = a$ depends on the sign of $a$:

1. **Case $a < 0$:** $x^2 - a > 0$ for all $x \in \mathbb{R}$.
   - **Critical points:** None ($0$).
   - **Character:** $f_a$ is strictly increasing on $\mathbb{R}$ with no local extrema.
2. **Case $a = 0$:** $f_0'(x) = 3x^2 \ge 0$ for all $x \in \mathbb{R}$.
   - **Critical points:** One, at $x = 0$.
   - **Character:** $f_0'$ does not change sign at $x=0$, so $(0,0)$ is a stationary inflection point (no extremum), and $f_0$ is strictly increasing on $\mathbb{R}$.
3. **Case $a > 0$:** $x^2 - a = 0$ has two distinct roots, $x = -\sqrt{a}$ and $x = \sqrt{a}$.
   - **Critical points:** Two.
   - **Character:** $f_a'$ changes sign from $+$ to $-$ at $x = -\sqrt{a}$ (local maximum with value $2a\sqrt{a}$) and from $-$ to $+$ at $x = \sqrt{a}$ (local minimum with value $-2a\sqrt{a}$).

**Why the structure changes:** The derivative $f_a'(x) = 3x^2 - 3a$ is a parabola shifted vertically by $-3a$. As $a$ crosses $0$ from negative to positive, this parabola drops below the $x$-axis, creating an interval $(-\sqrt{a}, \sqrt{a})$ where $f_a'(x) < 0$ and splitting the monotonic curve into a shape with a local maximum and a local minimum.

---
