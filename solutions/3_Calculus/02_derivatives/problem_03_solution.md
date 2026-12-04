### Problem 3. The Product Rule — Why Is It Needed?

For

$$
f(x)=(x^2+1)e^x
$$

compute the derivative. Then compare the correct result with the incorrect idea

$$
f'(x)\stackrel{?}{=}(2x)e^x
$$

and explain which term is missing.

#### Solution 3

Apply the product rule $(uv)' = u'v + uv'$ with $u(x) = x^2+1$ and $v(x) = e^x$:

$$
\begin{aligned}
f'(x) &= (2x)e^x + (x^2+1)e^x \\
&= (x^2+2x+1)e^x \\
&= (x+1)^2 e^x
\end{aligned}
$$

**Comparison:** The incorrect expression $(2x)e^x$ assumes that the derivative of a product equals the product of the derivatives ($u'v'$). It is missing the term $(x^2+1)e^x$, which accounts for the rate of change of the second factor $e^x$ while the first factor $x^2+1$ is held fixed.

---
