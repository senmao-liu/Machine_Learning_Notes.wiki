1. The original idea for SVM is to find a hyper-plane to separate two classes most.
1. We know a normal vector（法向向量）can represent a hyper-plane, then it is equivalent to:
$min\ \|\|w\|\|^{2} $ and maximize $min\ y_{i}(Wx_{i}-b)$
1. Then change the maximize minimum distance to be minimize total loss:
$min\ \|\|w\|\|^{2} $ and minimize $\sum (1-y_{i}(Wx_{i}-b))$
1. Then use hinge loss to avoid reward too much on correct classified cases (we do not care if you classify a point 100% percent correctly or 200% correctly, we care more on if you could classify correctly):
$min\ \|\|w\|\|^{2} $ and minimize $\sum max(0, 1-y_{i}(Wx_{i}-b))$
1. Equivalently: $min\ \|\|w\|\|^{2} + \sum max(0, 1-y_{i}(Wx_{i}-b))$

## Algorithms
1. This can be solved via primal-dual form (whose dual form is a standard quadratic programming problem).
1. Note that it is a convex problem, therefore, sub-gradient methods are also suitable.
1. Coordinate descent is also applicable here.

## Kernel trick
1. best way to explain kernel trick is to illustrate quadratic kernel: $(x+c)^T(x+c)$, where $x=(x_1, ..., x_n)$. After decomposition, we could find that it is equivalent to expand to quadratic space: $(c, x_1, ..., x_n, x_1^2, ..., x_n^2, x_1x_2, ..., x_{n-1}x_n)$.
1. Here we check the equation for SVM, we can replace $\|\|w\|\|^{2}$ and $Wx$ using the kernel.