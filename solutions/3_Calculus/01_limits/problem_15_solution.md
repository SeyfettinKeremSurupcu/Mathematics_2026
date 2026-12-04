### Exercise 15. Observation Versus Proof

Choose one sequence and one function from this set. For the sequence, compute several values for increasingly large $n$. For the function, prepare a table of values with arguments approaching the limit point from the left and right. Sketch the behavior of both objects.

Compare the observation with the analytical result and explain why a finite number of calculations or a sketch does not constitute a proof that the limit exists.

#### Solution 15

**1. Sequence from Exercise 1:** $a_n = \frac{4n^2-3n+1}{2n^2+5n-7}$

Selected numerical values:

| $n$ | $a_n$ |
| :--- | :--- |
| $10$ | $1.52675$ |
| $100$ | $1.93730$ |
| $1000$ | $1.99352$ |
| $10000$ | $1.99935$ |

```text
    a_n
     ^
   2 + - - - - - - - - - - - - - - (limit = 2)
     |             . . . . . .
   1 +       .
     |
     +-------+-------+-------+----> n
             10     100    1000
```

**Analytical calculation for the sequence:** Divide numerator and denominator by $n^2$:

$$\begin{aligned} \lim_{n\to\infty}\frac{4n^2-3n+1}{2n^2+5n-7} &= \lim_{n\to\infty}\frac{4-\frac{3}{n}+\frac{1}{n^2}}{2+\frac{5}{n}-\frac{7}{n^2}} \\ &= \frac{4-0+0}{2+0-0} \\ &= 2 \end{aligned}$$

**2. Function from Exercise 7:** $f(x) = \frac{x^2-4x+3}{x-3}$ as $x\to 3$

Selected numerical values:

| $x$ (left of $3$) | $f(x)$ | $x$ (right of $3$) | $f(x)$ |
| :--- | :--- | :--- | :--- |
| $2.9$ | $1.9$ | $3.1$ | $2.1$ |
| $2.99$ | $1.99$ | $3.01$ | $2.01$ |
| $2.999$ | $1.999$ | $3.001$ | $2.001$ |

```text
       y
       ^        /
     2 + - - - o  (hole at (3,2))
       |      /
       |     /
    ---+----+---+---> x
       |    1   3
```

**Analytical calculation for the function:** Factor the numerator and cancel $x-3$ for $x \neq 3$:

$$
\begin{aligned}
\lim_{x\to3}\frac{x^2-4x+3}{x-3} &= \lim_{x\to3}\frac{(x-3)(x-1)}{x-3} \\
&= \lim_{x\to3}(x-1) \\
&= 2
\end{aligned}
$$

**Comparison and explanation:** Both tables and sketches strongly suggest the limit $2$, matching the analytical results above. However, a finite table or sketch never constitutes a proof:

- A sequence can appear to stabilize for the first $10^4$ terms and then diverge or oscillate for $n > 10^6$.
- A function can appear smooth at sampled points yet oscillate wildly or jump on scales smaller than the chosen step size around the limit point.

Only an analytical argument (such as algebraic simplification, limit laws, or an $\varepsilon$-$N$ / $\varepsilon$-$\delta$ proof) establishes the behavior for *all* arguments arbitrarily close to the limit point or arbitrarily large.
