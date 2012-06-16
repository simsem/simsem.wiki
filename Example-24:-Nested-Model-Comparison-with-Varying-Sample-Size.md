# Model Description

Description

![Example 24 Model](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex24/ex24model.png)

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

    TY <- simVector(c(0, NA, NA, 0, NA, NA, 0, NA, NA), "runif(1, -0.5, 0.5)")
      
    AL <- simVector(rep(NA, 3), c(0, 0.5, 1))
      
    longCFA <- simSetCFA(LY=LY, RPS=RPS, VE=VE, RTE=RTE, VTE=VTE, TY=TY, AL=AL)
      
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
    
    loadingMis <- matrix(0, 9, 3)
    loadingMis[2:3, 1] <- NA
    loadingMis[5:6, 2] <- NA
    loadingMis[8:9, 3] <- NA
    LYMis <- simMatrix(loadingMis, "runif(1, -0.1, 0.1)") 
      
    TYMis <- simVector(c(0, NA, NA, 0, NA, NA, 0, NA, NA), "runif(1, -0.1, 0.1)")
    
    longCFAMis <- simMisspecCFA(LY=LYMis, TY=TYMis)
      
    datNested <- simData(longCFA, 200, misspec=longCFAMis, equalCon=equalCon2)
    datParent <- simData(longCFA, 200, misspec=longCFAMis, equalCon=equalCon1)
      
    modNested <- simModel(longCFA, equalCon=equalCon2)
    modParent <- simModel(longCFA, equalCon=equalCon1)
      
    outDatNestedModNested <- simResult(NULL, datNested, modNested, n=50:500)
    outDatNestedModParent <- simResult(NULL, datNested, modParent, n=50:500)
      
    anova(outDatNestedModNested, outDatNestedModParent)

The figure below shows the graph provided by the **anova** function when datasets are from the nested model: 

![Example 24 anova null](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex24/ex24anovanull.png)

    cutoff <- getCutoffNested(outDatNestedModNested, outDatNestedModParent, nVal=250)

The figure below shows the graph provided by the **getCutoffNested** function: 

![Example 24 get cutoff](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex24/ex24cutoff.png)

    plotCutoffNested(outDatNestedModNested, outDatNestedModParent, alpha=0.05)

The figure below shows the graph provided by the **plotCutoffNested** function: 

![Example 24 fit](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex24/ex24fit.png)

    outDatParentModNested <- simResult(NULL, datParent, modNested, n=50:500)
    outDatParentModParent <- simResult(NULL, datParent, modParent, n=50:500)

    anova(outDatParentModNested, outDatParentModParent)

The figure below shows the graph provided by the **anova** function when datasets are from the parent model: 

![Example 24 anova alt](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex24/ex24anovaalt.png)

    getPowerFitNested(outDatParentModNested, outDatParentModParent, nullNested=outDatNestedModNested, nullParent=outDatNestedModParent, nVal=250)

The figure below shows the graph provided by the **getPowerFitNested** function when datasets from the nested model are specified: 

![Example 24 get power 1](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex24/ex24getpower1.png)

    getPowerFitNested(outDatParentModNested, outDatParentModParent, cutoff=cutoff, nVal=250)

The figure below shows the graph provided by the **getPowerFitNested** function when the derived cutoffs are specified: 

![Example 24 get power 2](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex24/ex24getpower2.png)

    plotPowerFitNested(outDatParentModNested, outDatParentModParent, nullNested=outDatNestedModNested, nullParent=outDatNestedModParent)

The figure below shows the graph provided by the **plotPowerFitNested** function when the simulation results of the datasets from both parent and nested models are specified: 

![Example 24 plot power 1](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex24/ex24plotpower1.png)

    plotPowerFitNested(outDatParentModNested, outDatParentModParent, nullNested=outDatNestedModNested, nullParent=outDatNestedModParent, usedFit="RMSEA")

The figure below shows the graph provided by the **plotPowerFitNested** function when the simulation results of the datasets from both parent and nested models are specified and the only RMSEA plot is selected: 

![Example 24 plot power 2](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex24/ex24plotpower2.png)

    plotPowerFitNested(outDatParentModNested, outDatParentModParent, nullNested=outDatNestedModNested, nullParent=outDatNestedModParent, logistic=FALSE)

The figure below shows the scatterplots provided by the **plotPowerFitNested** function when the simulation results of the datasets from both parent and nested models are specified: 

![Example 24 plot power 3](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex24/ex24plotpower3.png)

    cutoff2 <- c(Chi=3.84, CFI=-0.01)
    getPowerFitNested(outDatParentModNested, outDatParentModParent, cutoff=cutoff2, nVal=250, condCutoff=FALSE)

The figure below shows the graph provided by the **getPowerFitNested** function when the a priori cutoffs are specified: 

![Example 24 get power 3](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex24/ex24getpower3.png)

    plotPowerFitNested(outDatParentModNested, outDatParentModParent, cutoff=cutoff2)

The figure below shows the logistic curves provided by the **plotPowerFitNested** function when the a priori cutoff is specified: 

![Example 24 plot power 4](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex24/ex24plotpower4.png)

    plotPowerFitNested(outDatParentModNested, outDatParentModParent, cutoff=cutoff2, logistic=FALSE)

The figure below shows the scatter plots provided by the **plotPowerFitNested** function when the a priori cutoff is specified: 

![Example 24 plot power 5](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex24/ex24plotpower5.png)

    plotPowerFitNested(outDatParentModNested, outDatParentModParent, nullNested=outDatNestedModNested, nullParent=outDatNestedModParent, cutoff=cutoff2, logistic=FALSE)

The figure below shows the graph provided by the **plotPowerFitNested** function when the a priori cutoff is specified with the simulation results of the datasets from the nested model: 

![Example 24 plot power 6](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex24/ex24plotpower6.png)

[Here](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/ex24/ex24.R) is the summary of the whole script in this example.
