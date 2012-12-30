# Model Description

This example changes the analysis model to a path analysis model. This is another example of adding trivial model misspecification. In this example, the population model also has random parameters (parameters with population values that vary across replications). 

The hypothesized model is a full mediation model (all black paths). Users might be not sure about the exact population values of the parameters in the model. Therefore, they specify parameters in ranges to represent this uncertainty. The effects from Y1 to Y3 and Y2 to Y3 range from 0.3 to 0.5 in a uniform distribution. The effect from Y3 to Y4 ranges from 0.5 to 0.7. The correlation between two exogenous variables ranges in a normal distribution with the mean of 0.3 and the standard deviation of 0.1. To keep all parameters in a standardized scale, all error variances are computed such that their indicator variances equal 1. 

In the population model, the mediator does not explain all effects from the independent variables to the dependent variable. The trivial misspecification in this model is the potential direct effects from Y1 and Y2 to Y4. These effects are specified in a uniform distribution with the lower and upper bounds of -0.1 and 0.1.

![Example 4 Model](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version02/ex4/ex4model.png)

# Syntax

First, we need to specify the distribution objects corresponding to the population and misspecification models:

    u35 <- simUnif(0.3, 0.5)
    u57 <- simUnif(0.5, 0.7)
    u1 <- simUnif(-0.1, 0.1)
    n31 <- simNorm(0.3, 0.1)

The **simUnif** function is used to make a uniform distribution object. The **simNorm** function is used to make a normal distribution object. The first and second arguments of the **simUnif** function are the lower and the upper bounds, respectively. The first and second arguments of the **simNorm** function are the mean and the standard deviation, respectively.

We will need only two matrices in this model: a path matrix and an indicator covariance matrix. The path matrix is specified:

    path.BE <- matrix(0, 4, 4)
    path.BE[3, 1:2] <- NA
    path.BE[4, 3] <- NA
    starting.BE <- matrix("", 4, 4)
    starting.BE[3, 1:2] <- "u35"
    starting.BE[4, 3] <- "u57"
    BE <- simMatrix(path.BE, starting.BE)

Similar to LISREL, in this matrix the row number represents response variables and the column number represents predictors. For example, freeing the (3, 2) element is to estimate the regression coefficient from Y2 to Y3 (in other words, the regression of Y3 on Y2). To include random parameters in data genration, the appropriate names of the random parameter object should be set in the appropriate positions in the population parameter/starting values matrix. Note that a nonrecursive model (with feedback loop) is not allowed in this program.

The indicator covariance matrix is separated into the indicator variance vector and the indicator correlation (or residual correlation) matrix. First, the indicator correlation is specified:

    residual.error <- diag(4)
    residual.error[1,2] <- residual.error[2,1] <- NA
    RPS <- symMatrix(residual.error, "n31")

In this example, only the indicator correlation between Y1 and Y2 is estimated. For indicator variances, the default in _simsem_ is to make the overall indicator variances equal to 1 and all indicator variances are estimated in a path analysis model. 

The matrix set of the path analysis model object can be specified by the **simSetPath** function:

    Path.Model <- simSetPath(RPS = RPS, BE = BE)

where **PS** is the indicator correlation matrix and **BE** is the matrix of regression coefficients.

The misspecification model in this example is in the regression coefficients only. This can be specified by the **simMisspecPath** function as

    mis.path.BE <- matrix(0, 4, 4)
    mis.path.BE[4, 1:2] <- NA
    mis.BE <- simMatrix(mis.path.BE, "u1")
    Path.Mis.Model <- simMisspecPath(BE = mis.BE)

Notice that the **"u1"** object (the uniform distribution object ranging from -0.1 to 0.1) is put in the elements (4, 1) and (4, 2) of the regression coefficient matrix to represent the misspecified direct effects.

The data object with trivial misspecification, the model object, and the result object are created with:

    Data.Mis <- simData(Path.Model, 500, misspec = Path.Mis.Model)
    SimModel <- simModel(Path.Model)
    Output <- simResult(1000, Data.Mis, SimModel)
    getCutoff(Output, 0.05)
    plotCutoff(Output, 0.05)
    summary(Output)
    summaryParam(Output)
	
The figure below shows the graph provided by the **plotCutoff** function:

![Example 4 SSD](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version02/ex4/ex4fit.png)

The figure below shows the output of the **summary** function:

![Example 4 Model Output](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version02/ex4/ex4summaryresult.png)

The figure below shows the output of the **summaryParam** function:

![Example 4 Model Output Parameter](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version02/ex4/ex4summaryparamresult.png)

This example uses a sample size of 500 and uses 1000 replications. 

Note that the printout from the **summary** and **summaryParam** functions provides a slightly different output. There are nine columns in the parameter estimates and standard errors section. The first four columns are the same as previous examples. The last five columns are:

5. **Average.Param** The average of random parameter values underlying the simulated data across all replications
6. **SD.Param** The standard deviation of the random parameter values
7. **Average.Bias** The average bias of the parameter estimates from the random parameters of each replication.
8. **SD.Bias** The standard deviation of the bias of all parameter estimates. This value is expected to be equal to the average of standard errors across all replications (i.e. the empirical standard errors) if random parameters are specified.
9. **Coverage** Proportion of replications with confidence intervals containing the random parameter values in each replication.

This printout is shown only when random parameters are specified. 

[Here](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version02/ex4/ex4.R) is the summary of the whole script in this example.

# Remarks 

## Indicator Variances

We can directly specify the indicator variances by changing Lines 19-20 to:

    VE <- simVector(rep(NA, 4), 1)
    Path.Model <- simSetPath(RPS = RPS, BE = BE, VE = VE)

where **VE** is the vector of the indicator variances (In SEM models, **VE** means the overall variances of factors). Users cannot specify the error variances (**VPS**) of indicators and the overall indicators variances at the same time.

## Indicator Means

This program can directly specify the indicator means (instead of the measurement intercepts) by:

    ME <- simVector(rep(NA, 4), 0)
    Path.Model <- simSetPath(RPS = RPS, BE = BE, ME = ME)

where **ME** is the vector of the indicator means (In SEM models, **ME** means the overall means of factors). Users cannot specify the indicator intercepts (**AL**) and the overall indicators means at the same time. 

## Exogenous Side

This program can analyze models with both X and Y sides at the same time. The script in Lines 8-25 can be changed to:

    path.GA <- matrix(0, 2, 2)
    path.GA[1, 1:2] <- NA
    GA <- simMatrix(path.GA, "u35")  
      
    path.BE <- matrix(0, 2, 2)
    path.BE[2, 1] <- NA
    BE <- simMatrix(path.BE, "u57")  
      
    exo.cor <- matrix(NA, 2, 2)
    diag(exo.cor) <- 1
    RPH <- symMatrix(exo.cor, "n31")  
      
    RPS <- symMatrix(diag(2))  
      
    Path.Model <- simSetPath(RPS = RPS, BE = BE, RPH = RPH, GA = GA, exo=TRUE)  
      
    mis.path.GA <- matrix(0, 2, 2)
    mis.path.GA[2, 1:2] <- NA
    mis.GA <- simMatrix(mis.path.GA, "u1")  
      
    Path.Mis.Model <- simMisspecPath(GA = mis.GA, exo=TRUE)

Similar to LISREL notation, we use **GA** for the effects from exogenous indicators to endogenous indicators, **RPH** for the correlations (instead of covariance) among exogenous indicators, **BE** for the directional effects among endogenous indicators, and **RPS** for the correlations among endogenous residuals.

## Run Single Dataset

Users might wish to create a dataset and see the population values underlying the specific dataset. Then, a data output object can be created instead. This could be created by setting the **dataOnly** argument to **FALSE**:

    dat <- run(Data.Mis, dataOnly = FALSE)

The data can be analyzed as usual by the **run** command with the model object as the first argument and the data output object as the second argument

    out <- run(SimModel, dat)
    summary(out)
    summaryParam(out)

Notice that the output has three additional columns: the parameters underlying the data (**Param**), the difference between the parameters values and the parameter estimates (**Bias**), and whether the confidence interval covers the parameter value (**Coverage**). Note that this printout will be provided only when the parameter set using for data simulation and the parameter set in the analysis model are the same.

The figure below shows the output of the **summary** function:

![Example 4 Model Output of Single Dataset](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version02/ex4/ex4summarymodelout.png)

The figure below shows the output of the **summaryParam** function:

![Example 4 Model Output of Single Dataset Parameter](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version02/ex4/ex4summaryparammodelout.png)

# Functions Review

* **simSetPath** Create set of matrices for path analysis
* **simMisspecPath** Create set of matrices for misspecification in path analysis
