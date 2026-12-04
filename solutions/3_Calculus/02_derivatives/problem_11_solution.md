### Problem 11. Derivative from the Definition

Using only

$$
f'(x)=\lim_{h\to0}\frac{f(x+h)-f(x)}h,
$$

find the derivative of $f(x)=x^2$. Compare the result with the power rule and indicate where the limit is used in the calculation.

#### Solution 11

Substitute $f(x) = x^2$ into the difference quotient:

$$
\begin{aligned}
f'(x) &= \lim_{h\to0}\frac{(x+h)^2 - x^2}{h} \\
&= \lim_{h\to0}\frac{x^2 + 2xh + h^2 - x^2}{h} \\
&= \lim_{h\to0}\frac{2xh + h^2}{h} \\
&= \lim_{h\to0}(2x + h) \\
&= 2x
\end{aligned}
$$

- **Comparison with the power rule:** The power rule gives $(x^2)' = 2x^{2-1} = 2x$, matching the result from the definition.
- **Where the limit is used:** Algebra alone simplifies the quotient to $2x+h$ for $h \neq 0$. The limit is essential in the final step, allowing $h$ to approach $0$ (without dividing by $0$) so that $2x+h \to 2x$.

---
