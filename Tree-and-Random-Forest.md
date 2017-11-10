## 
bagged decision trees, random forest, gradient boosted decision trees

## 
decision tree: use a split to reduce complexity, or increase purity
definition of purity: prediction error based on this single step (conditional or not based on if the tree has preceding branches)
Classification problem: use mode as label for splitted branches, error rate (if we use random lebel using distribution of data as classifcation label, the error rate is Gini impurity) in this sense, decision tree is totally a greedy algorithm, it is boosting (? at least equivalent in regression case)
Regression problem: use mean as prediction for splitted branches, sum of squared residuals

* How to design candidate nodes?
Categorical variable: (1) go through all different levels, one versus rest; (2) all possible bi-partition of levels.
Numerical variable: (1) take discrete values and treat as ordinal; (3)

Suggested hyper parameters for RF:
1. Number of trees >= 100/200 (in R, 500 is suggested)
2. mtry: if categorical, i.e., classification - $\sqrt{p}$; if numerical, i.e., regression - $p/3$, where $p$ is number of features.
3. nodesize = if regression then 5 else 1
4. max_stepth = 25 (from Xiaowei)
5. min_leaf = 50 (from Xiaowei)