# Model Description

This example will show how to analyze data by this package. The aim of this package is not to fit structural equation models from real data. For fitting structural equation models in _R_ we reccomend the _sem_, _lavaan_ and _OpenMx_ packages. This package, rather, will use the result for data analysis as parameters in data generation of a simulation study. As a benefit, this procedure will yield a distribution of fit indices from simulated data when the hypothesized model is correct. This distribution can compare with the result of the real data. This procedure is called a Monte Carlo approach for model evaluation. 

This example will show how to analyze the Holzinger and Swineford (1939) data that have three factors with three indicators each. The data will be analyzed by confirmatory factor analysis with three factors with three indicators each. The fixed factor method of scale identification is used. The resulting standardized parameter estimates will be used for data generation. Then, cross-loadings with uniform distribution from -0.2 to 0.2 are added to the parameter estimates to generate trivial model misspecification. Then, the generated data (from both real parameters and trivial misspecification) is analyzed and provide the distribution of fit indices.

![Example 7 Model](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex7/ex7model.png)

# Syntax 

We will use the Holzinger and Swineford (1939) data can be found from the _lavaan_ package:

    library(lavaan) 
    summary(HolzingerSwineford1939)

In this example, we do not need to specify parameter values. Therefore, only parameter specifications are needed.  Thus, the matrix object, symmetric matrix object, vector object, and the specification using **model** functions are not needed. Instead, the parameter specifications can be used and combined together by the **estmodel** function (alternatively, **estmodel.cfa**, **estmodel.path**, or **estmodel.sem** for an appropriate model type). In this example, the **estmodel** function is used:

    loading <- matrix(0, 9, 3)
    loading[1:3, 1] <- NA
    loading[4:6, 2] <- NA
    loading[7:9, 3] <- NA
    cfamodel <- estmodel(LY=loading, modelType="CFA", indLab=paste("x", 1:9, sep=""))

The `loading` matrix shows which elements are freely estimated and which elements are fixed to 0. The **estmodel** function will build the analysis model. By default of this function, all factor variances are fixed to 1, all factor covariances are free, all error variances are free, all error covariances are fixed to 0, all factor means are fixed to 0, and all measurement intercepts are free. The _modelType_ argument is specified as "CFA" for confirmatory factor analysis. The _indLab_ argument is used to select a subset of variables for data analysis. The **paste("x", 1:9, sep=""))** is used to get a vector of **x1**, **x2**, **…**, **x9**, which represents the target variables in the target data set. The order of the names must be the same as the order of indicators in the analysis model. The data is analyzed:

    out <- analyze(cfamodel, HolzingerSwineford1939)

`out` is a lavaan object. We need to translate the lavaan object to model template in this package. The **model.lavaan** is used as a translator:

    datamodel <- model.lavaan(out, std=TRUE)


The data and the model object can also be used to build a simulation study based on the parameter estimates obtained from the output. The default of this package is to use standardized parameter estimates so that the trivial model misspecification can be added in a meaningful way (note that some models are not standardized, e.g., growth curve model). The simulation study is specified by the **runFit** function:

    output <- sim(200, n=nrow(HolzingerSwineford1939), datamodel)

The result of the **runFit** function is a result object. The fit index cutoff using the alpha level of .05 can be visualized by the **plotCutoff** function:

    plotCutoff(output, 0.05)

The figure below shows the graph provided by the **plotCutoff** function without trivial misspecification:

![Example 13 SSD](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex13/ex13fitnomisspec.png)

Because we have the analysis output from the real data, we can compare the fit indices obtained by the real data analysis and the fit indices from the simulation study by the **pValue** function:

    pValue(out, output)

The figure below shows the screen provided by the **pValue** function without trivial misspecification:

![Example 13 pValue](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex13/ex13pvaluenomisspec.png)

The first argument of the **pValue** function is the analysis output from the real data. The second argument is the result object from the simulation study. The **usedFit** argument can be used to select desired fit indices. The result provides two extra values: **andRule** and **orRule**. The **andRule** is based on the principle that the model is retained only when all fit indices provide good fit. The proportion is calculated from the number of replications that have all fit indices indicating a better model than the observed data. The proportion from the **andRule** is the most stringent rule in retaining a hypothesized model. The **orRule** is based on the principle that the model is retained only when at least one fit index provides good fit. The proportion is calculated from the number of replications that have at least one fit index indicating a better model than the observed data. The proportion from the **orRule** is the most lenient rule in retaining a hypothesized model. Both rules are based on only selected fit indices. The default uses seven fit indices: Chi-square, AIC, BIC, RMSEA, CFI, TLI, and SRMR.

The previous code does not account for trivial model misspecification yet. The simulated data are generated from the observed results only. Trivial model misspecification can be added by creating the misspecification object first and putting the object in the **misspec** argument of the **runFit** function:

    u2 <- simUnif(-0.2, 0.2)
    loading.mis <- matrix(NA, 9, 3)
    loading.mis[is.na(loading)] <- 0
    LY.mis <- simMatrix(loading.mis, "u2")
    misspec <- simMisspecCFA(LY=LY.mis)
    output2 <- runFit(SimModel, HolzingerSwineford1939, 1000, misspec=misspec)
    pValue(out, output2)

The figure below shows the graph provided by the **plotCutoff** function with trivial misspecification:

![Example 13 SSD 2](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex13/ex13fit.png)

The figure below shows the screen provided by the **pValue** function with trivial misspecification:

![Example 13 pValue 2](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex13/ex13pvalue.png)

From here, the **pValue** from the model with trivial misspecification will be larger than the model without trivial misspecification. Therefore, the chance to retain the hypothesized model is higher when accounting for trivial model misspecification.

[Here](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/ex13/ex13.R) is the summary of the whole script in this example.

# Remarks

## Explicitly Specifying Parameter Object

All parameters can be explicitly specified in the **simParamCFA** function by changing Line 7 as:

    facCov <- matrix(NA, 3, 3)
    diag(facCov) <- 1
    errorCov <- diag(NA, 9)
    intercept <- rep(NA, 9)
    facMean <- rep(0, 3)
    model <- simParamCFA(LY=loading, PS=facCov, TE=errorCov, TY=intercept, AL=facMean)

## Use Unstandardized Parameters

The simulated data can be generated by unstandardized parameters. The **usedStd** argument in the **runFit** function can be specified as **FALSE** to use standardized parameters for data generation. The Line 20 can be changed to :

    output2 <- runFit(SimModel, HolzingerSwineford1939, 1000, misspec=misspec, usedStd=FALSE)

## Find the Help Page of the runFit Function

Most of arguments in the **runFit** function are similar to the **simData** function or the **simResult** function. The help page can be found by:

    method?runFit

The useful arguments are **sequential** (for the sequential method for data generation) and **multicore** (for parallelization across processors).

## Select Desired Fit Indices

The **usedFit** argument in the **pValue** function can be specified so the function will find and calculate all p values based on only interested fit indices. For example, if we are interested in only RMSEA and CFI, Line 21 can be changed:

    pValue(out, output2, usedFit=c("RMSEA", "CFI"))
