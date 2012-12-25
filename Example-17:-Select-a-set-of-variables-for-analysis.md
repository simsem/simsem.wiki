# Model Description

This example model has three factor each measured over three timepoints (a cross-lagged panel model). The three factors have mediational relationship: Factor 1 causes Factor 2 and then Factor 2 causes Factor 3. The causal regression coefficient ranges from 0.3 to 0.5 and is constant across time. The autoregressive regression paths range from 0.5 to 0.7 and is constant across time. The factor residual variances in the same variables across time are equal. The factor residual variances values of each variable are the values that make the total factor variances in Time 2 equal 1. 

Each factor has three indicators each. Factor loadings range from 0.5 to 0.7. The factor loadings from the same factor and the same indicator are constant across time. Measurement error variance values are set such that the indicator variances will equal 1. The measurement errors from the same indicators are the same across time. The first-order measurement error correlation from the same indicators is 0.2 and the second-order error correlation is 0.04. The relationship is shown in the figure below.

![Example 17 Model 1](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex17/ex17modelgen.png)

Then, the data will be analyzed by two models. First, the simulated data are analyzed by longitudinal mediation model described above. Second, the only data from Time 3 are observed. We analyze it by cross-sectional mediation analysis as the model described below.

![Example 17 Model 2](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex17/ex17modelrun.png)

# Syntax

As shown in [Example 5](https://github.com/simsem/simsem/wiki/Example-5:-Equality-Constraint), population values will be constrained by common labels. First, a path coefficient matrix is specified:

    path <- matrix(0, 9, 9)
    path[4, 1] <- path[7, 4] <- "con1"
    path[5, 2] <- path[8, 5] <- "con2"
    path[6, 3] <- path[9, 6] <- "con3"
    path[5, 1] <- path[8, 4] <- "con4"
    path[6, 2] <- path[9, 5] <- "con5"
    pathVal <- matrix(0, 9, 9)
    pathVal[4, 1] <- pathVal[7, 4] <- "runif(1, 0.5, 0.7)"
    pathVal[5, 2] <- pathVal[8, 5] <- "runif(1, 0.5, 0.7)"
    pathVal[6, 3] <- pathVal[9, 6] <- "runif(1, 0.5, 0.7)"
    pathVal[5, 1] <- pathVal[8, 4] <- "runif(1, 0.3, 0.5)"
    pathVal[6, 2] <- pathVal[9, 5] <- "runif(1, 0.3, 0.5)"
    BE <- bind(path, pathVal)

The factor correlation matrix is specified:
 
    facCor <- diag(9)
    facCor[1, 2] <- facCor[2, 1] <- NA
    facCor[1, 3] <- facCor[3, 1] <- NA
    facCor[2, 3] <- facCor[3, 2] <- NA
    RPS <- binds(facCor, "runif(1, 0.3, 0.5)")

The factor loading matrix is specified:

    loading <- matrix(0, 27, 9)
    loading[1:3, 1] <- c("con6", "con7", "con8")
    loading[4:6, 2] <- c("con9", "con10", "con11")
    loading[7:9, 3] <- c("con12", "con13", "con14")
    loading[10:12, 4] <- c("con6", "con7", "con8")
    loading[13:15, 5] <- c("con9", "con10", "con11")
    loading[16:18, 6] <- c("con12", "con13", "con14")
    loading[19:21, 7] <- c("con6", "con7", "con8")
    loading[22:24, 8] <- c("con9", "con10", "con11")
    loading[25:27, 9] <- c("con12", "con13", "con14")
    LY <- bind(loading, "runif(1, 0.5, 0.7)")

The measurement error correlation matrix is specified: 

    errorCor <- diag(27)
    errorCor[1, 10] <- errorCor[10, 19] <- NA
    errorCor[2, 11] <- errorCor[11, 20] <- NA
    errorCor[3, 12] <- errorCor[12, 21] <- NA
    errorCor[4, 13] <- errorCor[13, 22] <- NA
    errorCor[5, 14] <- errorCor[14, 23] <- NA
    errorCor[6, 15] <- errorCor[15, 24] <- NA
    errorCor[7, 16] <- errorCor[16, 25] <- NA
    errorCor[8, 17] <- errorCor[17, 26] <- NA
    errorCor[9, 18] <- errorCor[18, 27] <- NA
    errorCor[1, 19] <- NA
    errorCor[2, 20] <- NA
    errorCor[3, 21] <- NA
    errorCor[4, 22] <- NA
    errorCor[5, 23] <- NA
    errorCor[6, 24] <- NA
    errorCor[7, 25] <- NA
    errorCor[8, 26] <- NA
    errorCor[9, 27] <- NA
    errorCor <- errorCor + t(errorCor)
    diag(errorCor) <- 1
    errorCorVal <- diag(27)
    errorCorVal[1, 10] <- errorCorVal[10, 19] <- 0.2
    errorCorVal[2, 11] <- errorCorVal[11, 20] <- 0.2
    errorCorVal[3, 12] <- errorCorVal[12, 21] <- 0.2
    errorCorVal[4, 13] <- errorCorVal[13, 22] <- 0.2
    errorCorVal[5, 14] <- errorCorVal[14, 23] <- 0.2
    errorCorVal[6, 15] <- errorCorVal[15, 24] <- 0.2
    errorCorVal[7, 16] <- errorCorVal[16, 25] <- 0.2
    errorCorVal[8, 17] <- errorCorVal[17, 26] <- 0.2
    errorCorVal[9, 18] <- errorCorVal[18, 27] <- 0.2
    errorCorVal[1, 19] <- 0.04
    errorCorVal[2, 20] <- 0.04
    errorCorVal[3, 21] <- 0.04
    errorCorVal[4, 22] <- 0.04
    errorCorVal[5, 23] <- 0.04
    errorCorVal[6, 24] <- 0.04
    errorCorVal[7, 25] <- 0.04
    errorCorVal[8, 26] <- 0.04
    errorCorVal[9, 27] <- 0.04
    errorCorVal <- errorCorVal + t(errorCorVal)
    diag(errorCorVal) <- 1
    RTE <- binds(errorCor, errorCorVal)

Here is a tricky part. For data generation, the residual factor variances at Time 2 and Time 3 are equally constrained and the the total factor variances at Time 2 are 1. Therefore, the _VE_ object is used to set the total factor variance and equality constraints are applied here as well. In the default setting, the equality constraints will be applied to the total variance. We will show later that the residual variances can be equally constrained instead.

    VE <- bind(c(NA, NA, NA, "con15", "con16", "con17", "con15", "con16", "con17"), 1)
	
The set of SEM object for the longitudinal mediation model is specified:

    longMed <- model(BE=BE, RPS=RPS, LY=LY, RTE=RTE, VE=VE, modelType="SEM")

The simulated data can be generated:

    dat <- generate(longMed, 200, params=TRUE, createOrder =c(3, 2, 1))

The _createOrder_ argument represents the order of three steps in data generation: 1 = impose equality/nonequality constraints, 2 = impose misspecifiecation, and 3 = fill unspecified parameters (e.g., fill residual variance when total variance is specified). In this case, we wish to fill residual variances first and then impose equality constraints on the residual variances. Thus, the order of data generation should have 3 before 1--the position of 2 does not matter because the misspecification is not specified.

The result object can be created in order to create data and analyze generated data from the longitudinal model:

    output <- sim(1000, n=200, longMed, createOrder =c(3, 2, 1))
    getCutoff(output, 0.05)
    plotCutoff(output, 0.05)
    summary(output)

The _createOrder_ argument needs to be specified here as well.

The figure below shows the graph provided by the **plotCutoff** function of the first analysis model:

![Example 17 SSD 1](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex17/ex17fit1.png)

The model template used to analyze data by cross-sectional mediation model is specified:

    LY2 <- matrix(0, 9, 3)
    LY2[1:3, 1] <- NA
    LY2[4:6, 2] <- NA
    LY2[7:9, 3] <- NA
    
    BE2 <- matrix(0, 3, 3)
    BE2[2,1] <- NA
    BE2[3,2] <- NA
    crossMed <- estmodel(LY=LY2, BE=BE2, indLab=paste0("y", 19:27), modelType="SEM")

The result object that generates data from longitudinal model and analyzes data by cross-sectional model can be specified:

    output2 <- sim(1000, n=200, crossMed, generate=longMed, createOrder = c(3, 2, 1))
    getCutoff(output2, 0.05)
    plotCutoff(output2, 0.05)
    summary(output2)

The figure below shows the graph provided by the **plotCutoff** function of the second analysis model:

![Example 17 SSD 2](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex17/ex17fit2.png)

Note that the **indLab** argument in the **simModel** function is used to extract the variables from the third timepoint.

[Here](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version03/ex17/ex17.R) is the summary of the whole script in this example.

# Remarks

## Order of Adding Model Misspecification

If a model misspecification is added in this model, we can control the program order of 1) applying the equality constraint, 2) adding the model misspecification, and 3) filling unspecified parameters. For example, as a trivial misspecification, the direct effect from Factor 1 to Factor 3 is distributed as normal distribution with the mean of 0 and standard deviation of 0.05. The model misspecification can be specified by changing Line 15:

    pathMis <- matrix(0, 9, 9)
    pathMis[6, 1] <- pathMis[9, 4] <- "rnorm(1, 0, 0.05)"
    BE <- bind(path, pathVal, misspec = pathMis)

The _createOrder_ argument in the **sim** and **generate** functions can be specified. For example, c(2, 3, 1) might be desirable here because the model misspecification is added first, the residual variances are calculated, and finally the equality constraints are imposed.

## See the Data Generation Parameters

Users may wish to see the draws of data-generation parameters. Researchers can use **draw** function to see the parameter values:

    draw(longMed, createOrder = c(3, 2, 1))

In the model without misspecification, the parameters are provided only. In model with misspecification, the real parameters, the real combined with misspecified parameters, and the misspecified parameters only are provided. This set of parameters can also be requested from the **generate** function by specifying the _params_ argument as TRUE:

    generate(longMed, 200, createOrder = c(3, 2, 1), params=TRUE)
