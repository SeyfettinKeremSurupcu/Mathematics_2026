### Problem 8. The Second Derivative

For

$$f(x)=x^4-4x^2$$

find the local extrema, intervals of convexity and concavity, and inflection points. Sketch the graph and mark all the identified features on it.

#### Solution 8

Compute the first and second derivatives:

$$f'(x) = 4x^3 - 8x = 4x(x^2-2)$$

$$f''(x) = 12x^2 - 8 = 4(3x^2-2)$$

**Local extrema:** Critical points from $f'(x)=0$ are $x=0$ and $x=\pm\sqrt{2}$.

- $f''(0) = -8 < 0 \implies$ local maximum at $(0, 0)$.
- $f''(\pm\sqrt{2}) = 16 > 0 \implies$ local (and global) minima at $(-\sqrt{2}, -4)$ and $(\sqrt{2}, -4)$.

**Convexity, concavity, and inflection points:** Solving $f''(x) = 0$ gives $x = \pm\sqrt{\frac{2}{3}}$.

- Convex (concave up, $f''(x) > 0$): on $\left(-\infty, -\sqrt{\frac{2}{3}}\right)$ and $\left(\sqrt{\frac{2}{3}}, \infty\right)$.
- Concave (concave down, $f''(x) < 0$): on $\left(-\sqrt{\frac{2}{3}}, \sqrt{\frac{2}{3}}\right)$.
- Inflection points:

$$f\left(\pm\sqrt{\frac{2}{3}}\right) = \frac{4}{9} - \frac{8}{3} = -\frac{20}{9}$$

The inflection points are $\left(-\sqrt{\frac{2}{3}}, -\frac{20}{9}\right)$ and $\left(\sqrt{\frac{2}{3}}, -\frac{20}{9}\right)$.

```text
             y
             ^
     \       |       /
      \      * (0,0) local max
    ---+----/-\----+---> x
      -2   o   o   2    (o = inflection points at +/- sqrt(2/3))
        \ /     \ /
         *       *      (local minima at (+/- sqrt(2), -4))
```

---
