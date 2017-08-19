## 1. Binary Logistic Regression
1. Bernoulli distribution: $Prob(X=1)=p$, $Prob(X=0)=1-p$.
2. Likelihood: $Y \in \{0, 1\}$, $p^Y(1-p)^{(1-Y)}$, Log-likelihood: $Ylog(p)+(1-Y)log(1-p)$
3. link function: $logit(p) = log(p/(1-p))$, inverse logit: $expit(x)=e^x/(1+e^x)$
4. We assume $logit(p^{(i)})=X_i\beta$ (for $i$-th observation).
5. Full log-likelihood: $\sum_{i}[Y_{i}log(p^{(i)})+(1-Y_i)log(1-p^{(i)})]$
6. Then maximize the likelihood.

## 2. Binary Multinomial Regression without constraint
1. Multinomial distribution: $Prob(X=j)=p_j$ ($j=1, ..., K$).
2. Likelihood: $Y \in \{1, ..., K\}$, $\Pi_{j}p_j^{I(Y=j)}$, Log-likelihood: $\sum_{j}I(Y=j)log(p_j)$
3. link function: $logit(p) = log(p/(1-p))$, inverse logit: $expit(x)=e^x/(1+e^x)$.
4. We assume $logit(p_j^{(i)})=X_i\beta_j$. Therefore we have $K$ pairs of $\beta$ parameters. For constraint case, we have $K-1$ pairs.
5. Full log-likelihood: $\sum_{i}[\sum_{j}I(Y_{i}=j)log(p_j)]$
6. Then maximize the likelihood.
