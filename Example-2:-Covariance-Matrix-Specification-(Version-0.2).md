# Model Description

This example is also a confirmatory factor analysis (CFA) model with three factors and three indicators each. All parameter estimates listed here are similar to the values obtained from the classic Holzinger and Swineford (1939) example (for further details see the lavaan package). All parameter estimates are provided in the Figure below.

![Example 2 Model](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version02/ex2/ex2model.png)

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
    LY <- simMatrix(loading, loadingVal)
	
The parameters of the first indicator of each factor are fixed to 1. The other nonzero loadings are free. The factor covariance is specified:

    facCov <- matrix(NA, 3, 3)
    facCovVal <- diag(c(0.8, 0.9, 0.4))
    facCovVal[lower.tri(facCovVal)] <- c(0.4, 0.2, 0.3)
    facCovVal[upper.tri(facCovVal)] <- c(0.4, 0.2, 0.3)
    PS <- symMatrix(facCov, facCovVal)

All parameters in the factor covariance object are free. The **diag** function takes a vector and it will create a diagonal matrix with the specified vector as the diagonal elements. The **lower.tri** and **upper.tri** functions are used to extract the elements below and above diagonal line of a matrix, respectively. Finally, the error covariance matrix is specified:

    errorCov <- diag(NA, 9)
    errorCovVal <- diag(c(0.5, 1.1, 0.8, 0.4, 0.4, 0.8, 0.8, 0.5, 0.6))
    TE <- symMatrix(errorCov, errorCovVal)

The diagonal elements of the error covariance are free, indicating that the error variances are estimated. Those three matrices can be combined together to represent the Holzinger and Swineford (1939) example:

    HS.Model <- simSetCFA(LY=LY, PS=PS, TE=TE)

The data object, model object, and the result object is specified:

    SimData <- simData(HS.Model, 200)
    SimModel <- simModel(HS.Model)
    Output <- simResult(1000, SimData, SimModel)

The result object can be examined:

    getCutoff(Output, 0.05)
    plotCutoff(Output, 0.05)
    summary(Output)

The figure below shows the graph provided by the **plotCutoff** function:

![Example 2 SSD](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version02/ex2/ex2fit.png)

[Here](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version02/ex2/ex2.R) is the summary of the whole script in this example.

# Remarks

## Factor Means and Measurement Intercepts

The factor means and measurement intercepts can be also specified by changing Lines 22-23 to

    AL <- simVector(rep(NA, 3), 0)
    TY <- simVector(c(0, NA, NA, 0, NA, NA, 0, NA, NA), 0)
    HS.Model <- simSetCFA(LY=LY, PS=PS, TE=TE, AL=AL, TY=TY) 

Users may input the observed values of factor means and measurement intercepts by entering them in the second argument of the **simVector** function.
