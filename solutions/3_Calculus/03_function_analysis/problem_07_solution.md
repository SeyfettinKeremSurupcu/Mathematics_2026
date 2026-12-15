### Problem 7. A Trigonometric Function

On $[0,2\pi]$, find the intervals of monotonicity and the extrema of

$$f(x)=\sin x+\cos x.$$

Include the endpoints of the interval and compare the function values at the critical points and at the endpoints.

#### Solution 7

Compute the derivative:

$$f'(x) = \cos x - \sin x$$

Solve $f'(x) = 0$ on $[0, 2\pi]$:

$$\cos x = \sin x \implies \tan x = 1 \implies x = \frac{\pi}{4}, \quad x = \frac{5\pi}{4}$$

**Intervals of monotonicity:**

- On $\left[0, \frac{\pi}{4}\right]$: $f'(x) > 0$ on $\left[0, \frac{\pi}{4}\right)$, so $f$ is increasing.
- On $\left[\frac{\pi}{4}, \frac{5\pi}{4}\right]$: $f'(x) < 0$ on $\left(\frac{\pi}{4}, \frac{5\pi}{4}\right)$, so $f$ is decreasing.
- On $\left[\frac{5\pi}{4}, 2\pi\right]$: $f'(x) > 0$ on $\left(\frac{5\pi}{4}, 2\pi\right]$, so $f$ is increasing.

**Comparison of critical points and endpoints:**

| $x$ | $f(x) = \sin x + \cos x$ | Classification on $[0, 2\pi]$ |
| :--- | :--- | :--- |
| $0$ | $1$ | Endpoint (local minimum) |
| $\frac{\pi}{4}$ | $\sqrt{2}$ | Global (and local) maximum |
| $\frac{5\pi}{4}$ | $-\sqrt{2}$ | Global (and local) minimum |
| $2\pi$ | $1$ | Endpoint (local maximum) |

---
