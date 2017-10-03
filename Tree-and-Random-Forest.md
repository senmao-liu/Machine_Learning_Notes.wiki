Decision tree or regression tree; Random forest; Boosted tree; ...

Suggested hyper parameters for RF:
1. Number of trees >= 100/200 (in R, 500 is suggested)
2. mtry: if categorical, i.e., classification - $\sqrt{p}$; if numerical, i.e., regression - $p/3$, where $p$ is number of features.
3. nodesize = if regression then 5 else 1
4. max_stepth = 25 (from Xiaowei)
5. min_leaf = 50 (from Xiaowei)