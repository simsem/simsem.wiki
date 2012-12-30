# Model Description

In this example, we will focus on a special kind of CFA: a growth curve model. The growth curve model in this example specifies two factors as and intercept and slope. The factor loadings of the intercept factor are all fixed to 1. The factor loadings of the slope factor are fixed to 0, 1, 2, and 3, representing linear change across time. In the population model, the intercept factor has a mean of 5 and a variance of 1. The slope factor has a mean of 1 and a variance of 0.25. All error variances are 1.2.

In this model, we will add a trivial misspecification. In other words, we will specify a model such that the specified model is a good (but not perfect) approximation of the desired population. For example, the changes in the population model may not exactly follow a linear trend but the specification as a linear trend is still a good approximation of the population model. As shown in the Figure shown below, we will add a minor model misspecification that the factor loadings from the slope factor to the indicators representing Time 2 and 3 deviated from 1 and 2 by ±0.1. For example, (0, 0.9, 2.05, 3) or (0, 1.05, 1.94, 3) are the examples of the population model which is well approximated by (0, 1, 2, 3).

![Example 3 Model](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version02/ex3/ex3model.png)

# Syntax

The factor loading matrix is specified:

    factor.loading <- matrix(NA, 4, 2)
    factor.loading[,1] <- 1
    factor.loading[,2] <- 0:3
    LY <- simMatrix(factor.loading)

The factor variance vector is specified:

    factor.var <- rep(NA, 2)
    factor.var.starting <- c(1, 0.25)
    VPS <- simVector(factor.var, factor.var.starting)

The factor correlation matrix is specified:

    factor.cor <- matrix(NA, 2, 2)
    diag(factor.cor) <- 1
    RPS <- symMatrix(factor.cor, 0.5)

The factor mean vector is specified:

    factor.mean <- rep(NA, 2)
    factor.mean.starting <- c(5, 1)
    AL <- simVector(factor.mean, factor.mean.starting)

The error variance vector is specified (with the **rep** function put directly in the argument of a function.):

    VTE <- simVector(rep(NA, 4), 1.2)

Next, the error correlation matrix is specified:

    RTE <- symMatrix(diag(4))
	
The **diag** function creates an identity matrix. The attribute of the **diag** function means the number of row and columns in the identity matrix.

Finally, the indicator intercepts vector is specified:

    TY <- simVector(rep(0, 4))

The CFA object that represents the growth curve model is specified:

    LCA.Model <- simSetCFA(LY=LY, RPS=RPS, VPS=VPS, AL=AL, VTE=VTE, RTE=RTE, TY=TY)

where **LY** is the factor loading matrix, **RPS** is the factor correlation matrix, **RTE** is the error correlation matrix, **VPS** is the factor variance vector, **VTE** is the error variance vector, **AL** is the factor mean vector, and **TY** is the measurement intercept vector.

As the previous example, the data, model, and result objects are specified:

    Data.True <- simData(LCA.Model, 300)
    SimModel <- simModel(LCA.Model)
    Output <- simResult(1000, Data.True, SimModel)
    getCutoff(Output, 0.05)
    plotCutoff(Output, 0.05)
    summaryParam(Output)

The figure below shows the graph provided by the **plotCutoff** function for the result object without model misspecification:

![Example 3 SSD without misspecification](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version02/ex3/ex3fit.png)

This example uses a sample size of 300 and 1000 replications. The next step is to add trivial misspecification. That is, the factor loadings from the slope factor to the indicators representing Times 2 and 3 vary ±0.1. Thus, we need to make an object representing the variation. This object is called a distribution object. For this example, the uniform distribution with lower bound of -0.1 and upper bound of 0.1 is needed. This is specified by the **simUnif** function:

    u1 <- simUnif(-0.1, 0.1)

The first attribute is the lower bound and the second attribute is the upper bound. Other distributions are available, such as a normal distribution (with the **simNorm** function). We can use this object to sample a random number from this uniform distribution by the **run** function:

    run(u1)

We can also use **summary** function to see the specification of this object. We may plot the distribution object by the **plotDist** function :

    plotDist(u1)

The figure below shows the graph provided by the **plotDist** function for the uniform distribution object:

![Example 3 Uniform Distribution](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version02/ex3/ex3distunif.png)

Next, we need to apply the distribution object to the desired parameters in the model. We need to apply the uniform distribution object to the factor loadings from the slope factor to the indicators representing Times 2 and 3. Therefore, we need to create a factor loading matrix and put the distribution object into the factor loading matrix. The process is similar to building the **simMatrix** object. The only difference is to use the distribution object name in the parameter/starting values matrix:

    loading.trivial <- matrix(0, 4, 2)
    loading.trivial[2:3, 2] <- NA
    loading.mis <- simMatrix(loading.trivial, "u1")

Make sure that the distribution object name is put into single or double quotations in the parameter/starting value specification. The run function can be used to see how this matrix randomly draws numbers from the specified distribution. Because this example has trivial misspecification in only factor loadings, we are ready to create an object with the set of the matrices containing model misspecification, called a misspecified set object. The function name to create the misspecified set object depends on an analysis model. This example uses a **simMisspecCFA** function to represent the misspecification in CFA model:

    LCA.Mis <- simMisspecCFA(LY = loading.mis)

The **summary** function can be used to see the specification of this object. To add the trivial misspecification into the data object use the **misspec** attribute in the **simData** command:

    Data.Mis <- simData(LCA.Model, 300, misspec = LCA.Mis)

The parameters from the misspecification set will added on top of the population parameters specified in the **simSetCFA** object and data will be created based on the combined parameters. Users may use the **run** function on this object to create data from the population with trivial misspecification. We retain the same analysis model; therefore, we do need to change the model object. Finally, we are ready to create a new result object and examine the results of the simulation:

    Output.Mis <- simResult(1000, Data.Mis, SimModel)
    getCutoff(Output.Mis, 0.05)
    plotCutoff(Output.Mis, 0.05)
    summaryParam(Output.Mis)

The figure below shows the graph provided by the **plotCutoff** function for the result object with trivial misspecification:

![Example 3 SSD with misspecification](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version02/ex3/ex3fitmis.png)

The fit indices cutoffs from the simulation results without the trivial misspecification is more stringent than from the simulation result with the trivial misspecification.

[Here](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version02/ex3/ex3.R) is the summary of the whole script in this example.

# Remarks

## Distribution Objects

Click [here](https://github.com/simsem/simsem/wiki/Distribution-Objects) to go to the list of other distribution objects.

## Skewness and Kurtosis

We can compute the skewness and excessive kurtosis of the distribution object by the **skew** and **kurtosis** functions:

    u1 <- simUnif(-0.1, 0.1)
    skew(u1)
    kurtosis(u1)

Note that the **skew** and **kurtosis** function work on a vector of a variable or a data frame as well. See here for the description of [skewness](http://mathworld.wolfram.com/Skewness.html) and [excessive kurtosis](http://mathworld.wolfram.com/Kurtosis.html).

# Function Review

* **simUnif** Create parameters distributed as uniform distribution
* **simNorm** Create parameters distributed as normal distribution
* **simMisspecCFA** Create set of matrices for misspecification in CFA
* **plotDist** Plot a distribution object
