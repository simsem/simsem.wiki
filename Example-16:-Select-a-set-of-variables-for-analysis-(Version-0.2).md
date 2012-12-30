# Model Description

This example model has three factor each measured over three timepoints (a cross-lagged panel model). The three factors have mediational relationship: Factor 1 causes Factor 2 and then Factor 2 causes Factor 3. The causal regression coefficient ranges from 0.3 to 0.5 and is constant across time. The autoregressive regression paths range from 0.5 to 0.7 and is constant across time. The factor residual variances in the same variables across time are equal. The factor residual variances values of each variable are the values that make the total factor variances in Time 2 equal 1. 

Each factor has three indicators each. Factor loadings range from 0.5 to 0.7. The factor loadings from the same factor and the same indicator are constant across time. Measurement error variance values are set such that the indicator variances will equal 1. The measurement errors from the same indicators are the same across time. The first-order measurement error correlation from the same indicators is 0.2 and the second-order error correlation is 0.04. The relationship is shown in the figure below.

![Example 16 Model 1](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version02/ex16/ex16modelgen.png)

Then, the data will be analyzed by two models. First, the simulated data are analyzed by longitudinal mediation model described above. Second, the only data from Time 3 are observed. We analyze it by cross-sectional mediation analysis as the model described below.

![Example 16 Model 2](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version02/ex16/ex16modelrun.png)

# Syntax

All relevant distribution objects are specified:

    u35 <- simUnif(0.1, 0.3)
    u57 <- simUnif(0.5, 0.7)
    u2 <- simUnif(-0.2, 0.2)

As shown in [Example 5](https://github.com/simsem/simsem/wiki/Example-5:-Equality-Constraint), population values will be unconstrained first. Then, equality constraints are used to equate population values equal. First, a path coefficient matrix is specified:

    path <- matrix(0, 9, 9)
    path[4, 1] <- path[7, 4] <- NA
    path[5, 2] <- path[8, 5] <- NA
    path[6, 3] <- path[9, 6] <- NA
    path[5, 1] <- path[8, 4] <- NA
    path[6, 2] <- path[9, 5] <- NA
    pathVal <- matrix(0, 9, 9)
    pathVal[4, 1] <- pathVal[7, 4] <- "u57"
    pathVal[5, 2] <- pathVal[8, 5] <- "u57"
    pathVal[6, 3] <- pathVal[9, 6] <- "u57"
    pathVal[5, 1] <- pathVal[8, 4] <- "u35"
    pathVal[6, 2] <- pathVal[9, 5] <- "u35"
    BE <- simMatrix(path, pathVal)

The factor correlation matrix is specified:
 
    facCor <- diag(9)
    facCor[1, 2] <- facCor[2, 1] <- NA
    facCor[1, 3] <- facCor[3, 1] <- NA
    facCor[2, 3] <- facCor[3, 2] <- NA
    RPS <- symMatrix(facCor, "u35")

The factor loading matrix is specified:

    loading <- matrix(0, 27, 9)
    loading[1:3, 1] <- NA
    loading[4:6, 2] <- NA
    loading[7:9, 3] <- NA
    loading[10:12, 4] <- NA
    loading[13:15, 5] <- NA
    loading[16:18, 6] <- NA
    loading[19:21, 7] <- NA
    loading[22:24, 8] <- NA
    loading[25:27, 9] <- NA
    LY <- simMatrix(loading, "u57")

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
    TE <- symMatrix(errorCor, errorCorVal)
	
The set of SEM object for the longitudinal mediation model is specified:

    longMed <- simSetSEM(BE=BE, RPS=RPS, LY=LY, RTE=TE)

Each equality constraint of the residual variances (**VPS**), path coefficient (**BE**), and factor loadings are specified:

    c1 <- matrix(NA, 2, 1)
    c1[,1] <- c(4, 7)
    rownames(c1) <- rep("VPS", 2)
      
    c2 <- matrix(NA, 2, 1)
    c2[,1] <- c(5, 8)
    rownames(c2) <- rep("VPS", 2)
      
    c3 <- matrix(NA, 2, 1)
    c3[,1] <- c(6, 9)
    rownames(c3) <- rep("VPS", 2)
      
    c4 <- matrix(NA, 2, 2)
    c4[1,] <- c(4, 1)
    c4[2,] <- c(7, 4)
    rownames(c4) <- rep("BE", 2)
      
    c5 <- matrix(NA, 2, 2)
    c5[1,] <- c(5, 2)
    c5[2,] <- c(8, 5)
    rownames(c5) <- rep("BE", 2)
      
    c6 <- matrix(NA, 2, 2)
    c6[1,] <- c(6, 3)
    c6[2,] <- c(9, 6)
    rownames(c6) <- rep("BE", 2)
      
    c7 <- matrix(NA, 2, 2)
    c7[1,] <- c(5, 1)
    c7[2,] <- c(8, 4)
    rownames(c7) <- rep("BE", 2)
      
    c8 <- matrix(NA, 2, 2)
    c8[1,] <- c(6, 2)
    c8[2,] <- c(9, 5)
    rownames(c8) <- rep("BE", 2)
      
    c9 <- matrix(NA, 3, 2)
    c9[1,] <- c(1, 1)
    c9[2,] <- c(10, 4)
    c9[3,] <- c(19, 7)
    rownames(c9) <- rep("LY", 3)
      
    c10 <- matrix(NA, 3, 2)
    c10[1,] <- c(2, 1)
    c10[2,] <- c(11, 4)
    c10[3,] <- c(20, 7)
    rownames(c10) <- rep("LY", 3)
      
    c11 <- matrix(NA, 3, 2)
    c11[1,] <- c(3, 1)
    c11[2,] <- c(12, 4)
    c11[3,] <- c(21, 7)
    rownames(c11) <- rep("LY", 3)
      
    c12 <- matrix(NA, 3, 2)
    c12[1,] <- c(4, 2)
    c12[2,] <- c(13, 5)
    c12[3,] <- c(22, 8)
    rownames(c12) <- rep("LY", 3)
      
    c13 <- matrix(NA, 3, 2)
    c13[1,] <- c(5, 2)
    c13[2,] <- c(14, 5)
    c13[3,] <- c(23, 8)
    rownames(c13) <- rep("LY", 3)
      
    c14 <- matrix(NA, 3, 2)
    c14[1,] <- c(6, 2)
    c14[2,] <- c(15, 5)
    c14[3,] <- c(24, 8)
    rownames(c14) <- rep("LY", 3)
      
    c15 <- matrix(NA, 3, 2)
    c15[1,] <- c(7, 3)
    c15[2,] <- c(16, 6)
    c15[3,] <- c(25, 9)
    rownames(c15) <- rep("LY", 3)
      
    c16 <- matrix(NA, 3, 2)
    c16[1,] <- c(8, 3)
    c16[2,] <- c(17, 6)
    c16[3,] <- c(26, 9)
    rownames(c16) <- rep("LY", 3)
      
    c17 <- matrix(NA, 3, 2)
    c17[1,] <- c(9, 3)
    c17[2,] <- c(18, 6)
    c17[3,] <- c(27, 9)
    rownames(c17) <- rep("LY", 3)
	
The equality constraint matrices are combined into an equality constraint object:

    con <- simEqualCon(c1, c2, c3, c4, c5, c6, c7, c8, c9, c10, c11, c12, c13, c14, c15, c16, c17, modelType="SEM", conBeforeFill=FALSE)

Note that the residual variances are not specified when building the **simSetSEM** (**RPS** is a correlation matrix which does not include any information about residual variances). The program will fill the residual variances by assuming the total factor variances are 1. However, the default of this program is to constrain population values before filling the residual variances (or other population values that have not specified yet). If the **VPS** is specified in the equality constraints, the program will not know what the value of **VPS** are because the residual variances have not filled. Specifying the **conBeforeFill** argument as **FALSE** makes the program fill the residual variances (or other population values) first, then make the equality constraints, and finally adjust other population values according to the equality constraints. See the **simEqualCon** function documentation for further details.
	
The data object, model object, and result object are specified:

    datModel <- simData(longMed, 200, equalCon=con)
    SimModel <- simModel(longMed, equalCon=con)
    output <- simResult(1000, datModel, SimModel)
    getCutoff(output, 0.05)
    plotCutoff(output, 0.05)

The figure below shows the graph provided by the **plotCutoff** function of the first analysis model:

![Example 16 SSD 1](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version02/ex16/ex16fit1.png)

The longitudinal mediation model has been specified. The model object used to analyze data by cross-sectional mediation model is specified:

    LY2 <- matrix(0, 9, 3)
    LY2[1:3, 1] <- NA
    LY2[4:6, 2] <- NA
    LY2[7:9, 3] <- NA
      
    BE2 <- matrix(0, 3, 3)
    BE2[2,1] <- NA
    BE2[3,2] <- NA
      
    crossMed <- simParamSEM(LY=LY2, BE=BE2)
    SimModel2 <- simModel(crossMed, indLab=19:27)
    output2 <- simResult(1000, datModel, SimModel2)
    getCutoff(output2, 0.05)
    plotCutoff(output2, 0.05)

The figure below shows the graph provided by the **plotCutoff** function of the second analysis model:

![Example 16 SSD 2](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version02/ex16/ex16fit2.png)

Note that the **indLab** argument in the **simModel** function is used to extract the variables from the third timepoint.

[Here](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version02/ex16/ex16.R) is the summary of the whole script in this example.

# Remarks

## Order of Adding Model Misspecification

If a model misspecification is added in this model, we can control the program order of (a) filling unspecified parameters, (b) applying the equality constraint, and (c) adding the model misspecification. For example, the direct effect from Factor 1 to Factor 3 is distributed as normal distribution with the mean of 0 and standard deviation of 0.05. The model misspecification can be specified by changing Line 174:

    n05 <- simNorm(0, 0.05)
    pathMis <- matrix(0, 9, 9)
    pathMis[6, 1] <- pathMis[9, 4] <- NA
    BEMis <- simMatrix(pathMis, "n05")
      
    longMedMis <- simMisspecSEM(BE=BEMis, misBeforeFill=FALSE, misBeforeCon=FALSE)
    datModel <- simData(longMed, 200, misspec=longMedMis, equalCon=con)

Notice that the **simMisspecSEM** function has two new arguments: **misBeforeFill** and **misBeforeCon**. The **misBeforeFill** argument is whether to add the model misspecification before filling unspecified parameters. The **misBeforeCon** is whether to add the model misspecification before applying the equality constraint. See the all possible options of **conBeforeMis** (in the **simEqualCon** function), **misBeforeFill**, and **misBeforeCon** (in the constructors of the misspecification object: **simMisspecCFA**, **simMisspecPath**, and **simMisspecSEM**) on the help page of the **runMisspec** function (type **?runMisspec** in the R program).
