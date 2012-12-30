# Model Description

This example demonstrates how to analyze data with this package using multiple imputation and how to use a Monte Carlo approach for model evaluation. The **PoliticalDemocracy** dataset from Bollen (1989; data are available in the _lavaan_ package) will be used. The analysis model is a mediation model among three factors. The fixed factor method of scale identification is used. The resulting standardized parameter estimates are used for data generation. Then, cross-loadings with uniform distribution from -0.2 to 0.2 are added to the parameter estimates to generate trivial model misspecification. Then, the generated data (from both real parameters and trivial misspecification) is be analyzed and provide the distribution of fit indices.

![Example 14 Model](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version02/ex14/ex14model.png)

# Syntax
	
The factor loading parameters are specified:

    loading <- matrix(0, 11, 3)
    loading[1:3, 1] <- NA
    loading[4:7, 2] <- NA
    loading[8:11, 3] <- NA
	
The regression among factors is specified:

    path <- matrix(0, 3, 3)
    path[2:3, 1] <- NA
    path[3, 2] <- NA

Because this model is a SEM, the **simParamSEM** is needed to build the model of free parameters. This function requires only the factor loading matrix and regression coefficients among factors:

    param <- simParamSEM(LY=loading, BE=path)

By default, all factor (residual) variances are fixed to 1, all exogenous factor covariances are free, all endogenous factor covariances are fixed to 0, all error variances are free, all error covariances are fixed to 0, all factor means (intercept) are fixed to 0, and all measurement intercepts are free. See the Remarks section for the manual specification of all matrices. The **PoliticalDemocracy** can be found from the _lavaan_ package:

    library(lavaan) 
    summary(PoliticalDemocracy)

To show how to analyze real data by multiple imputation, we need to impose missingness onto the data. We will use the imposeMissing function to make 3% of the data missing completely at random:

    usedData <- imposeMissing(PoliticalDemocracy, pmMCAR=0.03)

Using the **imposeMissing** function is exactly the same as making a missing object and running it. The **imposeMissing** function is built as a shortcut for imposing missing data. Now, pretend that the **usedData** is the actual data that we obtained.
	
The target variables used for the analysis are **x1** to **x3** and **y1** to **y8**. Thus, the model object is specified:

    model <- simModel(param, indLab=c(paste("x", 1:3, sep=""), paste("y", 1:8, sep="")))

The data are analyzed:

    miss <- simMissing(numImps=5)
    out <- run(model, usedData, miss)
    summary(out)

Because we need to use multiple imputation, the missing object is required. The **numImps** argument is the number of imputed data. The **miss** object is put in the **run** function to analyze data by multiple imputation.
	
Trivial model misspecification with cross-loadings ranged from -0.2 to 0.2 is specified:

    u2 <- simUnif(-0.2, 0.2)
    loading.mis <- matrix(NA, 11, 3)
    loading.mis[is.na(loading)] <- 0
    LY.mis <- simMatrix(loading.mis, "u2")
    misspec <- simMisspecSEM(LY=LY.mis)

The simulation study based on the real data with trivial model misspecification is specified by the **runFit** function and the **pValue** function is used to find the _p_ value based on the Monte Carlo approach:

    output <- runFit(model, usedData, 200, misspec=misspec, missModel=miss)
    plotCutoff(output, 0.05)
    pValue(out, output)

The figure below shows the graph provided by the **plotCutoff** function:

![Example 14 SSD](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version02/ex14/ex14fit.png)

The figure below shows the screen provided by the **pValue** function:

![Example 14 pValue](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version02/ex14/ex14pvalue.png)

Note that the **runFit** function will use the same missing data pattern on the real data imposing to all simulated data. See the Remarks section for imposing different patterns.

[Here](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version02/ex14/ex14.R) is the summary of the whole script in this example.

# Remarks

## Explicitly Specifying Parameter Object

All parameters can be explicitly specified in the **simParamSEM** function by changing Line 10:

    param <- simParamSEM(LY=loading, BE=path, PS=diag(3), TE=diag(NA, 11), AL=rep(1, 3), TY=rep(NA, 11)) 

## Full Information Maximum Likelihood

The missing data can be handled by full information maximum likelihood (instead of multiple imputation) by changing Line 23:

    output <- runFit(model, usedData, 1000, misspec=misspec)

The default of the **runFit** function is to use the full information maximum likelihood method.

## Different Missing Data Patterns

If we want to use a missing object to generate different patterns of missing data in the simulation instead of using the missing pattern from the real data, we need to build a missing object and change the **empiricalMissing** argument in the **runFit** function. For example, we 20% of the data to be missing completely at random. First, Line 15 can be changed to:

    miss <- simMissing(pmMCAR=.20, numImps=5)

Next, Line 23 can be changed by specifying the **empiricalMissing** argument as **FALSE** to generate the missing pattern by the missing object:

    output <- runFit(model, usedData, 200, misspec=misspec, empiricalMissing=FALSE, missModel=miss)

If users need complete data, a blank missing object can be specified and put in the runFit runction. The blank missing object can be specified:

    miss <- simMissing()

## Function Review

* **imposeMissing** Impose missing data onto a real data