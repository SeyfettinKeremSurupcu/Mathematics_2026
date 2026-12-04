### Problem 13. A Multi-Layer Composition

For

$$
f(x)=e^{\sin(x^2)}
$$

compute the derivative. First write the layers

$$
x\longrightarrow x^2\longrightarrow \sin(x^2)\longrightarrow e^{\sin(x^2)}
$$

and explain why differentiation moves through them in the reverse order.

#### Solution 13

**Layers:**

$$
x \longrightarrow u = x^2 \longrightarrow v = \sin u \longrightarrow w = e^v
$$

Apply the chain rule from the outermost layer inward:

$$
\begin{aligned}
f'(x) &= \frac{dw}{dv}\cdot\frac{dv}{du}\cdot\frac{du}{dx} \\
&= e^{\sin(x^2)} \cdot \cos(x^2) \cdot 2x \\
&= 2x\cos(x^2)e^{\sin(x^2)}
\end{aligned}
$$

**Why differentiation moves in reverse order:** Evaluating $f(x)$ starts from $x$ and applies operations sequentially outward. Differentiation measures how the final output $w$ responds to a change in $x$, so it must first differentiate the outermost operation ($e^v$) with respect to its immediate input ($v$), then multiply by how that input responds to $u$, and finally by how $u$ responds to $x$.

---
