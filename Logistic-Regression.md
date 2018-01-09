# A. Binary case

## 1. Binary Logistic Regression
1. Bernoulli distribution: $Prob(X=1)=p$, $Prob(X=0)=1-p$.
2. Likelihood: $Y \in \{0, 1\}$, $p^Y(1-p)^{(1-Y)}$, Log-likelihood: $Ylog(p)+(1-Y)log(1-p)$
3. link function: $logit(p) = log(p/(1-p))$, inverse logit: $expit(x)=e^x/(1+e^x)$
4. We assume $logit(p^{(i)})=X_i\beta$ (for $i$-th observation).
5. Full log-likelihood: $\sum_{i}[Y_{i}log(p^{(i)})+(1-Y_i)log(1-p^{(i)})]$
6. Then maximize the likelihood, and get estimation of $\beta$, then we have one probability for one observation.

## 2. Binary Multinomial Regression without constraint
1. Multinomial distribution: $Prob(X=j)=p_j$ ($j=1, ..., K$).
2. Likelihood: $Y \in \{1, ..., K\}$, $\Pi_{j}p_j^{I(Y=j)}$, Log-likelihood: $\sum_{j}I(Y=j)log(p_j)$
3. link function: $logit(p) = log(p/(1-p))$, inverse logit: $expit(x)=e^x/(1+e^x)$.
4. We assume $logit(p_j^{(i)})=X_i\beta_j$. Therefore we have $K$ pairs of $\beta$ parameters. For constraint case, we have $K-1$ pairs.
5. Full log-likelihood: $\sum_{i}[\sum_{j}I(Y_{i}=j)log(p_j)]$
6. Then maximize the likelihood, and we get estimation of $K$ $\beta$'s, then we have $K$ probabilities for one observation. They are nor necessarily summed to one, therefore we need normalization. For constraint case, they are summed to one.
7. Therefore the difference is to do normalization afterwards, or by definition.

## 3. Binary logistic regression using one-versus-rest (ovr)
It's easy to find that if we change the coding system (i.e., change class 1 to 0, and 0 to 1, respectively), we get same likelihood, therefore same result. Therefore if we use ovr, the two seperate training yield same result, therefore this is equivalent to binary logistic regression.

-----
* The Binary Multinomial Regression with constraint is equivalent to binary logistic regression, but the without constraint case is not equivalent. Experiments show that they give different probabilities.
-----

# B. Multiclass case

## 1. ovr vs statement classification
Ovr has $K$ separated trainings, if we use enlarged parameter coding and combine $K$ trainings together, this becomes a statement classification problem (classify statement as true or false, one observation belongs to class $i$, then this observation belongs to $j$ is false ($j \ne i$)) with full dummy coding variables (statement implies that the class should have a way of affecting the original features, the maximum influence way is full dummy coding, i.e., one class, one separated variable).

A weaker version (comparing with full dummy coding) is a comprehensive way of interaction (interaction between original features and class). For example, if category = C and class = $i$, then 1, else 0.

See below as a coding example:

|A |B |C |Y |
|--|--|--|--|
|1 |4 |7 |1 |
|2 |5 |8 |2 |
|3 |6 |9 |3 |

|A |  |  |B |  |  |C |  |  |Y |
|--|--|--|--|--|--|--|--|--|--|
|1 |0 |0 |4 |0 |0 |7 |0 |0 |1 |
|0 |1 |0 |0 |4 |0 |0 |7 |0 |0 |
|0 |0 |1 |0 |0 |4 |0 |0 |7 |0 |
|2 |0 |0 |5 |0 |0 |8 |0 |0 |0 |
|0 |2 |0 |0 |5 |0 |0 |8 |0 |1 |
|0 |0 |2 |0 |0 |5 |0 |0 |8 |0 |
|3 |0 |0 |6 |0 |0 |9 |0 |0 |0 |
|0 |3 |0 |0 |6 |0 |0 |9 |0 |0 |
|0 |0 |3 |0 |0 |6 |0 |0 |9 |1 |

(That's why we got lower accuracy for the project in Text MLU session. This kind of feature generation loses some information, therefore it is worse than ovr)

## 2. ovr vs multinomial
Ovr has $N \times K$ terms in the likelihood, while Multinomial only has $N$ terms.

\[
  a = b_c_d
\]