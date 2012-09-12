# Model Description

In this example, we will focus on a special kind of CFA: a growth curve model. The growth curve model in this example specifies two factors as and intercept and slope. The factor loadings of the intercept factor are all fixed to 1. The factor loadings of the slope factor are fixed to 0, 1, 2, and 3, representing linear change across time. In the population model, the intercept factor has a mean of 5 and a variance of 1. The slope factor has a mean of 1 and a variance of 0.25. All error variances are 1.2.

In this model, we will add a trivial misspecification. In other words, we will specify a model such that the specified model is a good (but not perfect) approximation of the desired population. For example, the changes in the population model may not exactly follow a linear trend but the specification as a linear trend is still a good approximation of the population model. As shown in the Figure shown below, we will add a minor model misspecification that the factor loadings from the slope factor to the indicators representing Time 2 and 3 deviated from 1 and 2 by ±0.1. For example, (0, 0.9, 2.05, 3) or (0, 1.05, 1.94, 3) are the examples of the population model which is well approximated by (0, 1, 2, 3).

![Example 3 Model](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex3/ex3model.png)

# Syntax

The factor loading matrix is specified:

    factor.loading <- matrix(NA, 4, 2)
    factor.loading[,1] <- 1
    factor.loading[,2] <- 0:3
    LY <- bind(factor.loading)

The factor variance vector is specified:

    factor.var <- rep(NA, 2)
    factor.var.starting <- c(1, 0.25)
    VPS <- bind(factor.var, factor.var.starting)

The factor correlation matrix is specified:

    factor.cor <- matrix(NA, 2, 2)
    diag(factor.cor) <- 1
    RPS <- binds(factor.cor, 0.5)

The factor mean vector is specified:

    factor.mean <- rep(NA, 2)
    factor.mean.starting <- c(5, 1)
    AL <- bind(factor.mean, factor.mean.starting)

The error variance vector is specified (with the **rep** function put directly in the argument of a function.):

    VTE <- bind(rep(NA, 4), 1.2)

Next, the error correlation matrix is specified:

    RTE <- binds(diag(4))
	
The **diag** function creates an identity matrix. The attribute of the **diag** function means the number of row and columns in the identity matrix.

Finally, the indicator intercepts vector is specified:

    TY <- bind(rep(0, 4))

The CFA object that represents the growth curve model is specified:

    LCA.Model <- model(LY=LY, RPS=RPS, VPS=VPS, AL=AL, VTE=VTE, RTE=RTE, TY=TY, modelType="CFA")

where **LY** is the factor loading matrix, **RPS** is the factor correlation matrix, **RTE** is the error correlation matrix, **VPS** is the factor variance vector, **VTE** is the error variance vector, **AL** is the factor mean vector, and **TY** is the measurement intercept vector.

As the previous example, the data, model, and result objects are specified:

    Output <- sim(1000, n = 300, LCA.Model)
    getCutoff(Output, 0.05)
    plotCutoff(Output, 0.05)
    summary(Output)

The figure below shows the graph provided by the **plotCutoff** function for the result object without model misspecification:

![Example 3 SSD without misspecification](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex3/ex3fit.png)

This example uses a sample size of 300 and 1000 replications. From the previous codes, the data sets based on perfect linear model are created. Alternatively, the data sets with trivial misspecification can be created. That is, the factor loadings from the slope factor to the indicators representing Times 2 and 3 vary ±0.1. Thus, we need to make an object representing the variation. In _R_, the **runif** function can be used to draw a number from a uniform distribution, which, for this example, the lower bound is -0.1 and upper bound is 0.1: 

    runif(1, -0.1, 0.1)

In **runif** function, the first argument is the number of draw. Only one number from the distribution is drawn. The second and third arguments are the lower bound and upper bounds. Other distributions are available, such as a normal distribution (with the **rnorm** function).

Next, we need to apply the **runif** function to the desired parameters in the model. We need to apply the uniform distribution object to the factor loadings from the slope factor to the indicators representing Times 2 and 3. Therefore, we need to create a factor loading matrix and put the random distribution into the factor loading matrix:

    loading.trivial <- matrix(0, 4, 2)
    loading.trivial[2:3, 2] <- "runif(1, -0.1, 0.1)"

Then, this trivial misspecification is added in the matrix object representing factor loadings using the **bind** function:

    LY.mis <- bind(factor.loading, misspec=loading.trivial)

The **misspec** argument is used for adding trivial misspecification. Importantly, make sure that the distribution is put into single or double quotations. The quote is used to protect the evaluation of `runif(1, -0.1, 0.1)`. The evaluation of the argument will be made when the model template is used later. We may see how the internal program evaluate the matrix object with trivial misspecification. The **rawDraw** function can be used to see how this matrix randomly draws numbers from the specified distributions:

    rawDraw(LY.mis)

The result is a list with two elements: real parameters only and real parameters added by misspecification. You may rerun the **rawDraw** function many times. You will notice that the second elements will change every time.

Because we have the new factor loading matrix (with trivial misspecification), the new model template is needed:

    LCA.Mis <- model(LY=LY.mis, RPS=RPS, VPS=VPS, AL=AL, VTE=VTE, RTE=RTE, TY=TY, modelType="CFA") 

Now, we are ready to create a new result object and examine the results of the simulation:

    Output.Mis <- sim(1000, n=300, model=LCA.Mis)
    getCutoff(Output.Mis, 0.05)
    plotCutoff(Output.Mis, 0.05)
    summary(Output.Mis)

The figure below shows the graph provided by the **plotCutoff** function for the result object with trivial misspecification:

![Example 3 SSD with misspecification](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex3/ex3fitmis.png)

The fit indices cutoffs from the simulation results without the trivial misspecification is more stringent than from the simulation result with the trivial misspecification.

[Here](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version03/ex3/ex3.R) is the summary of the whole script in this example.

# Remarks

## Random drawn from the model template

The **draw** function can be used to see how the model template randomly draws numbers from the specified distributions:

    draw(LCA.Mis)

The result is the three-level nested list. The first level represents the number of groups. [Example 6]() will show how to specify multiple groups. The second level represents the different aspects of parameters: (a) _param_ only real parameters, (b) _misspec_ real parameters plus model misspecification, and (c) _misOnly_ model misspecification only. The third level represents different matrices in the model.

## Generate data bound with the underlying parameter values

When data are generated by the model template, users may wish to know the underlying population parameters of each data set. Users may specify the _params_ argument in the **generate** function as **TRUE** to see the underlying parameters:

    dat <- generate(LCA.Mis, 300, params=TRUE)

# Function Review

* **rawDraw** Draw a set of values from a matrix or vector object
* **draw** Draw a set of real and misspecified parameters from a model template
