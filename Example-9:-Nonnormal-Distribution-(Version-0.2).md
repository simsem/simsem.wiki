# Model Description

In this example and the next example, we will discuss how to create nonnormally distributed data. We have two ways to create data and model the nonnormal distribution. The first method is to create data from the model implied means and covariance matrix among indicators. This method has been used since the first example. In this example, the nonnormal distribution is created directly from the model implied means and covariance matrix among indicators.

This package uses Gaussian copula. The underlying distribution among indicators is a multivariate normal distribution. Then, users specify the marginal distribution of each indicator. The marginal distribution can be arbitrary. Then, a phantom datapoint is generated from the underlying distribution. The cumulative probabilities of the phantom datapoint with respect to each marginal distribution of the marginal distribution of the multivariate normal distribution are calculated. Then, the real data is the datapoint in a specified distribution that provides the same marginal cumulative probabilities of the phantom datapoint. 
We will consider a CFA model with three factors and four indicators each. Factor loadings are .7. Error variances are .51. Factor correlation ranges from -0.5 to 0.5 in a uniform distribution. The model misspecification is that all cross loadings range from -0.3 to 0.3 in uniform distribution.
We will make data have high kurtosis. Let Y1 to Y4 have _t_-distribution with degrees of freedom from 2 to 5. Let Y5 to Y8 have chi-square distribution with degrees of freedom from 3 to 6. Let Y9 to Y12 have chi-square distribution with degrees of freedom from 3 to 6 but flip them between right and left (i.e., from positively skewed to negatively skewed).  

![Example 9 Model](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version02/ex9/ex9model.png)

# Syntax

All relevant distribution objects are specified:

    u2 <- simUnif(-0.2, 0.2)
    u5 <- simUnif(-0.5, 0.5)
    t2 <- simT(2)
    t3 <- simT(3)
    t4 <- simT(4)
    t5 <- simT(5)
    chi3 <- simChisq(3)
    chi4 <- simChisq(4)
    chi5 <- simChisq(5)
    chi6 <- simChisq(6)

Click [here](a) to see all possible distribution objects. The **simT** function is the random _t_ distribution object. Its argument is its degree of freedom. Its non-centrality parameter can be specified as the second argument, which is 0 by default. The **simChisq** function is the random chi-squared distribution object. Its argument is its degree of freedom. Its non-centrality parameter can be specified as the second argument, which is 0 by default.  

The parameter model is specified:

    loading <- matrix(0, 12, 3)
    loading[1:4, 1] <- NA
    loading[5:8, 2] <- NA
    loading[9:12, 3] <- NA
    LX <- simMatrix(loading, 0.7)
      
    latent.cor <- matrix(NA, 3, 3)
    diag(latent.cor) <- 1
    RPH <- symMatrix(latent.cor, "u5")
      
    error.cor <- matrix(0, 12, 12)
    diag(error.cor) <- 1
    RTD <- symMatrix(error.cor)
      
    CFA.Model <- simSetCFA(LX = LX, RPH = RPH, RTD = RTD)

The trivial model misspecification is specified:

    loading.mis <- matrix(NA, 12, 3)
    loading.mis[is.na(loading)] <- 0
    LY.mis <- simMatrix(loading.mis, "u2")
      
    CFA.model.mis <- simMisspecCFA(LY=LY.mis)

Next, we need to specify the distribution of indicators. We will use a data distribution object to model the indicator distribution. The data distribution object can be created by the **simDataDist** function and list the distribution objects as the arguments of the function:

    SimDataDist <- simDataDist(t2, t3, t4, t5, chi3, chi4, chi5, chi6, chi3, chi4, chi5, chi6, reverse=c(rep(FALSE, 8), rep(TRUE, 4)))

The arguments, **t2** to **chi6**, are the distribution of each variable from Y1 to Y12. The reverse argument is to flip the distribution from right and left. Because we need to flip the distributions of Y9 to Y12, we need the last four elements of the vector for the reverse attribute to be **TRUE**. If we wish to make the same distribution for all variables, we can put only one distribution object, the **reverse** argument, and specify the **p** argument, which is the number of variables. For example:

    SimDataDist <- simDataDist(chi3, p=12, reverse=TRUE)

This is the data distribution object such that all twelve variables are chi-squared distributed with degree of freedom of 3 and all variables’ distributions are flipped. The **summary** function can be applied to the data distribution object to find a description of the object.

The data object can include a data distribution object:

    SimData <- simData(CFA.Model, 200, misspec=CFA.model.mis, indDist=SimDataDist)
	
The addition argument is **indDist** that is the distribution of indicators specification.
 
The existence of the nonnormal distribution will violate the assumption of the maximum likelihood estimator in structural equation modeling. Therefore, other estimators might be needed. The estimator option can be specified by the estimator argument when building a model object:

    SimModel <- simModel(CFA.Model, estimator="mlm")

**"mlm"** is the maximum likelihood estimator with Satorra and Bentler scale correction. Other estimation options can be found in the help page of the **sem** function from the _lavaan_ package:

    ?sem

The result object can be specified and investigated:

    Output <- simResult(1000, SimData, SimModel)
    getCutoff(Output, 0.05)
    plotCutoff(Output, 0.05)
    summary(Output)

The figure below shows the graph provided by the **plotCutoff** function:

![Example 9 SSD](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version02/ex9/ex9fit.png)

[Here](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version02/ex9/ex9.R) is the summary of the whole script in this example.

# Remarks

## Plot Data Distribution Object

The data distribution object can be plotted by the **plotDist** function. However, the data distribution object can be plotted for only one or two variables. For two variables, the correlation between two variables is 0 by default. We can change the correlation between variables by changing the **r** argument. For example:

    g21 <- simGamma(2, 1)
    n01 <- simNorm(0, 1)
    object <- simDataDist(g21)
    plotDist(object)

The figure below shows the graph provided by the **plotDist** function with one dimension:

![Example 9 Dist One Dimension](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version02/ex9/ex9plotdistgamma.png)

    object2 <- simDataDist(g21, n01)
    plotDist(object2, r=0.5)

The figure below shows the graph provided by the **plotDist** function with two dimensions:

![Example 9 Dist Two Dimensions](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version02/ex9/ex9plotdist1.png)

Note that **simGamma** is the constructor of the random gamma distribution object. If we have the data object distribution with multiple variables already, we can select the variables by setting the **var** argument:

    g21 <- simGamma(2, 1)
    n01 <- simNorm(0, 1)
    chi2 <- simChisq(2)
    obj <- simDataDist(g21, n01, chi2)
    plotDist(obj, var=c(2,3))

The figure below shows the graph provided by the **plotDist** function with two dimensions and the **var** argument:

![Example 9 Two Dimensions Var](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version02/ex9/ex9plotdist2.png)

## Retain the Distribution Mean and Variance

If users wish to use the means and variances from the specified distribution instead of the means and variances implied from a specified model, we can specify the **keepScale** argument as **FALSE**. For example, change Line 35:

    SimDataDist <- simDataDist(t2, t3, t4, t5, chi3, chi4, chi5, chi6, chi3, chi4, chi5, chi6, reverse=c(rep(FALSE, 8), rep(TRUE, 4)), keepScale=FALSE)

# Function Review

* **simDataDist** Create data distribution object