# Model Description

This example will also show how to create nonnormal distribution. Instead of generating data directly from model-implied means and covariance matrix of observed indicators, this example uses a different approach, which will be referred as sequential method. This sequential method will generate all exogenous factors first, then endogenous factors, and then measurement errors. After that, the factor scores and error scores are combined together to get the observed scores. This sequential method will allow us to pinpoint the part inside the model that are not normally distributed. This example will show nonnormal exogenous factors. The nonnormality model can be built by the Gaussian copula approach. 

We will consider a SEM model with four factors and three indicators each. The first two factors are exogenous and influence the fourth factor. The third factor fully mediates the direct effect from the first two factors to the fourth factor. The correlation between the first and the second factors ranges from -0.5 to 0.5 in uniform distribution. The effect from the first two factors to the third factors ranges from 0.3 to 0.5 in uniform distribution. The effect from the third factor to the fourth factor ranges from 0.5 to 0.7 in uniform distribution. All exogenous factor variances are 1 and all error variances of endogenous factors are equal to the value that makes overall factor variances equal to 1. The factor loadings range from 0.7 to 0.9 in uniform distribution. The measurement variance will be made so that overall indicators variances equal to 1. 

There are three types of misspecification imposed here. First, the cross loadings ranges from -0.3 to 0.3 in uniform distribution. Second, the error correlations range in normal distribution with the mean of 0 and standard deviation of 0.1. Third, the direct effects are ranged from -0.1 to 0.1 in uniform distribution. The marginal distributions of the exogenous factors are chi-squared distribution with the degree of freedom of 5. The distributions of residuals of endogenous factors are normally distributed.

![Example 13 Model](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex13/ex13model.png)

# Syntax

The parameter model with trivial misspecification is specified:

    path.BE <- matrix(0, 4, 4)
    path.BE[3, 1:2] <- NA
    path.BE[4, 3] <- NA
    starting.BE <- matrix("", 4, 4)
    starting.BE[3, 1:2] <- "runif(1, 0.3, 0.5)"
    starting.BE[4, 3] <- "runif(1, 0.5, 0.7)"
    mis.path.BE <- matrix(0, 4, 4)
    mis.path.BE[4, 1:2] <- "runif(1, -0.1, 0.1)"
    BE <- bind(path.BE, starting.BE, misspec=mis.path.BE)

    residual.error <- diag(4)
    residual.error[1,2] <- residual.error[2,1] <- NA
    RPS <- binds(residual.error, "rnorm(1, 0.3, 0.1)")

    loading <- matrix(0, 12, 4)
    loading[1:3, 1] <- NA
    loading[4:6, 2] <- NA
    loading[7:9, 3] <- NA
    loading[10:12, 4] <- NA
    mis.loading <- matrix("runif(1, -0.3, 0.3)", 12, 4)
    mis.loading[is.na(loading)] <- 0
    LY <- bind(loading, "runif(1, 0.7, 0.9)", misspec=mis.loading)

    mis.error.cor <- matrix("rnorm(1, 0, 0.1)", 12, 12)
    diag(mis.error.cor) <- 0
    RTE <- binds(diag(12), misspec=mis.error.cor)

    SEM.Model <- model(RPS = RPS, BE = BE, LY=LY, RTE=RTE, modelType="SEM")

Next, we need to specify the distribution of factors. Again, we use a data distribution object to model the factor distributions. We create only four distribution objects to represent the distribution of four factors. 

    n1 <- list(mean = 0, sd = 0.1)
    chi5 <- list(df = 5)

    facDist <- bindDist(c("chisq", "chisq", "norm", "norm"), chi5, chi5, n1, n1)

Because Factors 1 and 2, Factor 3, and Factor 4 are in the different parts of the regression chain in sequential data generation, the multivariate distribution of the first two factors will be built first. In this case Factor 1 and 2's marginal distributions are chi-squared distributed. Then, the residual from Factor 3 is generated, which is normally distributed, and is combined with the predicted score from the first two factors. Finally, the normal residual from Factor 4 is generated and is combined with the predicted score from the other factors. 
	
The data set based on nonnormal factor distribution can be generated:

    dat <- generate(SEM.Model, n=500, sequential=TRUE, facDist=facDist)

There are two additional arguments. The **sequential** argument is to use the sequential method of data generation. The **facDist** argument is to put the factor distribution objects. 
	
The data set can be analyzed by the model template:

    out <- analyze(SEM.Model, dat, estimator="mlr")

**"mlr"** is the maximum likelihood estimator with robust Huber-White standard error with Yuan-Bentler T2 scaled test statistic. 

The result object can be specified and investigated:

    simOut <- sim(100, n=500, SEM.Model, sequential=TRUE, facDist=facDist, estimator="mlr")
    getCutoff(simOut, 0.05)
    plotCutoff(simOut, 0.05)
    summary(simOut)

The figure below shows the graph provided by the **plotCutoff** function:

![Example 13 SSD](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex13/ex13fit.png)

[Here](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version03/ex13/ex13.R) is the summary of the whole script in this example.

# Remarks

## Regression Residual Distributions

The regression residual could be nonnormally distributed. For example, the residual distribution of the third and the fourth factors are reversed chi-squared distributions with degrees of freedom of 10. The syntax in Line 32-35 can be changed:

    chi5 <- list(df = 5)
    chi10 <- list(df = 10)
    facDist <- bindDist(rep("chisq", 4), chi5, chi5, chi10, chi10, reverse=c(F, F, T, T))

## Measurement Error Distributions

The measurement error could be nonnormally distributed as well. For example, the measurement errors are a _t_-distribution with 10 degrees of freedom. The syntax in Line 32-40 can be changed:

    t10 <- list(df = 10)
    facDist <- bindDist(c("chisq", "chisq", "norm", "norm"), chi5, chi5, n1, n1)
    errorDist <- bindDist("t", t10, p=12)

    dat <- generate(SEM.Model, n=500, sequential=TRUE, facDist=facDist, errorDist=errorDist)
    out <- analyze(SEM.Model, dat, estimator="mlr")

    simOut <- sim(100, n=500, SEM.Model, sequential=TRUE, facDist=facDist, errorDist=errorDist, 
        estimator="mlr")

The data distribution object representing the measurement error distribution is added to the **errorDist** argument of the **generate** and **sim** functions. 
