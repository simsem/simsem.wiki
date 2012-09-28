# Model Description

This example demonstrates how to analyze data with this package using multiple imputation and how to use a Monte Carlo approach for model evaluation. The **PoliticalDemocracy** dataset from Bollen (1989; data are available in the _lavaan_ package) will be used. The analysis model is a mediation model among three factors. The fixed factor method of scale identification is used. The resulting standardized parameter estimates are used for data generation. Then, cross-loadings with uniform distribution from -0.2 to 0.2 are added to the parameter estimates to generate trivial model misspecification. Then, the generated data (from both real parameters and trivial misspecification) is be analyzed and provide the distribution of fit indices.

![Example 15 Model](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex15/ex15model.png)

# Syntax
	
The **PoliticalDemocracy** from the _lavaan_ package will be used in this example:

    library(lavaan) 
    summary(PoliticalDemocracy)

The factor loading parameters are specified:

    loading <- matrix(0, 11, 3)
    loading[1:3, 1] <- NA
    loading[4:7, 2] <- NA
    loading[8:11, 3] <- NA
	
The regression among factors is specified:

    path <- matrix(0, 3, 3)
    path[2:3, 1] <- NA
    path[3, 2] <- NA

Because this model is a SEM, the **estmodel** is needed to build the model of free parameters. This function requires only the factor loading matrix and regression coefficients among factors for the model misspecification:

    param <- estmodel(LY=loading, BE=path, modelType="SEM", 
        indLab=c(paste("x", 1:3, sep=""), paste("y", 1:8, sep="")), facLab=c("ind60", "dem60", "dem65"))

The **indLab** argument is the names of target variables from the target data set, which is **x1** to **x3** and **y1** to **y8**. The **facLab** argument is the names of factors. By default, all factor (residual) variances are fixed to 1, all exogenous factor covariances are free, all endogenous factor covariances are fixed to 0, all error variances are free, all error covariances are fixed to 0, all factor means (intercept) are fixed to 0, and all measurement intercepts are free. See the help page of the **estmodel** function: 

    ?estmodel

To show how to analyze real data by multiple imputation, we need to impose missingness onto the data. We will use the imposeMissing function to make 3% of the data missing completely at random:

    usedData <- imposeMissing(PoliticalDemocracy, pmMCAR=0.03)

Using the **imposeMissing** function is exactly the same as making a missing object and running it. The **imposeMissing** function is built as a shortcut for imposing missing data. Now, pretend that the **usedData** is the actual data that we obtained.
	
The data are analyzed:

    mioption <- miss(m=5)
    out <- analyze(param, usedData, miss=mioption)
    summary(out)

Because we need to use multiple imputation, the missing object is required. The **m** argument is the number of imputed data. The `mioption` object is put in the **analyze** function to analyze data by multiple imputation.
	
Trivial model misspecification with cross-loadings ranged from -0.2 to 0.2 is specified:

    loading.mis <- matrix("runif(1, -0.2, 0.2)", 11, 3)
    loading.mis[is.na(loading)] <- 0

Next, the model template can be made from the _lavaan_ output (using standardized estimates) with the trivial misspecification in the factor loading:

    datamodel <- model.lavaan(out, std=TRUE, LY=loading.mis)

The pattern of missing data from the `usedData` can be used to impose to all simulated data. The **logical** argument in the **miss** function can be used:

    misstemplate <- miss(logical=is.na(usedData), m=5, ignoreCols="group")

The **logical** argument takes the matrix of TRUE/FALSE representing whether each data point is missing. This missing object will be used in imposing missing data to simulated data and analyzing data with missing values.

The simulation study can be made and the **pValue** function is used to find the _p_ value based on the Monte Carlo approach:

    output <- sim(1000, n=nrow(PoliticalDemocracy), datamodel, miss=misstemplate)
    plotCutoff(output, 0.05)
    pValue(out, output)

The figure below shows the graph provided by the **plotCutoff** function:

![Example 15 SSD](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex15/ex15fit.png)

The figure below shows the screen provided by the **pValue** function:

![Example 15 pValue](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex15/ex15pvalue.png)

[Here](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version03/ex15/ex15.R) is the summary of the whole script in this example.

# Remarks

## Explicitly Specifying Parameter Object

All parameters can be explicitly specified in the **estmodel** function by changing Line 13:

    param <- estmodel(LY=loading, BE=path, PS=diag(3), TE=diag(NA, 11), AL=rep(1, 3), TY=rep(NA, 11), 
        modelType="SEM", indLab=c(paste("x", 1:3, sep=""), paste("y", 1:8, sep="")), 
        facLab=c("ind60", "dem60", "dem65"))

## Full Information Maximum Likelihood

The missing data can be handled by full information maximum likelihood (instead of multiple imputation) by changing Line 16-17 in real data analysis:

    out <- analyze(param, usedData)

and by changing Lines 23-24:

    misstemplate <- miss(logical=is.na(usedData), ignoreCols="group")
    output <- sim(1000, n=nrow(PoliticalDemocracy), datamodel, miss=misstemplate)

That is, the **m** argument is not specified or set to 0. 

## Function Review

* **imposeMissing** Impose missing data onto a real data