# Model Description

Description

![Example 23 Model](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex23/ex23model.png)

# Syntax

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
      
    longCFA <- simSetCFA(LY=LY, RPS=RPS, VE=VE, RTE=RTE, VTE=VTE)
      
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
    equalCon <- simEqualCon(con1, con2, modelType="CFA")
      
    loadingMis <- matrix(0, 9, 3)
    loadingMis[2:3, 1] <- NA
    loadingMis[5:6, 2] <- NA
    loadingMis[8:9, 3] <- NA
    LYMis <- simMatrix(loadingMis, "runif(1, -0.1, 0.1)") 
      
    longCFAMis <- simMisspecCFA(LY=LYMis)
      
    datNested <- simData(longCFA, 200, misspec=longCFAMis, equalCon=equalCon)
    datParent <- simData(longCFA, 200, misspec=longCFAMis)
      
    modNested <- simModel(longCFA, equalCon=equalCon)
    modParent <- simModel(longCFA)
      
    outDatNestedModNested <- simResult(1000, datNested, modNested)
    outDatNestedModParent <- simResult(1000, datNested, modParent)

    anova(outDatNestedModNested, outDatNestedModParent)

The figure below shows the graph provided by the **anova** function when datasets are from the nested model: 

![Example 23 anova null](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex23/ex23anovanull.png)

    cutoff <- getCutoffNested(outDatNestedModNested, outDatNestedModParent)

The figure below shows the graph provided by the **getCutoffNested** function: 

![Example 23 get cutoff](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex23/ex23cutoff.png)

    plotCutoffNested(outDatNestedModNested, outDatNestedModParent, alpha=0.05)

The figure below shows the graph provided by the **plotCutoffNested** function: 

![Example 23 fit](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex23/ex23fit.png)

    outDatParentModNested <- simResult(1000, datParent, modNested)
    outDatParentModParent <- simResult(1000, datParent, modParent)

    anova(outDatParentModNested, outDatParentModParent)

The figure below shows the graph provided by the **anova** function when datasets are from the parent model: 

![Example 23 anova null](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex23/ex23anovaalt.png)

    getPowerFitNested(outDatParentModNested, outDatParentModParent, nullNested=outDatNestedModNested, nullParent=outDatNestedModParent)

The figure below shows the graph provided by the **getPowerFitNested** function when datasets from the nested model are specified: 

![Example 23 get power 1](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex23/ex23getpower1.png)

    getPowerFitNested(outDatParentModNested, outDatParentModParent, cutoff=cutoff)

The figure below shows the graph provided by the **getPowerFitNested** function when the derived cutoffs are specified: 

![Example 23 get power 2](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex23/ex23getpower2.png)

    plotPowerFitNested(outDatParentModNested, outDatParentModParent, nullNested=outDatNestedModNested, nullParent=outDatNestedModParent)

The figure below shows the graph provided by the **plotPowerFitNested** function when the simulation results of the datasets from both parent and nested models are specified: 

![Example 23 plot power 1](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex23/ex23plotpower1.png)

    plotPowerFitNested(outDatParentModNested, outDatParentModParent, nullNested=outDatNestedModNested, nullParent=outDatNestedModParent, usedFit="RMSEA")

The figure below shows the graph provided by the **plotPowerFitNested** function when the simulation results of the datasets from both parent and nested models are specified and the only RMSEA plot is selected: 

![Example 23 plot power 2](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex23/ex23plotpower2.png)

    cutoff2 <- c(Chi=3.84, CFI=-0.01)
    getPowerFitNested(outDatParentModNested, outDatParentModParent, cutoff=cutoff2)

The figure below shows the graph provided by the **getPowerFitNested** function when the a priori cutoffs are specified: 

![Example 23 get power 3](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex23/ex23getpower3.png)

    plotPowerFitNested(outDatParentModNested, outDatParentModParent, cutoff=cutoff2)

The figure below shows the graph provided by the **plotPowerFitNested** function when the a priori cutoff is specified: 

![Example 23 plot power 3](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex23/ex23plotpower3.png)

    plotPowerFitNested(outDatParentModNested, outDatParentModParent, nullNested=outDatNestedModNested, nullParent=outDatNestedModParent, cutoff=cutoff2)

The figure below shows the graph provided by the **plotPowerFitNested** function when the a priori cutoff is specified with the simulation results of the datasets from the nested model: 

![Example 23 plot power 4](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex23/ex23plotpower4.png)

[Here](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/ex23/ex23.R) is the summary of the whole script in this example.
