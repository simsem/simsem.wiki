# Model Description

This example will show how to find the fit indices cutoff for nested model comparison and find the statistical power for nested model comparison when we vary sample size in simulation. We will investigate the strong invariance testing in longitudinal confirmatory factor analysis model. Like [Example 23](https://github.com/simsem/simsem/wiki/Example-23:-Nested-Model-Comparison-%28Version-0.2%29), three indicators from a common factor are measured three times. We would like to test whether the indicator intercepts are stable across time. The nested model is the model that the intercepts are equal across time. The parent model is that model that intercepts are different across time. Both parent and nested models have weak invariance (factor loadings are equal across time). We will use a simulation study to derive the cutoffs of the change in fit indices (e.g., change in CFI or chi-squared value) when the intercepts are trivially different across time (different less than or equal to .1). The factor loadings are also trivially different across time (different less than or equal to .1) to indicate that the weak invariance is approximately true.

In both nested and parent models, the loadings from Indicator 1, 4, and 7 are fixed to 1 for scale identification. The loadings from other indicators values are uniformly distributed from 0.5 to 1.5. The equality constraints are imposed on Indicator 2, 5, and 8, and 3, 6, and 9 such that the loadings in each set are forced to be equal. The factor variances in Time 1, 2, and 3 are 1, 1.2, and 1.4, respectively. All measurement error variances are 0.4. The first-order auto-correlations in factor level are .7. The second-order autocorrelation in factor level are .49. The first- and second-order auto-correlations in measurement errors are .2 and .04, respectively. The factor means are estimates and their parameter values are 0, 0.5, and 1 in Time 1, 2, and 3, respectively. In the parent model, the intercepts from Indicator 1, 4, and 7 are fixed to 0 for scale identification. The intercepts from other indicators values are uniformly distributed from -0.5 to 0.5. In the nested model, the equality constraints are imposed on the intercepts of Indicator 2, 5, and 8, and 3, 6, and 9 such that the intercepts in each set are forced to be equal. The trivial misspecification will be added into the model such that the loadings and intercepts of Indicators 2, 3, 5, 6, 8, and 9 are added by values randomly drawn from the uniform distribution from -0.1 to 0.1. That is, the factor loadings and intercepts are trivially different across time in the nested model. 

In this example, the datasets are generated from both nested model and parent model. Both groups of datasets are fitted by both nested and parent models. When the datasets from the nested model are fitted by both models, the fit indices obtained from both models should not have a large difference, which means the nested model is preferred. When the datasets from the parent model are fitted by both models, the fit indices from the nested model should be worse than the fit indices from the parent model, which means the parent model is preferred. We will find the cutoffs, as well as statistical power, to decide whether to select the nested (weak invariance) or parent (noninvariance) models when sample size in a simulation study is varied.

![Example 24 Model](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version02/ex24/ex24model.png)

# Syntax

The confirmatory factor analysis model with auto-correlations can be specified: 

    loading <- matrix(0, 9, 3)
    loading[1, 1] <- 1
    loading[2:3, 1] <- NA
    loading[4, 2] <- 1
    loading[5:6, 2] <- NA
    loading[7, 3] <- 1
    loading[8:9, 3] <- NA
    LY <- simMatrix(loading, "runif(1, 0.5, 1.5)")
      
    facCor <- matrix(NA, 3, 3)
    diag(facCor) <- 1
    facCorVal <- diag(3)
    facCorVal[1, 2] <- facCorVal[2, 1] <- 0.7
    facCorVal[2, 3] <- facCorVal[3, 2] <- 0.7
    facCorVal[1, 3] <- facCorVal[3, 1] <- 0.49
    RPS <- symMatrix(facCor, facCorVal)
      
    VE <- simVector(rep(NA, 3), c(1, 1.2, 1.4))
      
    error <- diag(9)
    error[1, 4] <- error[4, 7] <- error[4, 1] <- error[7, 4] <- NA
    error[2, 5] <- error[5, 8] <- error[5, 2] <- error[8, 5] <- NA
    error[3, 6] <- error[6, 9] <- error[6, 3] <- error[9, 6] <- NA
    error[1, 7] <- error[7, 1] <- NA
    error[2, 8] <- error[8, 2] <- NA
    error[3, 9] <- error[9, 3] <- NA
    errorVal <- diag(9)
    errorVal[1, 4] <- errorVal[4, 7] <- errorVal[4, 1] <- errorVal[7, 4] <- 0.2
    errorVal[2, 5] <- errorVal[5, 8] <- errorVal[5, 2] <- errorVal[8, 5] <- 0.2
    errorVal[3, 6] <- errorVal[6, 9] <- errorVal[6, 3] <- errorVal[9, 6] <- 0.2
    errorVal[1, 7] <- errorVal[7, 1] <- 0.04
    errorVal[2, 8] <- errorVal[8, 2] <- 0.04
    errorVal[3, 9] <- errorVal[9, 3] <- 0.04
    RTE <- symMatrix(error, errorVal)
      
    VTE <- simVector(rep(NA, 9), 0.4)

    TY <- simVector(c(0, NA, NA, 0, NA, NA, 0, NA, NA), "runif(1, -0.5, 0.5)")
      
    AL <- simVector(rep(NA, 3), c(0, 0.5, 1))
      
    longCFA <- simSetCFA(LY=LY, RPS=RPS, VE=VE, RTE=RTE, VTE=VTE, TY=TY, AL=AL)

The equality constraints for both parent and nested models are specified. The nested model will constrain both factor loadings and intercepts. The parent model will constrain only factor loadings across time: 
      
    con1 <- matrix(0, 3, 2)
    con1[1,] <- c(2, 1)
    con1[2,] <- c(5, 2)
    con1[3,] <- c(8, 3)
    rownames(con1) <- rep("LY", 3)
    con2 <- matrix(0, 3, 2)
    con2[1,] <- c(3, 1)
    con2[2,] <- c(6, 2)
    con2[3,] <- c(9, 3)
    rownames(con2) <- rep("LY", 3)
    con3 <- matrix(c(2, 5, 8), ncol=1)
    rownames(con3) <- rep("TY", 3)
    con4 <- matrix(c(3, 6, 9), ncol=1)
    rownames(con4) <- rep("TY", 3)
    
    equalCon1 <- simEqualCon(con1, con2, modelType="CFA")
    equalCon2 <- simEqualCon(con1, con2, con3, con4, modelType="CFA")

The model misspecification which add the values drawn from the uniform distribution (-0.1 to 0.1) to the factor loadings and intercepts can be specified:
         
    loadingMis <- matrix(0, 9, 3)
    loadingMis[2:3, 1] <- NA
    loadingMis[5:6, 2] <- NA
    loadingMis[8:9, 3] <- NA
    LYMis <- simMatrix(loadingMis, "runif(1, -0.1, 0.1)") 
      
    TYMis <- simVector(c(0, NA, NA, 0, NA, NA, 0, NA, NA), "runif(1, -0.1, 0.1)")
    
    longCFAMis <- simMisspecCFA(LY=LYMis, TY=TYMis)

The data and model objects for the nested model (with the equality constraint on the intercepts and factor loadings) and for the parent model (with the equality constraint on the factor loadings) can be specified:
      
    datNested <- simData(longCFA, 200, misspec=longCFAMis, equalCon=equalCon2)
    datParent <- simData(longCFA, 200, misspec=longCFAMis, equalCon=equalCon1)
      
    modNested <- simModel(longCFA, equalCon=equalCon2)
    modParent <- simModel(longCFA, equalCon=equalCon1)

The result objects fitting the nested and parent models onto the datasets created from the nested model. Note that if the seed number is the same (the seed number is fixed by default), the same data are generated by both models. The sample size, **n**, increases from 50 to 500 in both result objects.
       
    outDatNestedModNested <- simResult(NULL, datNested, modNested, n=50:500)
    outDatNestedModParent <- simResult(NULL, datNested, modParent, n=50:500)

We can find the average difference in fit indices, as well as the proportion of replications that provides significant chi-square difference test (power), by the **anova** function:
      
    anova(outDatNestedModNested, outDatNestedModParent)

Notice that the results contain the information of the power of using chi-square difference test in multiple values of sample size. Because both result objects are based on the datasets from the nested model, the power should be low.

The figure below shows the graph provided by the **anova** function when datasets are from the nested model: 

![Example 24 anova null](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version02/ex24/ex24anovanull.png)

To find the cutoff of the difference in fit indices using the Monte Carlo approach given a value of sample size, **nVal**, the **getCutoffNested** function can be used:

    cutoff <- getCutoffNested(outDatNestedModNested, outDatNestedModParent, nVal=250)

The figure below shows the graph provided by the **getCutoffNested** function: 

![Example 24 get cutoff](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version02/ex24/ex24cutoff.png)

The sampling distribution of the difference between fit indices from the nested and parent models given each value of sample size can be plotted by the **plotCutoffNested** function:

    plotCutoffNested(outDatNestedModNested, outDatNestedModParent, alpha=0.05)

The figure below shows the graph provided by the **plotCutoffNested** function: 

![Example 24 fit](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version02/ex24/ex24fit.png)

We can find the sampling distribution of the difference in fit indices if the nested model is false (the parent model is true) by specifying the data object from the parent model: 

    outDatParentModNested <- simResult(NULL, datParent, modNested, n=50:500)
    outDatParentModParent <- simResult(NULL, datParent, modParent, n=50:500)

We can also use the **anova** function to compare two simulation results of fitting nested and parent models on the datasets from the parent model: 

    anova(outDatParentModNested, outDatParentModParent)

The output will provide the power of using chi-square difference test in multiple values of sample size. Because both result objects are based on the datasets from the parent model, the power should be high.

The figure below shows the graph provided by the **anova** function when datasets are from the parent model: 

![Example 24 anova alt](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version02/ex24/ex24anovaalt.png)

We can also find the statistical power of the Monte Carlo approach for the nested model comparison given a value of sample size by the **getPowerFitNested** function: 

    getPowerFitNested(outDatParentModNested, outDatParentModParent, nullNested=outDatNestedModNested, nullParent=outDatNestedModParent, nVal=250)

The figure below shows the graph provided by the **getPowerFitNested** function when datasets from the nested model are specified: 

![Example 24 get power 1](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version02/ex24/ex24getpower1.png)

We can also find the statistical power of the Monte Carlo approach for the nested model comparison given a value of sample size and a vector of a priori cutoffs by the **getPowerFitNested** function: 

    getPowerFitNested(outDatParentModNested, outDatParentModParent, cutoff=cutoff, nVal=250)

The figure below shows the graph provided by the **getPowerFitNested** function when the derived cutoffs are specified: 

![Example 24 get power 2](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version02/ex24/ex24getpower2.png)

We can plot the statistical power given different values of sample size by logistic curves using the **plotPowerFitNested** function:

    plotPowerFitNested(outDatParentModNested, outDatParentModParent, nullNested=outDatNestedModNested, nullParent=outDatNestedModParent)

The figure below shows the graph provided by the **plotPowerFitNested** function when the simulation results of the datasets from both parent and nested models are specified: 

![Example 24 plot power 1](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version02/ex24/ex24plotpower1.png)

We can select only the logistic plot of the difference in RMSEA in the **plotPowerFitNested** function:

    plotPowerFitNested(outDatParentModNested, outDatParentModParent, nullNested=outDatNestedModNested, nullParent=outDatNestedModParent, usedFit="RMSEA")

The figure below shows the graph provided by the **plotPowerFitNested** function when the simulation results of the datasets from both parent and nested models are specified and the only RMSEA plot is selected: 

![Example 24 plot power 2](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version02/ex24/ex24plotpower2.png)

We can plot the sampling distribution of the differences in fit indices from the datasets from both nested (black dots) and parent (blue dots) models with fit indices cutoffs when the sample size is varied. The plot can be done by specifying the **logistic** argument as **FALSE** in the **plotPowerFitNested** function:

    plotPowerFitNested(outDatParentModNested, outDatParentModParent, nullNested=outDatNestedModNested, nullParent=outDatNestedModParent, logistic=FALSE)

The figure below shows the scatterplots provided by the **plotPowerFitNested** function when the simulation results of the datasets from both parent and nested models are specified: 

![Example 24 plot power 3](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version02/ex24/ex24plotpower3.png)

We can also use our theoretical cutoffs as the cutoff to retain or reject the nested model. For example, when the chi-square value is greater than 3.84 (chi-square cutoff when df = 1 and alpha = .05) or the difference in CFI is greater than 0.1, the nested model will be rejected. This cutoff can be used to find the power in a specific value of sample size by the **getPowerFitNested** function:

    cutoff2 <- c(Chi=3.84, CFI=-0.01)
    getPowerFitNested(outDatParentModNested, outDatParentModParent, cutoff=cutoff2, nVal=250, condCutoff=FALSE)

The **condCutoff** is specified as **FALSE** because the input cutoffs are applicable on any values of sample size.

The figure below shows the graph provided by the **getPowerFitNested** function when the a priori cutoffs are specified: 

![Example 24 get power 3](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version02/ex24/ex24getpower3.png)

The cutoff can be used to find the statistical power given each value of sample size and plot a logistic curve by the **plotPowerFitNested** function:

    plotPowerFitNested(outDatParentModNested, outDatParentModParent, cutoff=cutoff2)

The figure below shows the logistic curves provided by the **plotPowerFitNested** function when the a priori cutoff is specified: 

![Example 24 plot power 4](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version02/ex24/ex24plotpower4.png)

The specified cutoff can be imposed on the sampling distribution of fit indices:

    plotPowerFitNested(outDatParentModNested, outDatParentModParent, cutoff=cutoff2, logistic=FALSE)
    plotPowerFitNested(outDatParentModNested, outDatParentModParent, nullNested=outDatNestedModNested, nullParent=outDatNestedModParent, cutoff=cutoff2, logistic=FALSE)

The figure below shows the scatter plots provided by the **plotPowerFitNested** function when the a priori cutoff is specified: 

![Example 24 plot power 5](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version02/ex24/ex24plotpower5.png)

The figure below shows the graph provided by the **plotPowerFitNested** function when the a priori cutoff is specified with the simulation results of the datasets from the nested model: 

![Example 24 plot power 6](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version02/ex24/ex24plotpower6.png)

[Here](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version02/ex24/ex24.R) is the summary of the whole script in this example.
