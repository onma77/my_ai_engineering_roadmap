### Convex Optimization

Studied convex and non-convex optimization, focusing on their properties and applications in machine learning.

1. **Convexity:** A convex function has a bowl-shaped curve where every local minimum is also a global minimum.

2. **Convexity Tests:** Learned three methods: second derivative test, Hessian test, and the mathematical definition of convexity.

3. **Hessian Matrix:** Uses second-order derivatives to identify curvature. Positive eigenvalues indicate upward curvature, while mixed signs indicate saddle points.

4. **Newton's Method:** Uses the gradient and Hessian to find minimum points, often converging faster than gradient descent.

5. **Constrained Optimization:** Studied Lagrange multipliers for solving optimization problems with restrictions.

6. **KKT Conditions:** Extend Lagrange multipliers to inequality constraints. Complementary slackness helps identify active constraints.

7. **Regularization:** L1 encourages sparse models by making some weights zero, while L2 reduces weight values.

8. **Deep Learning:** Neural networks have non-convex loss landscapes, but SGD can find good solutions because noise helps escape saddle points.

**Key Takeaway:** Convex optimization provides stronger guarantees for finding global minima, while non-convex optimization is important for training complex neural networks.