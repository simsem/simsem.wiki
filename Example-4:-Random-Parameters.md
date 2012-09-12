# Model Description

This example changes the analysis model to a path analysis model. This is another example of adding trivial model misspecification. In this example, the population model also has random parameters (parameters with population values that vary across replications). 

The hypothesized model is a full mediation model (all black paths). Users might be not sure about the exact population values of the parameters in the model. Therefore, they specify parameters in ranges to represent this uncertainty. The effects from Y1 to Y3 and Y2 to Y3 range from 0.3 to 0.5 in a uniform distribution. The effect from Y3 to Y4 ranges from 0.5 to 0.7. The correlation between two exogenous variables ranges in a normal distribution with the mean of 0.3 and the standard deviation of 0.1. To keep all parameters in a standardized scale, all error variances are computed such that their indicator variances equal 1. 

In the population model, the mediator does not explain all effects from the independent variables to the dependent variable. The trivial misspecification in this model is the potential direct effects from Y1 and Y2 to Y4. These effects are specified in a uniform distribution with the lower and upper bounds of -0.1 and 0.1.

![Example 4 Model](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex4/ex4model.png)

# Syntax

First, because we have uniform and normal distributions as random parameters, we will use the **runif** and **rnorm** functions in the model specification. 

We will need only two matrices in this model: a path matrix and an indicator covariance matrix. The path matrix is specified:

    path.BE <- matrix(0, 4, 4)
    path.BE[3, 1:2] <- NA
    path.BE[4, 3] <- NA
    starting.BE <- matrix("", 4, 4)
    starting.BE[3, 1:2] <- "runif(1, 0.3, 0.5)"
    starting.BE[4, 3] <- "runif(1, 0.5, 0.7)"
    mis.path.BE <- matrix(0, 4, 4)
    mis.path.BE[4, 1:2] <- "runif(1, -0.1, 0.1)"
    BE <- bind(path.BE, starting.BE, misspec=mis.path.BE)

Similar to LISREL, in this matrix the row number represents response variables and the column number represents predictors. For example, freeing the (3, 2) element is to estimate the regression coefficient from Y2 to Y3 (in other words, the regression of Y3 on Y2). To include random parameters in data generation, the appropriate names used to draw random parameters should be set in the appropriate positions in the population parameter/starting values matrix and model misspecification. The misspecified direct effects are also specified here. Notice that the `runif(1, -0.1, 0.1)` (the uniform distribution object ranging from -0.1 to 0.1) is put in the elements (4, 1) and (4, 2) of the misspecified regression coefficient matrix to represent the misspecified direct effects. Make sure that single or double quotation is used for all random distributions to be evaluated later. Note that a nonrecursive model (with feedback loop) is not allowed in this program. Users may use the **rawDraw** function to see each draw of the BE matrix object.

The indicator covariance matrix is separated into the indicator variance vector and the indicator correlation (or residual correlation) matrix. First, the indicator correlation is specified:

    residual.error <- diag(4)
    residual.error[1,2] <- residual.error[2,1] <- NA
    RPS <- binds(residual.error, "rnorm(1,0.3,0.1)")

In this example, only the indicator correlation between Y1 and Y2 is estimated. Because the model misspecification is not defined in the error correlation, we do not need to specify the _misspec_ argument here. For indicator variances, the default in _simsem_ is to make the overall indicator variances equal to 1 and all indicator variances are estimated in a path analysis model. 

The matrix set of the path analysis model object can be specified by the **model** function:

    Path.Model <- model(RPS = RPS, BE = BE, modelType="Path")

where **PS** is the indicator correlation matrix and **BE** is the matrix of regression coefficients. The _modelType_ is "Path" to indicate that this model template is a-path analysis model.

The **model.path** function can be used as a shortcut for building path-analysis model template:

    Path.Model <- model.path(RPS = RPS, BE = BE)

The result object are created with:

    Output <- sim(1000, n=500, Path.Model)
    summary(Output)
    summaryParam(Output)
    getCutoff(Output, 0.05)
    plotCutoff(Output, 0.05)

This example uses a sample size of 500 and uses 1000 replications. 

The figure below shows the output of the **summary** function:

![Example 4 Model Output](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex4/ex4summaryresult.png)

The figure below shows the output of the **summaryParam** function:

![Example 4 Model Output Parameter](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex4/ex4summaryparamresult.png)
	
The figure below shows the graph provided by the **plotCutoff** function:

![Example 4 SSD](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex4/ex4fit.png)

Note that the printout from the **summary** and **summaryParam** functions provides a slightly different output. There are nine columns in the parameter estimates and standard errors section. The first four columns are the same as previous examples (see [Example 1](https://github.com/simsem/simsem/wiki/Example-1:-Getting-Started)). The last five columns are:

5. **Average.Param** The average of random parameter values underlying the simulated data across all replications
6. **SD.Param** The standard deviation of the random parameter values
7. **Average.Bias** The average bias of the parameter estimates from the random parameters of each replication.
8. **SD.Bias** The standard deviation of the bias of all parameter estimates. This value is expected to be equal to the average of standard errors across all replications (i.e. the empirical standard errors) if random parameters are specified.
9. **Coverage** Proportion of replications with confidence intervals containing the random parameter values in each replication.

This printout is shown only when random parameters are specified. 

[Here](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version03/ex4/ex4.R) is the summary of the whole script in this example.

# Remarks 

## Indicator Variances

We can directly specify the indicator variances by changing Lines 19-20 to:

    VE <- bind(rep(NA, 4), 1)
    Path.Model <- model(RPS = RPS, BE = BE, VE = VE, modelType="Path")

where **VE** is the vector of the indicator variances (In SEM models, **VE** means the overall variances of factors). Users cannot specify the error variances (**VPS**) of indicators and the overall indicators variances at the same time.

## Indicator Means

This program can directly specify the indicator means (instead of the measurement intercepts) by:

    ME <- bind(rep(NA, 4), 0)
    Path.Model <- model(RPS = RPS, BE = BE, ME = ME, modelType="Path")

where **ME** is the vector of the indicator means (In SEM models, **ME** means the overall means of factors). Users cannot specify the indicator intercepts (**AL**) and the overall indicators means at the same time. 

## Generate data bound with the underlying parameter values

Users might wish to create a dataset and see the population values underlying the specific dataset. As shown in [Example 3](https://github.com/simsem/simsem/wiki/Example-3:-Model-Misspecification), the _params_ argument can be used:

    dat <- generate(Path.Model, 500, params=TRUE)

# Functions Review

* **model.path** A shortcut for the model function where Path is the type of model.
