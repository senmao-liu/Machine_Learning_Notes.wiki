## General description
1. Copy from `The Elements of Statistical Learning`: Tree-based methods partition the feature space (usually a high-dimensional space) into a set of hyper-rectangles, and then fit a simple model (like a constant) in each one.
1. Each time we pick the optimal cut. The cut separates the training dataset into two parts, then we apply similar cut selection strategy on two separated subsets. We do this recursively until for any node (separated subset) the termination condition is satisfied and we have to stop growing the tree everywhere. Then we make prediction for each node using simple rule (a constant value, could be mean or mode).

## Description by key questions
1. What is a cut?
    * For binary categorical variable, a cut is a partition of all observations by their values on this variable.
    * For numerical variable, a commonly used one is single shaped cut: $x > c$ ($a > x > b$ is more complicated). Then empirically there are m possible cuts based on this single numerical variable, where m is the number of distinct values in observations.
    * For ordinal variable, we seek all serial partitions, similar as $x > c$ in numerical case.
    * For multi-level categorical variable, all possible bi-partition number is very huge for even moderate level number. We can rank levels of the variable via proportion of 1s for classification problem, or mean value for regression problem, then it has been proved that we can pretend it to be an ordinal variable.
    * It seems python sk-learn module does not support categorical variable, therefore we could do dummy coding for categorical variables. By doing so, we are actually use one-versus-rest as partition strategy. However, this is OK, a partition with m and n levels on each side can be considered as n such one-vs-rest partitions.
1. What is the metric for optimality of cuts?
    * **Prediction rule**: We compare the error metric for (1) terminating after this split and make prediction for this subset; (2) do not do the split, make a constant prediction on the whole subset. We compare the decrease of error for all possible cuts and find the optimal one.
    * For regression problem: the error metric is mean squared error, and the optimality criterion is decreasing of **variance** after splitting.
    * For classification: (1) if we do discrete prediction and use 1 as misclassification loss, 0 as correct classification loss, then the error metric is misclassification rate. (2) if we do probabilistic prediction, and use $l_2$ loss, then it is **Gini-index**. Gini-index is better than misclassification rate, since a small change in p_hat is still sensible.
    * Deduction for Gini-index: subset has $m$ 1s and $n-m$ 0s. Prediction is $\hat{p}=m/n$. Total error is $m\times(\hat{p}-1)^2+(n-m)\times(\hat{p}-0)^2=n\hat{p}(1-\hat{p})$.
    * If we do not use prediction rule, we can simply want to decrease the total empirical **entropy** of the dataset: total empirical entropy: $n \times p \times log(p)$ (each one we make a decision: $p$, then its entropy is $p \times log(p)$).
1. Note that if a cut has been used for current subset's superset, then it won't be used again, since all observations in this subset has same value for this cut, making it not a valid cut any more.
1. We can also set some termination condition:
    * **Purity**: For classification problem: the whole class has been purified, or purified enough, i.e., proportion of response 1 or 0 is higher than $c$ (say 90%). For regression problem, it is that the variance has been smaller than certain number.
    * **Size**: Node size has been smaller than certain number.
    * **Max-depth**: if we have make enough depth for the tree, then simply stop.
    * **Gain**: decreasing of criterion is lower than a threshold, then we stop.
    * We can also combine purity/gain and size to make a stepwise termination condition. Such as : if proportion >= 99%, then terminate; if prop >= 90% and n <= 100, then terminate; if prop >= 80% and n <= 50, then terminate. If n <= 20, then terminate.
1. Prediction:
    * For classification problem, use proportion as predicted probability, use prob >= 0.5 as discretized 
prediction.
    * For regression, use mean as prediction.

## Question: given a numerical variable, how to find the optimal cut? what is the complexity?
The complexity is `klog(k)`. (n is number of observations, k is number of distinct values of this variable), first do the sort of observations via values of the variable (complexity klog(k)), then formulation for variance: $\sum(x_{i}-x_{c})^2$. Note the orthogonal decomposition, each time we move the cut to next level, we (1) change $x_{c}$ and (2) add/delete one observation. These two changes are constant complexity.

## Bias-variance tradeoff for decision tree
The assumption behind inference of decision tree: observations with same behaviors on $cut_1, cut_2, ..., cut_n$ will have same/similar response. More variables/cuts used, stronger assumption is made here. (A cut is helpful for making prediction is an assumption.)

The smaller the tree is, the weaker assumption we made about the data. Therefore in order to avoid the overfitting, we can train different trees (with different complexity parameter, mainly are max-depth (smaller the model simpler), purity (lower the model simpler), variance (higher the model simpler), node size (larger the model simpler), and gain (higher the model simpler), then use training-testing to find an optimal one. Optimal threshold can be chosen in the same time: (model-1+threshold-1, model-1+threshold-2, ..., model1+threshold-n, model-2+threshold-1, ..., model-m+threshold-n).

However due to the high-overlap among trees (they share same top nodes wherever they could share), a better way is to use a loose condition to grow a depth tree, then among all subtrees of this tree, we use CV to find the one with optimal out-of-sample accuracy.

## Pruning for tree
One another way is to use some loose condition (such as only requires node-size >= 5), then prune a tree using some criterion. Pruning is to remove some splits of a tree.
1. CV criterion
1. Other criterion are mainly empirical rule, such as 1-s.d., the goal is to avoid CV (very time consuming).

## Random forest - standard bagging approach
1. We use bootstrap approach to select a subset of observations. We do this B times, say, we have B bootstrap samples.
1. We train a decision tree using each sub-matrix. Then we have B predictors.
1. When we do prediction generally (i.e., combine all B predictors into one), we simply use average of these predictors (average value for regression, average probability for classification). This is also called bagging: bootstrap aggregation.

> What's the benefit of using double bagging strategy? Why could we avoid overfit?
For each point, there are a almost fixed proportion of predictors do not use this point. (depends on ratio of subsample size and whole sample size).

## Random forest - most popular approach
Random forests differ in only one way from this one-way bagging: they use a modified tree learning algorithm that selects, at each candidate split in the learning process, a random subset of the features. This process is called (stepwise) feature bagging. The reason for doing this is the correlation of the trees in an ordinary bootstrap sample: if one or a few features are very strong predictors for the response variable (target output), these features will be selected in many of the B trees, causing them to become correlated.

It seems that two-way bagging can also avoid this strong-feature correlation.

## Gradient boosted tree
