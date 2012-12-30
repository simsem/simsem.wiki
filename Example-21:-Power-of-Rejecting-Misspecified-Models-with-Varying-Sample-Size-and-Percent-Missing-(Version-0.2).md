# Model Description

This example will show the power in rejecting misspecified model when the sample size in simulation ranges from 25 to 500 and percent missing ranges from 0 to 30 percent. The null (hypothesized) model is a simplex model with five variables. In the alternative model, however, both Variables 2 and 3 are directly influenced by Variable 1 and both Variables 2 and 3 directly predict Variable 4. The datasets created by the alternative model should be rejected when fitting them to the null model. We will check for the power of rejecting the wrong model given each combination of sample size and percent missing. 

For both models, the regression coefficients are 0.4, there are no residual correlations, and the residual variances are the values making the total indicator variances equal to 1. The trivial misspecification added to the datasets created by both models are the random small direct effects of normal distribution with the mean of 0 and standard deviation of 0.05. We will see the proportion of datasets created from the alternative model rejected when fitting the null model given each sample size and percent missing. 

![Example 21 Model](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version02/ex21/ex21model.png)

# Syntax

All relevant distribution objects are specified:

    n05 <- simNorm(0, 0.05)

The null (hypothesized) population model is specified:

    path.null <- matrix(0, 5, 5)
    path.null[2, 1] <- NA
    path.null[3, 2] <- NA
    path.null[4, 3] <- NA
    path.null[5, 4] <- NA
    BE.null <- simMatrix(path.null, 0.4)
      
    residual <- diag(5)
    RPS <- symMatrix(residual)
      
    path.model.null <- simSetPath(RPS = RPS, BE = BE.null)

The trivial misspecification added in the null model is specified:

    path.null.mis <- matrix(0, 5, 5)
    path.null.mis[3:5, 1] <- NA
    path.null.mis[4:5, 2] <- NA
    path.null.mis[5, 3] <- NA
    BE.null.mis <- simMatrix(path.null.mis, "n05")
      
    path.model.null.mis <- simMisspecPath(BE = BE.null.mis)

The alternative population model is specified:

    path.alt <- matrix(0, 5, 5)
    path.alt[2:3, 1] <- NA
    path.alt[4, 2:3] <- NA
    path.alt[5, 4] <- NA
    BE.alt <- simMatrix(path.alt, 0.4)
      
    path.model.alt <- simSetPath(RPS = RPS, BE = BE.alt)

The trivial misspecification added in the alternative model is specified:

    path.alt.mis <- matrix(0, 5, 5)
    path.alt.mis[4:5, 1] <- NA
    path.alt.mis[5, 2:3] <- NA
    BE.alt.mis <- simMatrix(path.alt.mis, "n05")
      
    path.model.alt.mis <- simMisspecPath(BE = BE.alt.mis)

The data objects with trivial misspecification are specified:

    SimData.NULL <- simData(path.model.null, 500, misspec=path.model.null.mis)
    SimData.ALT <- simData(path.model.alt, 500, misspec=path.model.alt.mis)
	
The model object used to fit the datasets created from both data objects is specified:

    SimModel <- simModel(path.model.null)

The result object with varying sample size and percent missing completely at random is specified:

    Output.NULL <- simResult(NULL, SimData.NULL, SimModel, n=25:500, pmMCAR=seq(0, 0.3, 0.1))
    Output.ALT <- simResult(NULL, SimData.ALT, SimModel, n=25:500, pmMCAR=seq(0, 0.3, 0.1))
	
From here, we can find cutoffs or plot cutoffs of the correct population model:

    cutoff <- getCutoff(Output.NULL, alpha=0.05, nVal=250, pmMCARval = 0.2)
    plotCutoff(Output.NULL, alpha=0.05)
    plotCutoff(Output.NULL, alpha=0.05, useContour=FALSE)

The figure below shows the graph provided by the **plotCutoff** function:

![Example 21 Null SSD](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version02/ex21/ex21fit1.png)

The figure below shows the graph provided by the **plotCutoff** function when **useContour=FALSE**:

![Example 21 Null SSD 2](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version02/ex21/ex21fit2.png)

We can find the proportion of samples from the alternative model that was rejected in a given combination of sample size and percent missing completely at random by the **getPowerFit** function as

    getPowerFit(Output.ALT, nullObject=Output.NULL, alpha=0.05, nVal=250, pmMCARval = 0.2)

The first argument is the result object based on the alternative model or the model we wish to reject. The **nullObject** argument is the result object based on the null model or the correct model. The **alpha** argument is the alpha level. The **nVal** argument is the value of sample size that we wish to find the power. The **pmMCARval** argument is the value of proportion missing completely at random we wish to find the power. This function also uses logistic regression to predict the proportion of significance (power) given a specific sample size.

The figure below shows the graph provided by the **getPowerFit** function:

![Example 21 Power 1](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version02/ex21/ex21getPower1.png)

If the fit indices cutoffs are known, we can find the power by

    getPowerFit(Output.ALT, cutoff=cutoff, nVal=250, pmMCARval = 0.2, condCutoff=TRUE)

The **condCutoff** means whether the given cutoffs are sample size and percent missing specific, which is **TRUE** by default. 

The figure below shows the graph provided by the **getPowerFit** function when the cutoffs are specified:

![Example 21 Power 2](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version02/ex21/ex21getPower2.png)

The power can be plotted against the sample size and percent missing by a contour plot or a perspective plot (**useContour=TRUE**):

    plotPowerFit(Output.ALT, Output.NULL, alpha=0.05)
    plotPowerFit(Output.ALT, Output.NULL, alpha=0.05, useContour=FALSE)

The resulting plots are logistic curves predicting the significance result by the varying parameters, sample size and percent missing, given the alpha level is .05. If **useContour=FALSE** is specified, the three-dimensional perspective plot is showed instead of a contour plot.

The figure below shows the graph provided by the **plotPower** function when **useContour=TRUE**:

![Example 21 Power Plot 1](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version02/ex21/ex21power1.png)

The figure below shows the graph provided by the **plotPower** function when **useContour=FALSE**:

![Example 21 Power Plot 2](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version02/ex21/ex21power2.png)

Note that the package currently cannot plot overlapping three-dimensional scatterplots. Thus, the option **logistic=FALSE** is not applicable for two varying parameters.

We may set a priori cutoffs, such as RMSEA < .05, CFI > .95, TLI > .95, and SRMR < .06, and use these cutoffs to find the power:

    cutoff2 <- c(RMSEA = 0.05, CFI = 0.95, TLI = 0.95, SRMR = 0.06)
    getPowerFit(Output.ALT, cutoff=cutoff2, nVal=250, pmMCARval = 0.2, condCutoff=FALSE)

The figure below shows the graph provided by the **getPowerFit** function when the a priori cutoffs are specified:

![Example 21 Power 3](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version02/ex21/ex21getPower3.png)

The power using a priori cutoffs can be plotted:

    plotPowerFit(Output.ALT, cutoff=cutoff2)
    plotPowerFit(Output.ALT, cutoff=cutoff2, useContour=FALSE)

The figure below shows the logistic plot provided by the **plotPower** function with **cutoff2** when **useContour=TRUE**:

![Example 21 Power Plot 3](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version02/ex21/ex21power3.png)

The figure below shows the overlapping scatterplots provided by the **plotPower** function with **cutoff2** when **useContour=FALSE**:

![Example 21 Power Plot 4](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version02/ex21/ex21power4.png)

[Here](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version02/ex21/ex21.R) is the summary of the whole script in this example.
