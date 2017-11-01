1. Mean squared error, mean absolute error, log-likelihood (cross entropy)
1. There is always a strong gradient whenever the model has wrong answer. (weak gradient is called saturation)
1. Log-likelihood and likelihood are not equivalent in terms of practical calculation (gradient based algorithm), since taking logarithm changes the magnitude of derivatives. (Task: check that for logistic regression, taking log is better than original likelihood, in terms of strong gradient when the parameter is wrong. Explanation: $p^{Y}(1-p)^{1-Y}$ does not change much for a change in $p$, but $Ylog(p)+(1-Y)log(1-p)$ changes much, since $log(p)$ is sensitive when $p$ is close to 0, and $log(1-p)$ is sensitive when $p$ is close to 1)
1. Maximum likelihood is almost always the preferred approach to training sigmoid output units. (page 183)
1. $p=0.1$ and $p=0.01$ are quite different actually, if a model does not show each respect on this difference, we should add transformation. Equal respect on log-odds ratio is reasonable.
1. This sensitivity on incorrectness is also discussed in boosting algorithm.
1. Softmax, sigmoid, softplus (should be called soft-positive)
$$Softmax = \frac{exp(a_i)}{exp(a_1)+...+exp(a_n)}=f(a_1, ..., a_n)$$
$$Sigmoid = \frac{exp(x)}{exp(0)+exp(x)}=f(x, 0)$$
$$Softplus = log(1+exp(x))$$
1. The derivative of softplus function is the sigmoid function. Also, if you take logarithm, and substitute by $-x$ for sigmoid function, you get softplus function as well.
1. Bernoulli vs Multinoulli
1. The intuition we can gain from this approximation (log os softmax) is that the negative log-likelihood cost function always strongly penalizes the most active incorrect prediction.
1. For softmax, sigmoid, and softplus, we would better take logarithm.

1. L2 regularization on whole parameter set (added to objective function)
1. L1 regularization on whole parameter set (added to objective function) (this is sparse representation in neural network)