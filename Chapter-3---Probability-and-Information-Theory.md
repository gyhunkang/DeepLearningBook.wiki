Why is Gaussian Distribution a good default distribution?
1. Central Limit Theorem shows that the sum of many independent random variables is approximately normally distributed.
2. Out of all possible probability distributions with the same variance, Gaussian Distribution encodes maximum amount of uncertainty over the real numbers. → inserts the least amount of prior knowledge into a model.


Latent variable is a random variable that we cannot observe directly. 


Logistic Sigmoid Function:
 - range = (0,1)
 - saturates when its argument is very positive or very negative

Softplus Function:
 - range = (0, infinity)


Information Theory
 The basic intuition behind information theory is that learning that an unlikely event has occurred is more informative than learning that a likely event has occurred.
 - one _nat_ is the amount of information gained by observing an event of probability _1/e_
 - Shannon entropy of a distribution is the expected amount of information in an event drawn from that distribution. 
 - when x is continuous, the Shannon entropy is known as the **differential entropy**
 - Difference between two distributions over the same random variable x can be measured by using the **Kullback-Leibler divergence**.

KL Divergence:
 - non-negative
 - 0 if and only if P and Q are the same distribution in the case of discrete variables, or equal 'almost everywhere' in the case of continuous variables
 - assymetric → DKL(p||q) != DKL(q||p)






