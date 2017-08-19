## 1. Binary Logistic Regression
1. Bernoulli distribution: $Prob(X=1)=p$, $Prob(X=0)=1-p$.
2. Likelihood: $Y \in \{0, 1\}$, $p^Y(1-p)^{(1-Y)}$, Log-likelihood: $Ylog(p)+(1-Y)log(1-p)$
3. link function: $logit(p) = log(p/(1-p))$, inverse logit: $expit(x)=e^x/(1+e^x)$. We assume $logit(p^{(i)})=X_i\beta$ (for $i$-th observation).
4. Full log-likelihood: $\sum_{i}[Y_{i}log(p^{(i)})+(1-Y_i)log(1-p^{(i)})]$
5. Then maximize the likelihood.

## 2. Binary Multinomial Regression without constraint
1. Multinomial distribution: $Prob(X=i)=p_i$.
2. Likelihood: $Y \in \{0, 1\}$, $\Pi_{i}p_i^{I(Y=i)}$, Log-likelihood: $\sum_{i}I(Y=i)log(p_i)$
3. link function: $logit(p) = log(p/(1-p))$, inverse logit: $expit(x)=e^x/(1+e^x)$. We assume $logit(p^{(i)})=X_i\beta$.
4. Full log-likelihood: $\sum_{i}[Y_{i}log(p_i)+(1-Y_i)log(1-p_i)]$
5. Then maximize the likelihood.
