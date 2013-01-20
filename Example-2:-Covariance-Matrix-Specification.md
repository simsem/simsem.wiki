# Model Description

This example is also a confirmatory factor analysis (CFA) model with three factors and three indicators each. All parameter estimates listed here are similar to the values obtained from the classic Holzinger and Swineford (1939) example (for further details see the lavaan package). All parameter estimates are provided in the Figure below.

![Example 2 Model](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex2/ex2model.png)

The manifest-variable method of scale identification is used in this example such that the first loading of each factor is fixed as 1. All factor variances are free. 

# Syntax

The factor loading is specified:

    loading <- matrix(0, 9, 3)
    loading[1:3, 1] <- c(1, NA, NA)
    loading[4:6, 2] <- c(1, NA, NA)
    loading[7:9, 3] <- c(1, NA, NA)
    loadingVal <- matrix(0, 9, 3)
    loadingVal[2:3, 1] <- c(0.6, 0.7)
    loadingVal[5:6, 2] <- c(1.1, 0.9)
    loadingVal[8:9, 3] <- c(1.2, 1.1)
    LY <- bind(loading, loadingVal)
	
The parameters of the first indicator of each factor are fixed to 1. The other nonzero loadings are free. The factor covariance is specified:

    facCov <- matrix(NA, 3, 3)
    facCovVal <- diag(c(0.8, 0.9, 0.4))
    facCovVal[lower.tri(facCovVal)] <- c(0.4, 0.2, 0.3)
    facCovVal[upper.tri(facCovVal)] <- c(0.4, 0.2, 0.3)
    PS <- binds(facCov, facCovVal)

All parameters in the factor covariance object are free. The **diag** function takes a vector and it will create a diagonal matrix with the specified vector as the diagonal elements. The **lower.tri** and **upper.tri** functions are used to extract the elements below and above diagonal line of a matrix, respectively. Finally, the error covariance matrix is specified:

    errorCov <- diag(NA, 9)
    errorCovVal <- diag(c(0.5, 1.1, 0.8, 0.4, 0.4, 0.8, 0.8, 0.5, 0.6))
    TE <- binds(errorCov, errorCovVal)

The diagonal elements of the error covariance are free, indicating that the error variances are estimated. Those three matrices can be combined together to represent the Holzinger and Swineford (1939) example:

    HS.Model <- model(LY=LY, PS=PS, TE=TE, modelType="CFA")

The result object is specified:

    Output <- sim(1000, n=200, HS.Model)

The result object can be examined:

    getCutoff(Output, 0.05)
    plotCutoff(Output, 0.05)
    summary(Output)

The figure below shows the graph provided by the **plotCutoff** function:

![Example 2 SSD](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex2/ex2fit.png)

[Here](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version03/ex2/ex2.R) is the summary of the whole script in this example.

# Remarks

## Factor Means and Measurement Intercepts

The factor means and measurement intercepts can be also specified by changing Lines 22-23 to

    AL <- bind(rep(NA, 3), 0)
    TY <- bind(c(0, NA, NA, 0, NA, NA, 0, NA, NA), 0)
    HS.Model <- model(LY=LY, PS=PS, TE=TE, AL=AL, TY=TY, modelType="CFA") 

Users may input the observed values of factor means and measurement intercepts by entering them in the second argument of the **bind** function.

## Effect Coding of Scale Identification

In effect coding, all factor loadings, factor variances, factor means, and factor intercepts are free. The scale identification is specified by nonlinear constraints between factor loadings and measurement intercepts such that the average of factor loadings within a factor is 1 and the average of measurement intercepts within a factor is 0. 

There are two steps needed to specify nonlinear constraints. First, labels must be assigned in free parameters. In this case, all factor loadings are assigned as load1, ... , load9 and all factor intercepts are assigned as int1, ... int9. All parameters with labels are treated as free.

    loading <- matrix(0, 9, 3)
    loading[1:3, 1] <- paste0("load", 1:3)
    loading[4:6, 2] <- paste0("load", 4:6)
    loading[7:9, 3] <- paste0("load", 7:9)
    loadingVal <- matrix(0, 9, 3)
    loadingVal[2:3, 1] <- c(1.4, 0.9, 0.7)
    loadingVal[5:6, 2] <- c(1.0, 1.1, 0.9)
    loadingVal[8:9, 3] <- c(0.7, 1.2, 1.1)
    LY <- bind(loading, loadingVal)

    facCov <- matrix(NA, 3, 3)
    facCovVal <- diag(c(0.8, 0.9, 0.4))
    facCovVal[lower.tri(facCovVal)] <- c(0.4, 0.2, 0.3)
    facCovVal[upper.tri(facCovVal)] <- c(0.4, 0.2, 0.3)
    PS <- binds(facCov, facCovVal)

    errorCov <- diag(NA, 9)
    errorCovVal <- diag(c(0.5, 1.1, 0.8, 0.4, 0.4, 0.8, 0.8, 0.5, 0.6))
    TE <- binds(errorCov, errorCovVal)

    AL <- bind(rep(NA, 3), c(0.2, 0.3, 0.1))
    TY <- bind(paste0("int", 1:9), c(-0.3, 0.1, 0.2, 0.1, -0.2, 0.1, 0.3, -0.1, -0.2))

Next, nonlinear constraints are assigned to those labels. Here are the constraints used in this effect-coding identification:

    con <- "
        load1 == 3 - load2 - load3
        load4 == 3 - load5 - load6
        load7 == 3 - load8 - load9
        int1 == 0 - int2 - int3
        int4 == 0 - int5 - int6
        int7 == 0 - int8 - int9
    "

Note that, in the script, four operators are allowed: `:=`, `==`, `>`, and `<`, which the definition is the same as lavaan syntax. The parameter values on the left will be assigned as the computed value on the right if the `:=` and `==` are used. Then, the script can be specified in the _con_ argument in the **model** function:

    HS.Model <- model(LY=LY, PS=PS, TE=TE, AL=AL, TY=TY, modelType="CFA", con=con)
    Output <- sim(1000, HS.Model, n=200)

## Use a list of sample data sets

Instead of using the model template to generate data, users may provide a list of sample data sets across replications to run a simulation. For example, a list of sample data sets is created:

    varnames <- c("x1", "x2", "x3", "x4", "x5", "x6", "x7", "x8", "x9")
    cm <- cov(HolzingerSwineford1939[,varnames])
    library(MASS)
    dataList <- list()
    for(i in 1:1000) {
        dataList[[i]] <- mvrnorm(200, rep(0, 9), cm) 
    }

The variable names must be specified in the model template by changing Line 23:

    HS.Model <- model(LY=LY, PS=PS, TE=TE, modelType="CFA", indLab=varnames)

The list of sample data sets should be provided in the _rawData_ argument in the **sim** function by changing Line 25:

    Output <- sim(NULL, model = HS.Model, rawData = dataList)

Note that the _nRep_ argument must be specified as NULL, the _n_ argument must be not specified, and the _generate_ argument must not be specified. 

## Use population data to run a simulation

Instead of using the model template to generate data, users may provide a population data set. The simulation will be run by randomly drawing a sample with a specified sample size. For example, a population data set with 200,000 cases is created:

    varnames <- c("x1", "x2", "x3", "x4", "x5", "x6", "x7", "x8", "x9")
    cm <- cov(HolzingerSwineford1939[,varnames])
    library(MASS)
    popData <- mvrnorm(200000, rep(0, 9), cm) 

The variable names must be specified in the model template by changing Line 23:

    HS.Model <- model(LY=LY, PS=PS, TE=TE, modelType="CFA", indLab=varnames)

The population data set should be provided in the _rawData_ argument in the **sim** function by changing Line 25:

    Output <- sim(1000, model = HS.Model, n = 200, rawData = popData)

Note that the _nRep_ and _n_ arguments must be specified and the _generate_ argument must not be specified. 
