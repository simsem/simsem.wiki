# Model Description

This example is also a confirmatory factor analysis (CFA) model with three factors and three indicators each. All parameter estimates listed here are similar to the values obtained from the classic Holzinger and Swineford (1939) example (for further details see the lavaan package). All parameter estimates are provided in the Figure below.

![Example 2 Model](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex2/ex2model.png)

The manifest-variable method of scale identification is used in this example such that the first loading of each factor is fixed as 1. All factor variances are free. 

# Syntax

The lavaan syntax for data generation can be specified:

    popModel <- "
        f1 =~ 1*y1 + 0.6*y2 + 0.7*y3
        f2 =~ 1*y4 + 1.1*y5 + 0.9*y6
        f3 =~ 1*y7 + 1.2*y8 + 1.1*y9
        f1 ~~ 0.8*f1
        f2 ~~ 0.9*f2
        f3 ~~ 0.4*f3
        f1 ~~ 0.4*f2
        f1 ~~ 0.2*f3
        f2 ~~ 0.3*f3
        y1 ~~ 0.5*y1
        y2 ~~ 1.1*y2
        y3 ~~ 0.8*y3
        y4 ~~ 0.4*y4
        y5 ~~ 0.4*y5
        y6 ~~ 0.8*y6
        y7 ~~ 0.8*y7
        y8 ~~ 0.5*y8
        y9 ~~ 0.6*y9
    "

`=~` represents	factor loadings from the factor on the left hand side to the indicator on the right hand side. `~~` represents the covariances among indicators or covariances among factors. The parameter values are specified before asterisks. The lavaan script for data analysis can be specified:

    analyzeModel <- "
        f1 =~ y1 + y2 + y3
        f2 =~ y4 + y5 + y6
        f3 =~ y7 + y8 + y9
    "

A Monte Carlo simulation can be implemented by the `sim` function:

    Output <- sim(1000, analyzeModel, n=200, generate=popModel, lavaanfun = "cfa")

The first argument, `nRep`, is the number of replications. The second argument, `model`, is the data-analysis model. The `n` argument is a target sample size, The `generate` argument is the data-generation model. The `lavaanfun` argument is the function used in data analysis, which can be "cfa", "sem", "growth", or "lavaan". The default is the "lavaan" function.

If researchers have additional arguments in the "cfa" function to be added, the researchers can simply list them in the `sim` function, such as

    Output <- sim(1000, analyzeModel, n=200, generate=popModel, lavaanfun = "cfa", std.lv = FALSE)

The `std.lv` argument is used to standardize latent variables such that factor means are fixed to 0 and factor variances are fixed to 1. In this example, because the data-generation model uses the marker-variable method for scale identification. The `std.lv` should be **FALSE**.

After submitting this command, the program will simulate 1000 datasets and analyze each of the datasets by the specified model. The output are summarized in the result object. The result object contains all information from each replication in the simulation (e.g., parameter estimates, standard errors, fit indices values, and parameter values) and can be used to summarize results from the simulation:

    summary(Output)

The figure below shows the output of the **summary** function:

![Example 2 Result Object Summary 1](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version05/ex2/ex2result1.png)

![Example 2 Result Object Summary 2](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version05/ex2/ex2result2.png)

The summary on the screen has mainly three sections: the fit indices cutoffs based on each alpha level, the summary of parameter estimates and standard errors, and the correlation among fit indices. For the cutoffs, note that the larger the alpha level, the more lenient the cutoffs are. For the parameter estimates and the standard errors, there are seven columns provided:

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

![Example 2 Result Object Summary Fit](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version05/ex2/ex2summaryFit.png)

If users want the parameter estimates and the standard errors of all replications only, the **summaryParam** function can be used:

    summaryParam(Output)

The figure below shows the output of the **summaryParam** function:

![Example 2 Result Object Summary Parameter](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version05/ex2/ex2summaryparam.png)

The result object are ready for creating the sampling distribution of fit indices. You can find a fit indices cutoff based on the percentile point of the sampling distribution of fit indices. For example, we wish to find the 95th percentile (alpha level = .05). The **getCutoff** function can be used:

    getCutoff(Output, 0.05)

The first argument is the result object. The second argument is the alpha level. 

The figure below shows the output of the **summaryParam** function:

![Example 2 Get Cutoff](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version05/ex2/ex2getcutoff.png)

You can see the sampling distribution of fit indices with the cutoffs in a set of figures:

    plotCutoff(Output, 0.05)

The figure below shows the graph provided by the **plotCutoff** function:

![Example 2 SSD](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version05/ex2/ex2fit.png)

The result object is set in a specific seed number (i.e., 123321). Therefore, the result should be replicated. The seed number could be changed by adding the **seed** argument in the **sim** function:

    Output <- sim(1000, analyzeModel, n=200, generate=popModel, lavaanfun = "cfa", seed=751785)

If users who have a computer with multiple processors, this package can ask _R_ to run with multiple processors by setting the **multicore** argument as **TRUE**: 

    Output <- sim(1000, analyzeModel, n=200, generate=popModel, lavaanfun = "cfa", multicore=TRUE)

The default is to use the maximum numbers of the processors in the machine. The users can specify their desired number of processors by adding the **numProc** argument:

    Output <- sim(1000, analyzeModel, n=200, generate=popModel, lavaanfun = "cfa", multicore=TRUE, numProc=2)

[Here](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version05/ex2/ex2.R) is the summary of the whole script in this example.

# Remarks

## Use a list of sample data sets

Instead of using the model template to generate data, users may provide a list of sample data sets across replications to run a simulation. For example, a list of sample data sets is created:

    varnames <- c("x1", "x2", "x3", "x4", "x5", "x6", "x7", "x8", "x9")
    cm <- cov(HolzingerSwineford1939[,varnames])
    library(MASS)
    dataList <- list()
    for(i in 1:1000) {
        dataList[[i]] <- mvrnorm(200, rep(0, 9), cm) 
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
