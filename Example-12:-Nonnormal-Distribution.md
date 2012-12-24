# Model Description

In this example and the next example, we will discuss how to create nonnormally distributed data. We have two ways to create data and model the nonnormal distribution. The first method is to create data from the model implied means and covariance matrix among indicators. This method has been used since the first example. In this example, the nonnormal distribution is created directly from the model implied means and covariance matrix among indicators.

This package uses copula. The underlying distribution among indicators is a multivariate distribution, which could be multivariate normal distribution. Then, users specify the marginal distribution of each indicator. The marginal distribution can be arbitrary. Then, a phantom datapoint is generated from the underlying multivariate distribution. The cumulative probabilities of the phantom datapoint with respect to each marginal distribution of the marginal distribution of the multivariate distribution are calculated. Then, the real data is the datapoint in a specified distribution that provides the same marginal cumulative probabilities of the phantom datapoint. 

This package provides two methods of data generation using copula. The first method is referred to as _naive normal approach_. The multivariate normal distribution with a model-implied correlation matrix is used as a multivariate copula. In this approach, the correlation matrix will not represent Pearson's correlation but rather Spearman's rank correlation (Mair, Satorra, & Bentler, 2012). This approach will be used if users do not specify any multivariate copula. The second approach is referred to as _data-transformation approach_, which is proposed by Mair and colleagues (2012). In brief, the data are generated from the specified multivariate copula and then the data are transformed to have the covariances (correlations) of the model-implied covariance (correlation) matrix. Please see the further details of the application of copula in SEM [here](http://www.tandfonline.com/doi/full/10.1080/00273171.2012.692629). In the main example, the naive normal approach is illustrated. The data-transformation approach is shown in the Remark section.

We will consider a CFA model with three factors and four indicators each. Factor loadings are .7. Error variances are .51. Factor correlation ranges from -0.5 to 0.5 in a uniform distribution. The model misspecification is that all cross loadings range from -0.3 to 0.3 in uniform distribution.
We will make data have high kurtosis. Let Y1 to Y4 have _t_-distribution with degrees of freedom from 2 to 5. Let Y5 to Y8 have chi-square distribution with degrees of freedom from 3 to 6. Let Y9 to Y12 have chi-square distribution with degrees of freedom from 3 to 6 but flip them between right and left (i.e., from positively skewed to negatively skewed).  

![Example 12 Model](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex12/ex12model.png)

# Syntax

The parameter model with trivial misspecification is specified:

    loading <- matrix(0, 12, 3)
    loading[1:4, 1] <- NA
    loading[5:8, 2] <- NA
    loading[9:12, 3] <- NA
    loading.mis <- matrix("runif(1, -0.2, 0.2)", 12, 3)
    loading.mis[is.na(loading)] <- 0
    LY <- bind(loading, 0.7, misspec=loading.mis)

    latent.cor <- matrix(NA, 3, 3)
    diag(latent.cor) <- 1
    RPS <- binds(latent.cor, "runif(1, -0.5, 0.5)")

    error.cor <- matrix(0, 12, 12)
    diag(error.cor) <- 1
    RTE <- binds(error.cor)

    CFA.Model <- model(LY = LY, RPS = RPS, RTE = RTE, modelType="CFA") 

Next, we need to specify the marginal distributions of indicators. To specify the marginal distributions, we need two components. First, the name of a distribution in R is needed. Let's think about the normal distribution. The name of the normal distribution in R is "norm" such that R has "pnorm", "qnorm", and "dnorm" functions. If you need the normal distribution as a marginal distribution, the "norm" will be used. In building marginal distributions, any distribution with "p", "q", and "d" in front can be used, such as "chisq", "t", "f", "gamma", and so on. In this example, the names of the distributions of all twelve indicators

    distname <- c(rep("t", 4), rep("chisq", 8))

Second, the arguments of each marginal distribution are needed. The argument of each distribution must be saved in a list:

    d1 <- list(df=2)
    d2 <- list(df=3)
    d3 <- list(df=4)
    d4 <- list(df=5)
    d5 <- list(df=3)
    d6 <- list(df=4)
    d7 <- list(df=5)
    d8 <- list(df=6)
    d9 <- list(df=3)
    d10 <- list(df=4)
    d11 <- list(df=5)
    d12 <- list(df=6)

For example, the first marginal distribution will be the _t_ distribution with the degree of freedom of 2. Next, we will combine these pieces together by the **bindDist** function. 

    dist <- bindDist(distname, d1, d2, d3, d4, d5, d6, d7, d8, d9, d10, d11, d12, 
        reverse=c(rep(FALSE, 8), rep(TRUE, 4)))

The distribution name is the first argument. Then, the arguments, **d1** to **d12**, are the characteristics of the distribution of each variable from Y1 to Y12. The reverse argument is to flip the distribution from right and left. Because we need to flip the distributions of Y9 to Y12, we need the last four elements of the vector for the reverse attribute to be **TRUE**. If we wish to make the same distribution for all variables, we can put only the characteristic of one variable, and specify the **p** argument, which is the number of variables. For example:

    dist2 <- bindDist("chisq", list(df=3), p=12, reverse=TRUE)

This is the data distribution object such that all twelve variables are chi-squared distributed with degree of freedom of 3 and all variables’ distributions are flipped. The result of the **bindDist** function is referred to as data distribution object. The **summary** function can be applied to the data distribution object to find a description of the object. Note that the multivariate copula is not specified here. Thus, the naive normal approach is used. Please see the remark section for specifying multivariate copula.

Data can be generated by **generate** function:

    dat <- generate(CFA.Model, n=200, indDist=dist)
	
The addition argument is **indDist** that is the distribution of indicators.
 
The existence of the nonnormal distribution will violate the assumption of the maximum likelihood estimator in structural equation modeling. Therefore, other estimators might be needed. The _estimator_ option can be specified by the estimator argument in data analysis:

    out <- analyze(CFA.Model, dat, estimator="mlm")

**"mlm"** is the maximum likelihood estimator with Satorra and Bentler scale correction. Other estimation options can be found in the help page of the **lavaan** function from the _lavaan_ package:

    ?lavaan

The result object can be specified and investigated:

    Output <- sim(1000, n=200, CFA.Model, indDist=dist, estimator="mlm")
    getCutoff(Output, 0.05)
    plotCutoff(Output, 0.05)
    summary(Output)

Note that all additional arguments in the **generate** and **analysis** function can be included in the **sim** function. The **indDist** is used to create nonnormal data. The estimator is used to account for violation of assumption of multivariate nonnormality in data analysis.

The figure below shows the graph provided by the **plotCutoff** function:

![Example 12 SSD](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex12/ex12fit.png)

[Here](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version03/ex12/ex12.R) is the summary of the whole script in this example.

# Remarks

## Plot Data Distribution Object

The data distribution object can be plotted by the **plotDist** function. However, the data distribution object can be plotted for only one or two variables. For two variables, the correlation between two variables is 0 by default. We can change the correlation between variables by changing the **r** argument. For example:

    g21 <- list(shape=2, rate=1)
    object <- bindDist("gamma", g21)
    plotDist(object)

The figure below shows the graph provided by the **plotDist** function with one dimension:

![Example 12 Dist One Dimension](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex12/ex12plotdistgamma.png)

    g21 <- list(shape=2, rate=1)
    n01 <- list(mean=0, sd=1)
    object2 <- bindDist(c("gamma", "norm"), g21, n01)
    plotDist(object2, r = 0.5)

The figure below shows the graph provided by the **plotDist** function with two dimensions:

![Example 12 Dist Two Dimensions](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex12/ex12plotdist1.png)

If we have the data object distribution with multiple variables already, we can select the variables by setting the **var** argument:

    g21 <- list(shape=2, rate=1)
    n01 <- list(mean=0, sd=1)
    chi2 <- list(df=2)
    object3 <- bindDist(c("gamma", "norm", "chisq"), g21, n01, chi2)
    plotDist(object3 , var=c(2,3))

The figure below shows the graph provided by the **plotDist** function with two dimensions and the **var** argument:

![Example 12 Two Dimensions Var](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex12/ex12plotdist2.png)

## Retain the Distribution Mean and Variance

If users wish to use the means and variances from the specified distribution instead of the means and variances implied from a specified model, we can specify the **keepScale** argument as **FALSE**. For example, change Line 36:

    dist <- bindDist(distname, d1, d2, d3, d4, d5, d6, d7, d8, d9, d10, d11, d12, 
        reverse=c(rep(FALSE, 8), rep(TRUE, 4)), keepScale=FALSE)

## Data-Transformation Approach for Data Generation using Copula

If users wish to use the data-transformation approach, the multivariate copula is specified in the _copula_ argument. For example, change Line 36:

    dist <- bindDist(distname, d1, d2, d3, d4, d5, d6, d7, d8, d9, d10, d11, d12, 
        reverse=c(rep(FALSE, 8), rep(TRUE, 4)), copula = gumbelCopula(2, dim = 12))

In this case, the Gumbel's (Archimedean) copula with theta of 2 is used for multivariate copula. The _dim_ argument is the number of dimension. The **bindDist** function will automatically adjust the dimension to be equal to the number of marginal distributions.

## Other lavaan arguments

In theory, any arguments in the **lavaan** function can be added in the **analyze** and **sim** functions. Some arguments are applicable and other arguments are not applicable (e.g., arguments used in translating lavaan syntax). See the list of the applicable and inapplicable arguments in the **lavaan** function [here]().

# Function Review

* **bindDist** Create data distribution object