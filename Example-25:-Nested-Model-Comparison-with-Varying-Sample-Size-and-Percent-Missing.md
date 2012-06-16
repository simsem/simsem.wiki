# Model Description

Description

![Example 25 Model](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex25/ex25model.png)

# Syntax

    path <- matrix(0, 5, 5)
    path[2, 1] <- NA
    path[3, 2] <- NA
    path[4, 3] <- NA
    path[5, 4] <- NA
    BE <- simMatrix(path, "runif(1, 0.3, 0.7)")
      
    residual <- diag(5)
    RPS <- symMatrix(residual)
      
    pathModel <- simSetPath(RPS = RPS, BE = BE)
      
    con <- matrix(0, 4, 2)
    con[1,] <- c(2, 1)
    con[2,] <- c(3, 2)
    con[3,] <- c(4, 3)
    con[4,] <- c(5, 4)
    rownames(con) <- rep("BE", 4)
    equalCon <- simEqualCon(con, modelType="Path")
      
    pathMis <- matrix(0, 5, 5)
    pathMis[2:5, 1] <- NA
    pathMis[3:5, 2] <- NA
    pathMis[4:5, 3] <- NA
    pathMis[5, 4] <- NA
    BEMis <- simMatrix(pathMis, "rnorm(1, 0, 0.05)")
      
    pathModelMis <- simMisspecPath(BE = BEMis)
      
    datNested <- simData(pathModel, 200, misspec=pathModelMis, equalCon=equalCon)
    datParent <- simData(pathModel, 200, misspec=pathModelMis)
      
    modNested <- simModel(pathModel, equalCon=equalCon)
    modParent <- simModel(pathModel)
      
    outDatNestedModNested <- simResult(NULL, datNested, modNested, n=50:500, pmMCAR=seq(0, 0.3, 0.1))
    outDatNestedModParent <- simResult(NULL, datNested, modParent, n=50:500, pmMCAR=seq(0, 0.3, 0.1))
      
    anova(outDatNestedModNested, outDatNestedModParent)

The figure below shows the graph provided by the **anova** function when datasets are from the nested model (Note that the first 25 rows in the **varyParam** elements are shown): 

![Example 25 anova null](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex25/ex25anovanull.png)

    cutoff <- getCutoffNested(outDatNestedModNested, outDatNestedModParent, nVal=250, pmMCARval=0.2)

The figure below shows the graph provided by the **getCutoffNested** function: 

![Example 25 get cutoff](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex25/ex25cutoff.png)

    plotCutoffNested(outDatNestedModNested, outDatNestedModParent, alpha=0.05)

The figure below shows the graph provided by the **plotCutoffNested** function: 

![Example 25 fit](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex25/ex25fit.png)

    outDatParentModNested <- simResult(NULL, datParent, modNested, n=50:500, pmMCAR=seq(0, 0.3, 0.1))
    outDatParentModParent <- simResult(NULL, datParent, modParent, n=50:500, pmMCAR=seq(0, 0.3, 0.1))
      
    anova(outDatParentModNested, outDatParentModParent)

The figure below shows the graph provided by the **anova** function when datasets are from the parent model: 

![Example 25 anova alt](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex25/ex25anovaalt.png)

    getPowerFitNested(outDatParentModNested, outDatParentModParent, nullNested=outDatNestedModNested, nullParent=outDatNestedModParent, nVal=250, pmMCARval=0.2)

The figure below shows the graph provided by the **getPowerFitNested** function when datasets from the nested model are specified: 

![Example 25 get power 1](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex25/ex25getpower1.png)

    getPowerFitNested(outDatParentModNested, outDatParentModParent, cutoff=cutoff, nVal=250, pmMCARval=0.2)

The figure below shows the graph provided by the **getPowerFitNested** function when the derived cutoffs are specified: 

![Example 25 get power 2](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex25/ex25getpower2.png)

    plotPowerFitNested(outDatParentModNested, outDatParentModParent, nullNested=outDatNestedModNested, nullParent=outDatNestedModParent)

The figure below shows the graph provided by the **plotPowerFitNested** function when the simulation results of the datasets from both parent and nested models are specified: 

![Example 25 plot power 1](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex25/ex25plotpower1.png)

    plotPowerFitNested(outDatParentModNested, outDatParentModParent, nullNested=outDatNestedModNested, nullParent=outDatNestedModParent, usedFit="RMSEA")

The figure below shows the graph provided by the **plotPowerFitNested** function when the simulation results of the datasets from both parent and nested models are specified and the only RMSEA plot is selected: 

![Example 25 plot power 2](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex25/ex25plotpower2.png)

    plotPowerFitNested(outDatParentModNested, outDatParentModParent, nullNested=outDatNestedModNested, nullParent=outDatNestedModParent, useContour=FALSE)

The figure below shows the perspective plots provided by the **plotPowerFitNested** function when the simulation results of the datasets from both parent and nested models are specified: 

![Example 25 plot power 3](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex25/ex25plotpower3.png)

    cutoff2 <- c(Chi=3.84, CFI=-0.01)
    getPowerFitNested(outDatParentModNested, outDatParentModParent, cutoff=cutoff2, nVal=250, pmMCARval=0.2, condCutoff=FALSE)

The figure below shows the graph provided by the **getPowerFitNested** function when the a priori cutoffs are specified: 

![Example 25 get power 3](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex25/ex25getpower3.png)

    plotPowerFitNested(outDatParentModNested, outDatParentModParent, cutoff=cutoff2)

The figure below shows the logistic contour plots provided by the **plotPowerFitNested** function when the a priori cutoff is specified: 

![Example 25 plot power 4](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex25/ex25plotpower4.png)

    plotPowerFitNested(outDatParentModNested, outDatParentModParent, cutoff=cutoff2, useContour=FALSE)

The figure below shows the perspective plots provided by the **plotPowerFitNested** function when the a priori cutoff is specified: 

![Example 25 plot power 5](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex25/ex25plotpower5.png)

[Here](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/ex25/ex25.R) is the summary of the whole script in this example.
