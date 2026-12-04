### Problem 8. Two Exponential Functions

For

$$
f(x)=e^{2x-3}+5^x
$$

compute the derivative. Explain why the factor $2$ appears in the first term and why $\ln5$ appears in the second.

#### Solution 8

Differentiate each term:

$$
f'(x) = 2e^{2x-3} + 5^x \ln 5
$$

- **Why $2$ appears:** The first term is a composition $e^{u(x)}$ with $u(x) = 2x-3$. By the chain rule, $(e^{u(x)})' = e^{u(x)} u'(x)$, which introduces the factor $u'(x) = 2$.
- **Why $\ln 5$ appears:** Rewriting $5^x$ in base $e$ gives $5^x = e^{x\ln 5}$. Differentiating via the chain rule yields

$$
\left(e^{x\ln 5}\right)' = e^{x\ln 5} \cdot \ln 5 = 5^x \ln 5
$$

Thus $\ln 5$ is the scaling factor required to convert from base $5$ to the natural base $e$.

---
