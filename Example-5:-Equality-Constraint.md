# Model Description

This example will show how to specify a full SEM model with random parameters and a trivial model misspecification. Furthermore, this example will illustrate how to set an equality constraint. The specification of the factors and indicators in the exogenous side is similar to the syntax provided in the Example 1. In this example, we will add trivial cross-loadings as a trivial misspecification. We still need to make sure that the indicator variances are still equal to 1. The two exogenous factors predict one endogenous factor. The effect from the first factor is normally distributed with the mean of 0.6 and the standard deviation of 0.05. The effect from the second factor is uniformly distributed with the lower and the upper bounds of 0.3 and 0.5. The endogenous factor has two indicators. The factor loadings of the endogenous factor are constrained to equality in the analysis model (in order to set the scale of measurement). The endogenous factor loadings are uniformly distributed with the lower and the upper bounds of 0.6 to 0.8. The endogenous factor's error variance is the value that makes the endogenous factor's overall variance equal to 1. As a result, the regression coefficients and the factor loadings can be interpreted as standardized coefficients. However, fixing overall variances as 1 can be done only in data generation. The analysis model will fix the endogenous factor's error variance to 1 instead (not the overall variance). Therefore, the analysis result will not provide the standardized coefficients. 

We will have two types of trivial misspecification in this model. First, all possible cross loadings are in a uniform distribution from -0.2 to 0.2. Second, all possible error correlations parameters are in a normal distribution with mean of 0 and _SD_ of 0.1.

![Example 5 Model](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex5/ex5model.png)

# Syntax

For a full SEM model, four matrices are required: the factor loading matrix, the error correlation matrix, the factor regression coefficient matrix, and the factor residual covariance matrix. The factor loading matrix is specified:

    loading <- matrix(0, 8, 3)
    loading[1:3, 1] <- NA
    loading[4:6, 2] <- NA
    loading[7:8, 3] <- "con1"
    loading.start <- matrix("", 8, 3)
    loading.start[1:3, 1] <- 0.7
    loading.start[4:6, 2] <- 0.7
    loading.start[7:8, 3] <- "runif(1, 0.6, 0.8)"
    loading.trivial <- matrix("runif(1, -0.2, 0.2)", 8, 3)
    loading.trivial[is.na(loading)] <- 0
    LY <- bind(loading, loading.start, misspec=loading.trivial)
	
Note that the elements (7, 3) and (8, 3) have the same labels, `con1`. By specifying the same labels, the elements (7, 3) and (8, 3) are equally constrained. In the _misspec_ argument, note that all cross loadings are uniformly distributed from -0.2 to 0.2. The **rawDraw** function can be used to see that the loadings of the endogenous indicators are equal. We will set the error variances by default (overall indicator variances = 1). The error correlation matrix is specified:

    error.cor.trivial <- matrix("rnorm(1, 0, 0.1)", 8, 8)
    diag(error.cor.trivial) <- 1
    RTE <- binds(diag(8), misspec=error.cor.trivial) 

Note that the real error correlations are fixed to 0 and the error correlations are misspecified as the normal distribution with the mean of 0 and the standard deviation of 1. We will also set the factor error variances by default (overall factor variances = 1). The factor correlation matrix is specified:

    factor.cor <- diag(3)
    factor.cor[1, 2] <- factor.cor[2, 1] <- NA
    RPS <- binds(factor.cor, 0.5)

The factor regression coefficient matrix is specified:

    path <- matrix(0, 3, 3)
    path[3, 1:2] <- NA
    path.start <- matrix(0, 3, 3)
    path.start[3, 1] <- "rnorm(1, 0.6, 0.05)"
    path.start[3, 2] <- "runif(1, 0.3, 0.5)"
    BE <- bind(path, path.start)
	
Now, all matrices are set up. The **model** function will be used to create the set of matrices in the SEM model:

    SEM.model <- model(BE=BE, LY=LY, RPS=RPS, RTE=RTE, modelType="SEM")
	
**LY** is the factor loading matrix, **TE** is the error correlation matrix, **BE** is the regression coefficient matrix, and **RPS** is the factor (residual) correlation matrix. The `modelType="SEM"` indicates that this model template is a full SEM model. 

The **model.sem** function can be used as a shortcut for building a full SEM model template:

    SEM.model <- model.sem(BE=BE, LY=LY, RPS=RPS, RTE=RTE)

The result object can be created by

    Output <- sim(1000, n=300, SEM.model) 
    getCutoff(Output, 0.05)
    plotCutoff(Output, 0.05)
    summary(Output)

The figure below shows the graph provided by the **plotCutoff** function:

![Example 5 SSD](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex5/ex5fit.png)

[Here](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version03/ex5/ex5.R) is the summary of the whole script in this example.

# Remark

## Multiple Equality Constraints

If users wish to constrain all factor loadings within a same factor to be equal, we need multiple constraints imposed in the factor loading matrix object. 
To make this change, Lines 3-6 can be changed:

    loading <- matrix(0, 8, 3)
    loading[1:3, 1] <- "value1"
    loading[4:6, 2] <- "value2"
    loading[7:8, 3] <- "value3" 

# Functions Review

* **model.sem** A shortcut for the model function where SEM is the type of model.
