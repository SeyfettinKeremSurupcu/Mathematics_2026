### Problem 7. A Trigonometric Composition

For

$$
f(x)=\sin(x^2+1)
$$

compute the derivative. Explicitly identify the outer function, the inner function, and the derivative of the inner function. Finally, determine the sign of $f'(0)$.

#### Solution 7

- **Outer function:** $g(u) = \sin u$, with derivative $g'(u) = \cos u$.
- **Inner function:** $u(x) = x^2 + 1$.
- **Derivative of the inner function:** $u'(x) = 2x$.

By the chain rule:

$$
f'(x) = 2x\cos(x^2+1)
$$

Evaluate at $x=0$:

$$
f'(0) = 2(0)\cos(1) = 0
$$

**Sign of $f'(0)$:** The value is $0$, so it is neither positive nor negative (the tangent line at $x=0$ is horizontal).

---
