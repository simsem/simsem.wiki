# Model Description

This example will show how to impose missing values into datasets. The model of this example is the Multi-Trait, Multi-Method (MTMM) model. There are three traits in this model. Y1, Y4, and Y7 are measured by a common method. The model is shown below. The trivial model misspecification is specified in cross-loadings and error correlations. Note that the cross-loadings in the construct side are only specified because the cross-loadings in the method side do not make sense. We specify that the percentage of missing data will be approximately 20% in all variables.  

![Example 7 Model](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex7/ex7model.png)

# Syntax

The factor loading matrix with trivial misspecification in cross loadings is specified:
    
    loading <- matrix(0, 9, 4)
    loading[1:3, 1] <- NA
    loading[4:6, 2] <- NA
    loading[7:9, 3] <- NA
    loading[c(1, 4, 7), 4] <- NA
    loading.v <- matrix(0, 9, 4)
    loading.v[1:3, 1] <- "runif(1,.4,.9)"
    loading.v[4:6, 2] <- "runif(1,.4,.9)"
    loading.v[7:9, 3] <- "runif(1,.4,.9)"
    loading.v[c(1, 4, 7), 4] <- "runif(1,.3,.6)"
    loading.mis <- matrix("runif(1,-.2,.2)", 9, 4)
    loading.mis[is.na(loading)] <- 0
    loading.mis[,4] <- 0
    LY <- bind(loading, loading.v, misspec=loading.mis)

For some users, typing values into a matrix might be easier. Users might consider the data.entry function:

    loading <- matrix(0, 9, 4)
    data.entry(loading)
	
Then, users can edit each element of the loading matrix. The loading matrix should appear as:

![Example 7 Data Entry](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex7/ex7dataeditor.png)

The syntax of the factor correlation matrix is:

    faccor <- diag(4)
    faccor[1, 2] <- faccor[2, 1] <- NA
    faccor[1, 3] <- faccor[3, 1] <- NA
    faccor[2, 3] <- faccor[3, 2] <- NA
    faccor.v <- diag(4)
    faccor.v[1, 2] <- faccor.v[2, 1] <- "rnorm(1,.4,.1)"
    faccor.v[1, 3] <- faccor.v[3, 1] <- "rnorm(1,.2,.1)"
    faccor.v[2, 3] <- faccor.v[3, 2] <- "rnorm(1,.3,.1)"
    RPS <- binds(faccor, faccor.v)

The factor variances are set as 1 by the program default. The error correlation matrix with trivial misspecification in error correlations is specified:

    error.cor.mis <- matrix("rnorm(1,0,.1)", 9, 9)
    diag(error.cor.mis) <- 1
    RTE <- binds(diag(9), misspec=error.cor.mis)

Thus, the MTMM model is set up:

    mtmm.model <- model(LY=LY, RPS=RPS, RTE=RTE, modelType="CFA")

Next, we need to specify a missing object. This object will indicate both the amount of missingness imposed in the simulated data and the method to handle missing data. The missing object can be made by the **miss** function:

    miss.model <- miss(pmMCAR=0.2, ignoreCols="group", m=5)

The **pmMCAR** argument indicates the proportion of values in each variable that will be missing completely at random. The **ignoreCols** argument is the column which missing values are not imposed. When the **analyze** or **sim** function is used, the grouping variable is automatically put in the ignored variable list. The **m** argument is the number of imputations run on each simulated data set, which implies using the multiple imputation method in missing data handling. If the **m** argument is not specified (or set to 0), the missing data handling method will be full information maximum likelihood.

We can create only one dataset, impose missing values, and analyze the data:

    dat <- generate(mtmm.model, 500)
    dat <- impose(miss.model, dat) # Users may try not to put ignoreCols="group".
    out <- analyze(mtmm.model, dat, miss=miss.model) 

The **impose** function on the missing object with a dataset as the second argument will impose missing values on the data. The result is provided in **lavaan** format. Users may use `inspect(out, "impute")` to check the fraction missing information and others.

The result object can be specified and investigated:

    Output <- sim(1000, n=500, mtmm.model, miss=miss.model)
    getCutoff(Output, 0.05)
    plotCutoff(Output, 0.05)
    summary(Output)

The figure below shows the graph provided by the **plotCutoff** function:

![Example 7 SSD](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex7/ex7fit.png)

The figure below shows the screen provided by the **summary** function:

![Example 7 Summary Result 1](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex7/ex7summaryresult1.png)

![Example 7 Summary Result 2](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex7/ex7summaryresult2.png)

Note that the simulation could be slow because we create five copies of a dataset (i.e., multiple imputation) in each replication. Therefore, we need to run the MTMM model for five times in each replication. 

The summary of the **simResult** object will provide four new columns: the means and the standard deviations of **FMI1** and **FMI2** across replications. 

[Here](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version03/ex7/ex7.R) is the summary of the whole script in this example.

# Remarks

## No Missing Columns

TBA

## Missing at random

TBA

## Alternative imputation package

TBA

## Additional arguments in multiple imputation

TBA


## Additional arguments

`chi` and `convergentCutoff`

# Function Review

* **miss** Create a missing object
* **impose** Impose missing values on a data set