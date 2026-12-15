### Problem 12. A Function with an Absolute Value

Analyze

$$f(x)=\vert{}x^2-4\vert{}.$$

First sketch $x^2-4$, then explain the effect of the absolute value. Indicate the points where the derivative does not exist and justify the reason geometrically.

#### Solution 12

**1. Auxiliary function $g(x) = x^2 - 4$:** An upward-opening parabola with vertex $(0, -4)$ and $x$-intercepts at $x=-2$ and $x=2$.

```text
          y
          ^
    \     |     /
    -*----+----*- -> x
    -2\   |   /2
       \  |  /
        '-*-' (0,-4)
```

**2. Effect of the absolute value:** On $(-\infty, -2] \cup [2, \infty)$, $x^2-4 \ge 0$, so $f(x) = x^2-4$ remains unchanged. On $(-2, 2)$, $x^2-4 < 0$, so $f(x) = -(x^2-4) = 4-x^2$, reflecting the negative portion upward across the $x$-axis to form a local maximum at $(0, 4)$.

```text
          y
          ^
    \   .-*-.   /  (0,4)
     \ /  |  \ /
    --*---+---*--> x
     -2   |   2
```

**3. Points where the derivative does not exist:** $x = -2$ and $x = 2$.

- At $x = 2$: the left-hand derivative is $-2(2) = -4$ and the right-hand derivative is $2(2) = 4$.
- At $x = -2$: the left-hand derivative is $2(-2) = -4$ and the right-hand derivative is $-2(-2) = 4$.

**Geometric justification:** Reflecting the negative portion across the $x$-axis reverses the slope at each zero from $-4$ to $+4$ (or $+4$ to $-4$), creating sharp corners at $(-2,0)$ and $(2,0)$ where no unique tangent line exists.

---
