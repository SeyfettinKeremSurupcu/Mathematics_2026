### Problem 15. The Difference Quotient as a Check of the Derivative

Choose one function from the problem set and a point $x_0$ at which the derivative exists. Compute $f'(x_0)$ exactly, and then calculate

$$
\frac{f(x_0+h)-f(x_0)}h
$$

for $h=1$, $0.1$, and $0.01$. Compare the values with $f'(x_0)$ and explain why the difference quotient approaching a single number is consistent with the definition of the derivative, while a few computations do not replace a limit argument.

#### Solution 15

Choose $f(x) = x^2 - 3x + 1$ (from Problem 10) at $x_0 = 2$.

- **Exact derivative:** $f'(x) = 2x - 3$, so $f'(2) = 1$, and $f(2) = -1$.
- **Difference quotient values:**

| $h$ | $x_0 + h$ | $f(x_0+h)$ | $\frac{f(x_0+h)-f(x_0)}{h}$ |
| :--- | :--- | :--- | :--- |
| $1$ | $3$ | $1$ | $\frac{1 - (-1)}{1} = 2$ |
| $0.1$ | $2.1$ | $-0.89$ | $\frac{-0.89 - (-1)}{0.1} = 1.1$ |
| $0.01$ | $2.01$ | $-0.9899$ | $\frac{-0.9899 - (-1)}{0.01} = 1.01$ |

**Comparison and explanation:** As $h$ decreases toward $0$, the difference quotients $2$, $1.1$, $1.01$ approach the exact derivative $f'(2) = 1$. This is consistent with the definition $f'(2) = \lim_{h\to 0}\frac{f(2+h)-f(2)}{h}$, because each value is the slope of a secant line approaching the tangent line.

However, a few numerical calculations do not replace a limit proof: checking only three positive values of $h$ does not verify what happens for negative $h$ ($h \to 0^-$) or for arbitrarily small $|h|$ (where a different function could have a corner, discontinuity, or oscillation on a scale smaller than $0.01$). Only an analytical limit argument proves convergence for all $h \to 0$.
