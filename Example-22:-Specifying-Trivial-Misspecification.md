# Model Description

Description

![Example 22 Model](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex22/ex22model.png)

![Example 22 Misspecification 1](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex22/ex22misspec1.png)

![Example 22 Misspecification 2](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex22/ex22misspec2.png)

![Example 22 Misspecification 3](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex22/ex22misspec3.png)

# Syntax

    loading <- matrix(0, 9, 3)
    loading[1:3, 1] <- NA
    loading[4:6, 2] <- NA
    loading[7:9, 3] <- NA
    model <- simParamCFA(LY=loading)
    analyzeModel <- simModel(model, indLab=paste("x", 1:9, sep=""))
    out <- run(analyzeModel, HolzingerSwineford1939)
    summary(out)

The figure below shows the graph provided by the **summary** function: 

![Example 22 summaryOut](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex22/ex22summaryOut.png)
      
    simOut1 <- runFit(model=analyzeModel, realdata=HolzingerSwineford1939, nRep=1000)
    getCutoff(simOut1, alpha=0.05)
    pValue(out, simOut1)

The figure below shows the graph provided by the **getCutoff** function when there is no misspecification:

![Example 22 cutoff 1](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex22/ex22cutoff1.png)

The figure below shows the graph provided by the **pValue** function when there is no misspecification:

![Example 22 pvalue 1](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex22/ex22pvalue1.png)

    loadingMis2 <- matrix(0, 9, 3)
    loadingMis2[1,2] <- NA
    loadingMis2[4,3] <- NA
    LYMis2 <- simMatrix(loadingMis2, 0.3)
    misspec2 <- simMisspecCFA(LY=LYMis2, misBeforeFill=FALSE)
    simOut2 <- runFit(model=analyzeModel, realdata=HolzingerSwineford1939, nRep=1000, misspec=misspec2) 
    getCutoff(simOut2, alpha=0.05)
    pValue(out, simOut2)

The figure below shows the graph provided by the **getCutoff** function with the fixed misspecification:

![Example 22 cutoff 2](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex22/ex22cutoff2.png)

The figure below shows the graph provided by the **pValue** function with the fixed misspecification:

![Example 22 pvalue 2](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex22/ex22pvalue2.png)

    loadingMis3 <- matrix(0, 9, 3)
    loadingMis3[6,1] <- NA
    loadingMis3[9,2] <- NA
    LYMis3 <- simMatrix(loadingMis3, 0.3)
    misspec3 <- simMisspecCFA(LY=LYMis3, misBeforeFill=FALSE)
    simOut3 <- runFit(model=analyzeModel, realdata=HolzingerSwineford1939, nRep=1000, misspec=misspec3) 
    getCutoff(simOut3, alpha=0.05)
    pValue(out, simOut3)

The figure below shows the graph provided by the **getCutoff** function with the second fixed misspecification:

![Example 22 cutoff 3](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex22/ex22cutoff3.png)

The figure below shows the graph provided by the **pValue** function with the second fixed misspecification:

![Example 22 pvalue 3](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex22/ex22pvalue3.png)

    u3 <- simUnif(-0.3, 0.3)
    loadingMis4 <- matrix(0, 9, 3)
    loadingMis4[4:9, 1] <- NA
    loadingMis4[c(1:3, 7:9),2] <- NA
    loadingMis4[1:6,3] <- NA
    LYMis4 <- simMatrix(loadingMis4, "u3")
    misspec4 <- simMisspecCFA(LY=LYMis4, misBeforeFill=FALSE)
    simOut4 <- runFit(model=analyzeModel, realdata=HolzingerSwineford1939, nRep=1000, misspec=misspec4) 
    getCutoff(simOut4, alpha=0.05)
    pValue(out, simOut4)

The figure below shows the graph provided by the **getCutoff** function with the random misspecification:

![Example 22 cutoff 4](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex22/ex22cutoff4.png)

The figure below shows the graph provided by the **pValue** function with the random misspecification:

![Example 22 pvalue 4](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex22/ex22pvalue4.png)

    n3 <- simNorm(0, 0.15)
    loadingMis5 <- matrix(0, 9, 3)
    loadingMis5[4:9, 1] <- NA
    loadingMis5[c(1:3, 7:9),2] <- NA
    loadingMis5[1:6,3] <- NA
    LYMis5 <- simMatrix(loadingMis5, "n3")
    misspec5 <- simMisspecCFA(LY=LYMis5, misBeforeFill=FALSE)
    simOut5 <- runFit(model=analyzeModel, realdata=HolzingerSwineford1939, nRep=1000, misspec=misspec5) 
    getCutoff(simOut5, alpha=0.05)
    pValue(out, simOut5)

The figure below shows the graph provided by the **getCutoff** function with the second random misspecification:

![Example 22 cutoff 5](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex22/ex22cutoff5.png)

The figure below shows the graph provided by the **pValue** function with the second random misspecification:

![Example 22 pvalue 5](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex22/ex22pvalue5.png)

    u3 <- simUnif(-0.3, 0.3)
    loadingMis6 <- matrix(0, 9, 3)
    loadingMis6[4:9, 1] <- NA
    loadingMis6[c(1:3, 7:9),2] <- NA
    loadingMis6[1:6,3] <- NA
    LYMis6 <- simMatrix(loadingMis6, "u3")
    misspec6 <- simMisspecCFA(LY=LYMis6, optMisfit="max", numIter=100, misBeforeFill=FALSE)
    simOut6 <- runFit(model=analyzeModel, realdata=HolzingerSwineford1939, nRep=1000, misspec=misspec6) 
    getCutoff(simOut6, alpha=0.05)
    pValue(out, simOut6)

The figure below shows the graph provided by the **getCutoff** function with the maximal misspecification:

![Example 22 cutoff 6](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex22/ex22cutoff6.png)

The figure below shows the graph provided by the **pValue** function with the maximal misspecification:

![Example 22 pvalue 6](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex22/ex22pvalue6.png)

    u1 <- simUnif(-0.1, 0.1)
    loadingMis7 <- matrix(0, 9, 3)
    loadingMis7[4:9, 1] <- NA
    loadingMis7[c(1:3, 7:9),2] <- NA
    loadingMis7[1:6,3] <- NA
    LYMis7 <- simMatrix(loadingMis7, "u1")
    misspec7 <- simMisspecCFA(LY=LYMis7, misfitBound=c(0.02, 0.05), numIter=200, misBeforeFill=FALSE)
    simOut7 <- runFit(model=analyzeModel, realdata=HolzingerSwineford1939, nRep=1000, misspec=misspec7) 
    getCutoff(simOut7, alpha=0.05)
    pValue(out, simOut7)

The figure below shows the graph provided by the **getCutoff** function with the specified range of misspecification:

![Example 22 cutoff 7](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex22/ex22cutoff7.png)

The figure below shows the graph provided by the **pValue** function with the specified range of misspecification:

![Example 22 pvalue 7](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex22/ex22pvalue7.png)

    u69 <- simUnif(0.6, 0.9)
    loadingMisAlt <- matrix(0, 9, 3)
    loadingMisAlt[4, 1] <- NA
    loadingMisAlt[7, 2] <- NA
    loadingMisAlt[1, 3] <- NA
    LYMisAlt <- simMatrix(loadingMisAlt, "u69")
    misspecAlt <- simMisspecCFA(LY=LYMisAlt, optMisfit="min", numIter=100, misBeforeFill=FALSE)
    simOutAlt <- runFit(model=analyzeModel, realdata=HolzingerSwineford1939, nRep=1000, misspec=misspecAlt) 
    getPowerFit(simOutAlt, nullObject=simOut1) 
    getPowerFit(simOutAlt, nullObject=simOut2) 
    getPowerFit(simOutAlt, nullObject=simOut3) 
    getPowerFit(simOutAlt, nullObject=simOut4) 
    getPowerFit(simOutAlt, nullObject=simOut5) 
    getPowerFit(simOutAlt, nullObject=simOut6) 
    getPowerFit(simOutAlt, nullObject=simOut7) 

The figure below shows the graph provided by the **getPowerFit** function when the null model has no misspecification: 

![Example 22 getPower 1](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex22/ex22power1.png)

The figure below shows the graph provided by the **getPowerFit** function when the null model has the fixed misspecification: 

![Example 22 getPower 2](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex22/ex22power2.png)

The figure below shows the graph provided by the **getPowerFit** function when the null model has the second fixed misspecification: 

![Example 22 getPower 3](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex22/ex22power3.png)

The figure below shows the graph provided by the **getPowerFit** function when the null model has the random misspecification: 

![Example 22 getPower 4](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex22/ex22power4.png)

The figure below shows the graph provided by the **getPowerFit** function when the null model has the second random misspecification: 

![Example 22 getPower 5](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex22/ex22power5.png)

The figure below shows the graph provided by the **getPowerFit** function when the null model has the maximal-method misspecification: 

![Example 22 getPower 6](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex22/ex22power6.png)

The figure below shows the graph provided by the **getPowerFit** function when the null model has the specified range method of misspecification: 

![Example 22 getPower 7](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex22/ex22power7.png)

    param1 <- runFitParam(analyzeModel, data=HolzingerSwineford1939)
    param2 <- runFitParam(analyzeModel, data=HolzingerSwineford1939, misspec=misspec2)
    param3 <- runFitParam(analyzeModel, data=HolzingerSwineford1939, misspec=misspec3)
    param4 <- runFitParam(analyzeModel, data=HolzingerSwineford1939, misspec=misspec4)
    param5 <- runFitParam(analyzeModel, data=HolzingerSwineford1939, misspec=misspec5)
    param6 <- runFitParam(analyzeModel, data=HolzingerSwineford1939, misspec=misspec6)
    param7 <- runFitParam(analyzeModel, data=HolzingerSwineford1939, misspec=misspec7)
    paramAlt <- runFitParam(analyzeModel, data=HolzingerSwineford1939, misspec=misspecAlt)

    summary(param4)

The figure below shows the graph provided by the **summary** function on the parameter result object: 

![Example 22 summaryParam 1](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex22/ex22summaryParam1.png)

![Example 22 summaryParam 2](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex22/ex22summaryParam2.png)

![Example 22 summaryParam 3](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex22/ex22summaryParam3.png)
 
    summaryParam(param4)
    summaryMisspec(param4)
    summaryFit(param4)
    plotMisfit(param4, misParam="LY9_1")

The figure below shows the graph provided by the **plotMisfit** function:

![Example 22 plot misfit](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex22/ex22plotMisfit1.png)

[Here](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/ex22/ex22.R) is the summary of the whole script in this example.
