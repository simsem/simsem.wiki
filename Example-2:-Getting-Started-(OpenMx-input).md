# Model Description

This example is a confirmatory factor analysis (CFA) model with three factors and three indicators each. All parameter estimates listed here are similar to the values obtained from the classic Holzinger and Swineford (1939) example (for further details see the lavaan package). All parameter estimates are provided in the Figure below.

![Example 2 Model](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex2/ex2model.png)

The manifest-variable method of scale identification is used in this example such that the first loading of each factor is fixed as 1. All factor variances are free. 

# Syntax

To create data by an OpenMx object, users simply set up an OpenMx model without any data (no `mxData` in the model). The model may have a data set but the program will ignore the data inside the model. The program will use starting values as the population values to generate data.

In this example, a RAM objective is used to build a model. Four components are needed: A (regression coefficient matrix), S (covariance matrix), F (filter matrix), and M (mean/intercept matrix). There are a total of 12 variables in the model: x1-x9 and f1-f3. 

The population values of the A matrix would be

    Avalues <- matrix(0, 12, 12)
    Avalues[1:3, 10] <- c(1, 0.6, 0.7) # Factor loadings from f1 to x1-x3
    Avalues[4:6, 11] <- c(1, 1.1, 0.9) # Factor loadings from f2 to x4-x6
    Avalues[7:9, 12] <- c(1, 1.2, 1.1) # Factor loadings from f3 to x7-x9

The free parameters of the A matrix would be

    Afree <- matrix(FALSE, 12, 12)
    Afree[1:3, 10] <- c(FALSE, TRUE, TRUE) # The marker-variable approach is used
    Afree[4:6, 11] <- c(FALSE, TRUE, TRUE)
    Afree[7:9, 12] <- c(FALSE, TRUE, TRUE)

The A matrix can be specified:

    A <- mxMatrix(type="Full", nrow=12, ncol=12, values=Avalues, free=Afree, byrow=TRUE, name="A")

The population values of the S matrix would be

    # Error variances of nine indicators and then the variances of three factors
    Svalues <- diag(c(0.5, 1.1, 0.8, 0.4, 0.4, 0.8, 0.8, 0.5, 0.6, 0.8, 0.9, 0.4)) 
    # Factor covariances
    Svalues[10, 11] <- Svalues[11, 10] <- 0.4 # Covariance between f1 and f2
    Svalues[10, 12] <- Svalues[12, 10] <- 0.2 # Covariance between f1 and f3
    Svalues[11, 12] <- Svalues[12, 11] <- 0.3 # Covariance between f2 and f3

The free parameter of the S matrix would be

    Sfree <- matrix(FALSE, 12, 12)
    diag(Sfree) <- TRUE
    Sfree[10, 11] <- Sfree[11, 10] <- TRUE
    Sfree[10, 12] <- Sfree[12, 10] <- TRUE
    Sfree[11, 12] <- Sfree[12, 11] <- TRUE

The S matrix can be specified

    S <- mxMatrix(type="Symm", nrow=12, ncol=12, values=Svalues, free=Sfree, byrow=TRUE, name="S")

The F matrix can be specified. The number of row represents the number of indicators. The number of columns represents the number of indicators and factors.

    Fvalues <- cbind(diag(9), matrix(0, 9, 3))
    F <- mxMatrix(type="Full", nrow=9, ncol=12, free=FALSE, values=Fvalues, byrow=TRUE, name="F")

The population values of the M matrix would be

    Mvalues <- rep(0, 12)

The free parameter of the M matrix would be

    Mfree <- c(rep(TRUE, 9), rep(FALSE, 3))

The M matrix can be specified

    M <- mxMatrix(type="Full", nrow=1, ncol=12, values=Mvalues, free=Mfree, name="M")

After all matrices in the RAM model are specified, the OpenMx model can be built:

    popModel <- mxModel("Three Factor Model",
        type="RAM", 
        A, S, F, M,
        mxRAMObjective("A","S","F","M", dimnames=c(paste0("x", 1:9), "f1", "f2", "f3"))
    )

Note that this model does not have any data set. A data set can be generated from the model by **generate** function:

    dat <- generate(popModel, n = 200)

The first argument is an OpenMx object. The second argument is the sample size.

The data set can be attached to the OpenMx object and analyzed by the **analyze** function:

    out <- analyze(popModel, dat)
    summary(out)

The first argument is an OpenMx model. The second argument is the target data set. Note that this object does not have extensive information about practical fit indices and standardized parameters. Users may use the `fitMeasuresMx` function from the `semTools` package to get those fit indices:

    library(semTools)
    fitMeasuresMx(out)

Users may use the `standardizeMx` function in the `semTools` package to obtain the standardized parameters when the RAM model is used

    standardizeMx(out, free=TRUE)

The first argument is the analyzed OpenMx object and the second argument is whether the standardized parameters for free parameters are shown only or the standardized parameters for both fixed and free parameters are shown.

A Monte Carlo simulation can be implemented by the `sim` function:

    Output <- sim(1000, popModel, n = 200, generate = popModel, mxFit = TRUE)

The first argument, `nRep`, is the number of replications. The second argument, `model`, is the data-analysis model. The `n` argument is a target sample size. The `generate` argument is the data-generation model. If the data-analysis model and data-generation model are the same, the `generate` argument does not have to be specified. The `mxFit` argument is whether to request practical fit indices information from the `fitMeasuresMx` function specified above. The default is **FALSE**. Note that the speed of requesting practical fit indices are much slower.

After submitting this command, the program will simulate 1000 datasets and analyze each of the datasets by the specified model. The output are summarized in the result object. The result object contains all information from each replication in the simulation (e.g., parameter estimates, standard errors, fit indices values, and parameter values) and can be used to summarize results from the simulation:

    summary(Output)

The figure below shows the output of the **summary** function:

![Example 2 Result Object Summary 1](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version05mx/ex2/ex2result1.png)

![Example 2 Result Object Summary 2](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version05mx/ex2/ex2result2.png)

The summary on the screen has mainly three sections: the fit indices cutoffs based on each alpha level, the summary of parameter estimates and standard errors, and the correlation among fit indices. For the cutoffs, note that the larger the alpha level, the more lenient the cutoffs are. For the parameter estimates and the standard errors, there are nine columns provided:

1. _Estimate.Average_: Average of parameter estimates
2. _Estimate.SD_: Standard deviation of parameter estimates (the empirical standard errors)
3. _Average.SE_: Average of standard errors of each parameter estimate
4. _Power_: The proportion of significant parameter estimates
5. _Std.Est_: Average of standardized parameter estimates
6. _Std.SD_: Standard deviation of standardized parameter estimates (the empirical standard errors) 
7. _Average.Param_: Population parameter values underlying simulated data
8. _Average.Bias_: Average relative bias of parameter estimates 
(relative bias = (population parameter - average parameter estimate)/ population parameter
9. _Coverage_: Proportion replication with confidence intervals containing the population parameter values.

If users want the fit indices cutoffs, the **summaryFit** function can be used:

    summaryFit(Output)

The figure below shows the output of the **summaryFit** function:

![Example 2 Result Object Summary Fit](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version05mx/ex2/ex2summaryFit.png)

If users want the parameter estimates and the standard errors of all replications only, the **summaryParam** function can be used:

    summaryParam(Output)

The figure below shows the output of the **summaryParam** function:

![Example 2 Result Object Summary Parameter](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version05mx/ex2/ex2summaryparam.png)

The result object are ready for creating the sampling distribution of fit indices. You can find a fit indices cutoff based on the percentile point of the sampling distribution of fit indices. For example, we wish to find the 95th percentile (alpha level = .05). The **getCutoff** function can be used:

    getCutoff(Output, 0.05)

The first argument is the result object. The second argument is the alpha level. 

The figure below shows the output of the **summaryParam** function:

![Example 2 Get Cutoff](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version05mx/ex2/ex2getcutoff.png)

You can see the sampling distribution of fit indices with the cutoffs in a set of figures:

    plotCutoff(Output, 0.05)

The figure below shows the graph provided by the **plotCutoff** function:

![Example 2 SSD](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version05mx/ex2/ex2fit.png)

The result object is set in a specific seed number (i.e., 123321). Therefore, the result should be replicated. The seed number could be changed by adding the **seed** argument in the **sim** function:

    Output <- sim(1000, popModel, n = 200, mxFit = TRUE, seed=751785)

If users who have a computer with multiple processors, this package can ask _R_ to run with multiple processors by setting the **multicore** argument as **TRUE**: 

    Output <- sim(1000, popModel, n = 200, mxFit = TRUE, multicore=TRUE)

The default is to use the maximum numbers of the processors in the machine. The users can specify their desired number of processors by adding the **numProc** argument:

    Output <- sim(1000, popModel, n = 200, mxFit = TRUE, multicore=TRUE, numProc=2)

[Here](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version05mx/ex2/ex2.R) is the summary of the whole script in this example.

# Remarks

## Use a list of sample data sets

Instead of using the model template to generate data, users may provide a list of sample data sets across replications to run a simulation. For example, a list of sample data sets is created:

    varnames <- c("x1", "x2", "x3", "x4", "x5", "x6", "x7", "x8", "x9")
    cm <- cov(HolzingerSwineford1939[,varnames])
    library(MASS)
    dataList <- list()
    for(i in 1:1000) {
        dataList$i <- mvrnorm(200, rep(0, 9), cm) 
    }

The variable names must be correctly specified in the lavaan script for data analysis by changing Lines 24-28:

    analyzeModel <- "
        f1 =~ x1 + x2 + x3
        f2 =~ x4 + x5 + x6
        f3 =~ x7 + x8 + x9
    "

The list of sample data sets should be provided in the _rawData_ argument in the **sim** function by changing Line 30:

    Output <- sim(NULL, model = analyzeModel, rawData = dataList, lavaanfun = "cfa")

Note that the _nRep_ argument must be specified as NULL, the _n_ argument must be not specified, and the _generate_ argument must not be specified. 

## Use population data to run a simulation

Instead of using the model template to generate data, users may provide a population data set. The simulation will be run by randomly drawing a sample with a specified sample size. For example, a population data set with 200,000 cases is created:

    varnames <- c("x1", "x2", "x3", "x4", "x5", "x6", "x7", "x8", "x9")
    cm <- cov(HolzingerSwineford1939[,varnames])
    library(MASS)
    popData <- mvrnorm(200000, rep(0, 9), cm) 

The variable names must be correctly specified in the lavaan script for data analysis by changing Lines 24-28:

    analyzeModel <- "
        f1 =~ x1 + x2 + x3
        f2 =~ x4 + x5 + x6
        f3 =~ x7 + x8 + x9
    "

The list of sample data sets should be provided in the _rawData_ argument in the **sim** function by changing Line 30:

    Output <- sim(1000, model = analyzeModel, n = 200, rawData = popData, lavaanfun = "cfa")

Note that the _nRep_ and _n_ arguments must be specified and the _generate_ argument must not be specified. 
