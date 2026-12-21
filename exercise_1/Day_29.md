

1. Meaning

Convex optimization is finding the minimum value of a function. In a convex function, every local minimum is also a global minimum.

2. Convex vs Non-Convex

* Convex: Bowl-shaped, one global minimum.
* Non-convex: Multiple peaks and valleys.

Examples:

* Linear regression – Convex.
* Logistic regression – Convex.
* SVM – Convex.
* Neural networks – Non-convex.

3. Testing Convexity

Three methods:

* Second derivative: .
* Hessian: Eigenvalues must be non-negative.
* Definition: Check the line segment inequality.

4. Hessian Matrix

The Hessian contains second-order partial derivatives and describes curvature.

* Positive eigenvalues: Curves upward.
* Negative eigenvalues: Curves downward.
* Mixed signs: Saddle point.

5. Optimization Methods

Gradient Descent

* Uses gradients.
* Moves towards the minimum gradually.
* Requires a learning rate.

Newton’s Method

* Uses gradients and Hessian.
* Often converges faster.
* Expensive for large models.

x_{new}=x-H^{-1}\nabla f(x)

6. Constrained Optimization

Finding the minimum while following restrictions.

Lagrange Multipliers: Used for equality constraints.

L(x,\lambda)=f(x)+\lambda g(x)

KKT Conditions: Extend Lagrange multipliers to inequality constraints.

7. Regularization

* L1 (LASSO): Can reduce some weights to zero (feature selection).
* L2 (Ridge): Shrinks weights to reduce model complexity.

8. Duality

Converts a primal optimization problem into a related dual problem. Used in SVMs and the kernel trick.

9. Why Deep Learning Works

Neural networks are non-convex, but SGD and Adam still find good solutions because:

* SGD noise helps escape saddle points.
* Many critical points are saddle points.
* Overparameterization can make good solutions easier to find.

10. Key Takeaways

* Convex problems have global minimum guarantees.
* Hessians measure curvature.
* Newton’s method uses second-order information.
* Lagrange multipliers solve constrained problems.
* L1 encourages sparsity; L2 shrinks weights.
* Neural networks use non-convex optimization.
