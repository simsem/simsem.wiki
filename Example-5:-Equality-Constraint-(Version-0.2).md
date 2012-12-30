# Model Description

This example will show how to specify a full SEM model with random parameters and a trivial model misspecification. Furthermore, this example will illustrate how to set an equality constraint. The specification of the factors and indicators in the exogenous side is similar to the syntax provided in the Example 1. In this example, we will add trivial cross-loadings as a trivial misspecification. We still need to make sure that the indicator variances are still equal to 1. The two exogenous factors predict one endogenous factor. The effect from the first factor is normally distributed with the mean of 0.6 and the standard deviation of 0.05. The effect from the second factor is uniformly distributed with the lower and the upper bounds of 0.3 and 0.5. The endogenous factor has two indicators. The factor loadings of the endogenous factor are constrained to equality in the analysis model (in order to set the scale of measurement). The endogenous factor loadings are uniformly distributed with the lower and the upper bounds of 0.6 to 0.8. The endogenous factor's error variance is the value that makes the endogenous factor's overall variance equal to 1. As a result, the regression coefficients and the factor loadings can be interpreted as standardized coefficients. However, fixing overall variances as 1 can be done only in data generation. The analysis model will fix the endogenous factor's error variance to 1 instead (not the overall variance). Therefore, the analysis result will not provide the standardized coefficients. 

We will have two types of trivial misspecification in this model. First, all possible cross loadings are in a uniform distribution from -0.2 to 0.2. Second, all possible error correlations parameters are in a normal distribution with mean of 0 and _SD_ of 0.1.

![Example 5 Model](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version02/ex5/ex5model.png)

# Syntax

First, the distribution objects in this model are created:

    n65 <- simNorm(0.6, 0.05)
    u35 <- simUnif(0.3, 0.5)
    u68 <- simUnif(0.6, 0.8)
    u2 <- simUnif(-0.2, 0.2)
    n1 <- simNorm(0, 0.1)

For a full SEM model, if we consider only the _Y_ side, four matrices are required: the factor loading matrix, the error covariance matrix, the factor regression coefficient matrix, and the factor residual covariance matrix. The factor loading matrix is specified:

    loading <- matrix(0, 8, 3)
    loading[1:3, 1] <- NA
    loading[4:6, 2] <- NA
    loading[7:8, 3] <- NA
    loading.start <- matrix("", 8, 3)
    loading.start[1:3, 1] <- 0.7
    loading.start[4:6, 2] <- 0.7
    loading.start[7:8, 3] <- "u68"
    LY <- simMatrix(loading, loading.start)
	
If we run the **LY** object, we will see that the loadings of the endogenous indicators are not equal. We will constain them to equality later. We will set the error variances by default (overall indicator variances = 1). The error correlation matrix is specified:

    RTE <- symMatrix(diag(8)) 

We will also set the factor error variances by default (overall factor variances = 1). The factor correlation matrix is specified:

    factor.cor <- diag(3)
    factor.cor[1, 2] <- factor.cor[2, 1] <- NA
    RPS <- symMatrix(factor.cor, 0.5)

The factor regression coefficient matrix is specified:

    path <- matrix(0, 3, 3)
    path[3, 1:2] <- NA
    path.start <- matrix(0, 3, 3)
    path.start[3, 1] <- "n65"
    path.start[3, 2] <- "u35"
    BE <- simMatrix(path, path.start)
	
Now, all matrices are set up. The **simSetSEM** function will be used to create the set of matrices in the SEM model:

    SEM.model <- simSetSEM(BE=BE, LY=LY, RPS=RPS, RTE=RTE)
	
**LY** is the factor loading matrix, **TE** is the error correlation matrix, **BE** is the regression coefficient matrix, and **RPS** is the factor (residual) correlation matrix. The next step is to set the matrices in the trivial model misspecification. In this example, the factor loading and the error correlation matrices are needed. The set of misspecification matrices can be created by the **simMisspecSEM** function:

    loading.trivial <- matrix(NA, 8, 3)
    loading.trivial[is.na(loading)] <- 0
    LY.trivial <- simMatrix(loading.trivial, "u2")  
      
    error.cor.trivial <- matrix(NA, 8, 8)
    diag(error.cor.trivial) <- 1
    RTE.trivial <- symMatrix(error.cor.trivial, "n1")  
      
    SEM.Mis.Model <- simMisspecSEM(LY = LY.trivial RTE = RTE.trivial)

Now, we will create the equality constraint object to equate the two factor loadings. In a single group model as in this example, a matrix is needed for each equality constraint. The number of rows in this matrix is the number of constrained parameters in each equality constraint. The number of columns is two representing the row and the column of the target matrices. The row name represents the name of the target matrices. In this example, the equality constraint matrix should be

![Example 5 Constraint Y](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version02/ex5/ex5constraintY.png)

This means that the element (7, 3) in **LY** matrix equals the element (8, 3) in **LY** matrix. The syntax is:

    constraint <- matrix(0, 2, 2)
    constraint[1,] <- c(7, 3)
    constraint[2,] <- c(8, 3)
    rownames(constraint) <- rep("LY", 2)
	
Now, the equality constraint object can be created from this matrix by the **simEqualCon** function:

    equal.loading <- simEqualCon(constraint, modelType="SEM")
    summary(equal.loading)

The figure below shows the screen provided by the **summary** function:

![Example 5 Summary Constraint Y](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version02/ex5/ex5summaryconstraint.png)

The first arguments of this function are matrices representing equality constraints and the last argument is the type of analysis in the **modelType**. The possible values of the **modelType** attribute are **"CFA"**, **"Path"**, **"Path.exo"**, **"SEM"**, and **"SEM.exo"**, for each type of analysis.

The next step is to create a data object:

    Data.Original <- simData(SEM.model, 300)
    Data.Mis <- simData(SEM.model, 300, misspec=SEM.Mis.Model)
    Data.Con <- simData(SEM.model, 300, equalCon=equal.loading)
    Data.Mis.Con <- simData(SEM.model, 300, misspec=SEM.Mis.Model, equalCon=equal.loading)
	
Here is the list of four possible combinations to make a data object. We can put the constraint object in the **equalCon** argument. In this example, the sample size is specified as 300. The model objects with and without equality constraints are

    Model.Original <- simModel(SEM.model)
    Model.Con <- simModel(SEM.model, equalCon=equal.loading)

Finally, the result object can be created by any possible combinations of the data and the model objects. We include only the most complex combination (the data object with the trivial misspecification and the equality constraint combined with the model object with the equality constraint):

    Output <- simResult(1000, Data.Mis.Con, Model.Con)
    getCutoff(Output, 0.05)
    plotCutoff(Output, 0.05) 
    summaryParam(Output)

The figure below shows the graph provided by the **plotCutoff** function:

![Example 5 SSD](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version02/ex5/ex5fit.png)

[Here](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version02/ex5/ex5.R) is the summary of the whole script in this example.

# Remark

## Multiple Equality Constraints

If users wish to constrain all factor loadings within a same factor to be equal, we need multiple constraints. All three constraints are:

![Example 5 Constraint X](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version02/ex5/ex5constraintX.png)

To make this change, Lines 44-48 can be changed:

    constraint1 <- matrix(1, 3, 2)
    constraint1[,1] <- 1:3
    rownames(constraint1) <- rep("LY", 3)  
      
    constraint2 <- matrix(2, 3, 2)
    constraint2[,1] <- 4:6
    rownames(constraint2) <- rep("LY", 3)  
      
    constraint3 <- matrix(3, 2, 2)
    constraint3[,1] <- 7:8
    rownames(constraint3) <- rep("LY", 2)  
      
    equal.loading <- simEqualCon(constraint1, constraint2, constraint3, modelType="SEM")

The first three arguments of the **simEqualCon** function is each equality constraint. The equality constraint object can be examined:

    summary(equal.loading)

The figure below shows the screen provided by the **summary** function:

![Example 5 Summary Constraint X](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version02/ex5/ex5summaryconstraintX.png)

## Exogenous Side

Users may wish to use both X and Y sides by changing Lines 9-48:

    loading.X <- matrix(0, 6, 2)
    loading.X[1:3, 1] <- NA
    loading.X[4:6, 2] <- NA
    LX <- simMatrix(loading.X, 0.7)  
      
    loading.Y <- matrix(NA, 2, 1)
    LY <- simMatrix(loading.Y, "u68")  
      
    RTD <- symMatrix(diag(6))  
      
    RTE <- symMatrix(diag(2))  
      
    factor.K.cor <- matrix(NA, 2, 2)
    diag(factor.K.cor) <- 1
    RPH <- symMatrix(factor.K.cor, 0.5)  
      
    RPS <- symMatrix(as.matrix(1))  
      
    path.GA <- matrix(NA, 1, 2)
    path.GA.start <- matrix(c("n65", "u35"), ncol=2)
    GA <- simMatrix(path.GA, path.GA.start)  
      
    BE <- simMatrix(as.matrix(0))  
      
    SEM.model <- simSetSEM(GA=GA, BE=BE, LX=LX, LY=LY, RPH=RPH, RPS=RPS, RTD=RTD, RTE=RTE, exo=TRUE)  
      
    loading.X.trivial <- matrix(NA, 6, 2)
    loading.X.trivial[is.na(loading.X)] <- 0
    LX.trivial <- simMatrix(loading.X.trivial, "u2")  
      
    error.cor.X.trivial <- matrix(NA, 6, 6)
    diag(error.cor.X.trivial) <- 1
    RTD.trivial <- symMatrix(error.cor.X.trivial, "n1")  
      
    error.cor.Y.trivial <- matrix(NA, 2, 2)
    diag(error.cor.Y.trivial) <- 1
    RTE.trivial <- symMatrix(error.cor.Y.trivial, "n1")  
      
    RTH.trivial <- simMatrix(matrix(NA, 6, 2), "n1")  
      
    SEM.Mis.Model <- simMisspecSEM(LX = LX.trivial, RTE = RTE.trivial, RTD = RTD.trivial, RTH = RTH.trivial, exo=TRUE)  
      
    constraint <- matrix(0, 2, 2)
    constraint[1,] <- c(1, 1)
    constraint[2,] <- c(2, 1)
    rownames(constraint) <- rep("LY", 2)  
      
    equal.loading <- simEqualCon(constraint, modelType="SEM.exo")

**LX** is the factor loading matrix of the exogenous factors. **LY** is the factor loading matrix of the endogenous factors. **RTD** is the correlation matrix of the measurement errors among exogenous indicators. **RTE** is the correlation matrix of the measurement errors among endogenous indicators. **RTH** is the correlation matrix across the measurement errors of indicators in both exogenous side (representing rows) and endogenous side (representing columns). **RPH** is the correlation matrix among the exogenous factors. **PS** is correlation matrix among residuals of endogenous factors. **GA** is the regression coefficient matrix from exogenous factors to endogenous factors. **BE** is the regression coefficient matrix among endogenous factors. If there is only one element in a matrix (1 x 1 dimension), make sure to put the **as.matrix** function on that element so that the program recognizes the element as a matrix.

# Functions Review

* **simSetSEM** Create set of matrices for SEM
* **simMisspecSEM** Create set of matrices for misspecification in SEM
* **simEqualCon** Create list of equality constraints in the model
