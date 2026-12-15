### Problem 15. Find the Error in the Monotonicity Analysis

For the function

$$
f(x)=x^3-3x
$$

the derivative was correctly computed as

$$
f'(x)=3(x-1)(x+1).
$$

However, a student wrote the following conclusion:

> The derivative is positive between its zeros and negative outside them. Therefore, the function is decreasing on $(-\infty,-1)\cup(1,\infty)$, increasing on $(-1,1)$, has a local minimum at $x=-1$, and a local maximum at $x=1$.

1. Without differentiating again, explain why merely identifying the zeros of the derivative does not justify the stated sign chart, and find the error in the student's reasoning.
2. Construct the correct sign chart for $f'(x)$.
3. Give the correct intervals of monotonicity and the character of the extrema.
4. In each of the three intervals, choose one simple test point and show that the sign of the derivative confirms your classification.

#### Solution 15

1. **Error in reasoning:** Finding the zeros $x=-1$ and $x=1$ only partitions $\mathbb{R}$ into three intervals where $f'$ has constant sign; it does not determine which sign occurs on each interval. The student reversed the signs: $f'(x) = 3(x-1)(x+1) = 3x^2 - 3$ is an upward-opening parabola (positive leading coefficient $3$), so it is **negative** between its roots and **positive** outside them.

2. **Correct sign chart for $f'(x) = 3(x-1)(x+1)$:**

| Interval | $(-\infty, -1)$ | $(-1, 1)$ | $(1, \infty)$ |
| :--- | :---: | :---: | :---: |
| Sign of $(x+1)$ | $-$ | $+$ | $+$ |
| Sign of $(x-1)$ | $-$ | $-$ | $+$ |
| Sign of $f'(x)$ | $+$ | $-$ | $+$ |
| Behavior of $f$ | Increasing | Decreasing | Increasing |

3. **Correct monotonicity and extrema:**
   - Strictly increasing on $(-\infty, -1]$ and on $[1, \infty)$.
   - Strictly decreasing on $[-1, 1]$.
   - Local maximum at $x = -1$ with value $f(-1) = 2$.
   - Local minimum at $x = 1$ with value $f(1) = -2$.

4. **Test-point verification:**
   - In $(-\infty, -1)$, choose $x = -2$: $f'(-2) = 3(-3)(-1) = 9 > 0$ (increasing).
   - In $(-1, 1)$, choose $x = 0$: $f'(0) = 3(-1)(1) = -3 < 0$ (decreasing).
   - In $(1, \infty)$, choose $x = 2$: $f'(2) = 3(1)(3) = 9 > 0$ (increasing).
