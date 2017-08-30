# On classification:

## General
1. KNN (K Nearest Neighbor) is distance based method. (K-means, K-medina, K-medoids)
2. Naive Bayes, Logistic regression, RF, SVM, CNN, RNN are feature-based learning.
3. Although distance actually depends on features.

##
1. Naive Bayes make a too strong assumption: the probability is the product of probabilities from each feature, there are even no weights on features. Another thing is they extract distribution (probability) from features instead of using original features. Is this extraction sufficient? Maybe not.
2. Logistic regression make a looser assumption: still linear, but not log-prob, the log-odds is the weighted summation (linear combination) of feature original values (not feature distribution).
3. SVM also makes a linear assumption - project data to the normal vector of the separate plane.
4. Actually, LDA, SVM, logistic regression all pursue a projection direction, but using different criterion. Logistic regression and SVM would directly calculate it, but LDA would first calculate the within-without group variance, then do generalized matrix eigen-decomposition, and calculate the projection vector. Then calculate Is the within-without group variance sufficient? Maybe not. This is why LDA may not be so good - use too strong assumption to extract summary statistics, then do direct calculation without weight/coefficient, i.e., lack of degree of freedom.
4. Decision tree drops the linear assumption, which is a big relaxation. Decision tree takes a rule-based sequential assumption. (Linear/additivity and sequentiality are two ways to analyze a complex system marginally.)
5. As a great improvement, RF introduce the great idea of bagging (or bootstrap).
6. Q: what is the marginal contribution of bagging in RF? How about we use bagging in Naive Bayes, Logistic regression, and SVM?
7. About kernel: do we have kernel logistic regression? (see https://stats.stackexchange.com/questions/43996/kernel-logistic-regression-vs-svm and the paper (2003, Trevor Hastie) SVM, Kernel Logistic Regression and Boosting in learning folder)