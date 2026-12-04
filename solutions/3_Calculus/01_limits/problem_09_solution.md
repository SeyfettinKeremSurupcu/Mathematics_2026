### Exercise 9. One-Sided Limits and an Asymptote

Analyze the left-hand and right-hand limits of

$$f(x)=\frac1{x-2}$$

as $x\to2$. Does the two-sided limit exist? Interpret the result on a sketch of the graph and identify the vertical asymptote.

#### Solution 9

- **Left-hand limit ($x\to 2^-$):** As $x$ approaches $2$ from values less than $2$, $x-2 \to 0^-$, so

$$\lim_{x\to2^-}\frac{1}{x-2} = -\infty$$

- **Right-hand limit ($x\to 2^+$):** As $x$ approaches $2$ from values greater than $2$, $x-2 \to 0^+$, so

$$\lim_{x\to2^+}\frac{1}{x-2} = +\infty$$

- **Two-sided limit:** Does not exist, because the two one-sided limits are infinite and have opposite signs.
- **Vertical asymptote:** The line $x=2$.

```text
                  y
                  ^         :
                  |         : |
                  |         : \
                  |         :  '-.____
    --------------+---------:------------> x
      ____        |         : 2
          '-.___  |         :
                '-+-._      :
                  |   \     :
                  |    |    :
                  |         : x = 2
```
