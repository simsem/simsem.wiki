# Model Description

This example will show how to impose missing values into datasets. The model of this example is the Multi-Trait, Multi-Method (MTMM) model. There are three traits in this model. Y1, Y4, and Y7 are measured by a common method. The model is shown below. The trivial model misspecification is specified in cross-loadings and error correlations. Note that the cross-loadings in the construct side are only specified because the cross-loadings in the method side do not make sense. We specify that the percentage of missing data will be approximately 20% in all variables.  

![Example 7 Model](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version02/ex7/ex7model.png)

# Syntax

All relevant distribution objects are specified:

    u2 <- simUnif(-0.2, 0.2)
    u49 <- simUnif(0.4, 0.9)
    u36 <- simUnif(0.3, 0.6)
    n1 <- simNorm(0, 0.1)
    n21 <- simNorm(0.2, 0.1)
    n31 <- simNorm(0.3, 0.1)
    n41 <- simNorm(0.4, 0.1)

The factor loading matrix is specified:

    loading <- matrix(0, 9, 4)
    loading[1:3, 1] <- NA
    loading[4:6, 2] <- NA
    loading[7:9, 3] <- NA
    loading[c(1, 4, 7), 4] <- NA
    loading.v <- matrix(0, 9, 4)
    loading.v[1:3, 1] <- "u49"
    loading.v[4:6, 2] <- "u49"
    loading.v[7:9, 3] <- "u49"
    loading.v[c(1, 4, 7), 4] <- "u36"
    LY <- simMatrix(loading, loading.v)

For some users, typing values into a matrix might be easier. Users might consider the data.entry function:

    loading <- matrix(0, 9, 4)
    data.entry(loading)
	
Then, users can edit each element of the loading matrix. The loading matrix should appear as:

![Example 7 Data Entry](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version02/ex7/ex7dataeditor.png)

The syntax of the factor correlation matrix is:

    faccor <- diag(4)
    faccor[1, 2] <- faccor[2, 1] <- NA
    faccor[1, 3] <- faccor[3, 1] <- NA
    faccor[2, 3] <- faccor[3, 2] <- NA
    faccor.v <- diag(4)
    faccor.v[1, 2] <- faccor.v[2, 1] <- "n41"
    faccor.v[1, 3] <- faccor.v[3, 1] <- "n21"
    faccor.v[2, 3] <- faccor.v[3, 2] <- "n31"
    RPS <- symMatrix(faccor, faccor.v)

In this example, suntax is shortend to keep from entering values twice. The semi-colon is used to save space. Users may wish to use separate lines instead of the semi-colons in order to aid in debugging. The factor variances are set as 1 by the program default. There is no correlation among measurement errors. The error correlation matrix is specified:

    RTE <- symMatrix(diag(9))

Thus, the MTMM model is set up:

    mtmm.model <- simSetCFA(LY=LY, RPS=RPS, RTE=RTE)

The trivial model misspecification is specified:

    error.cor.mis <- matrix(NA, 9, 9)
    diag(error.cor.mis) <- 1
    RTE.mis <- symMatrix(error.cor.mis, "n1")  
      
    loading.mis <- matrix(NA, 9, 4)
    loading.mis[is.na(loading)] <- 0
    loading.mis[,4] <- 0
    LY.mis <- simMatrix(loading.mis, "u2")  
      
    mtmm.model.mis <- simMisspecCFA(RTE = RTE.mis, LY=LY.mis)

Next, we need to specify a missing object. This object will indicate both the amount of missingness imposed in the simulated data and the method to handle missing data. The missing object can be made by the **simMissing** function:

    SimMissing <- simMissing(pmMCAR=0.2, numImps=5)

The **pmMCAR** argument indicates the proportion of values in each variable that will be missing completely at random. The **numImps** argument is the number of imputations run on each simulated data set, which implies using the multiple imputation method in missing data handling. If the **numImps** argument is not specified (or set to 0), the missing data handling method will be full information maximum likelihood.

The data object and the model object are specified:

    SimData <- simData(mtmm.model, 500, misspec = mtmm.model.mis)
    SimModel <- simModel(mtmm.model)

We can create only one dataset, impose missing values, and analyze the data:

    data <- run(SimData)
    data <- run(SimMissing, data)
    result <- run(SimModel, data, SimMissing)
    summary(result) 

The figure below shows the screen provided by the **summary** function:

![Example 7 Summary Model Output](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version02/ex7/ex7summarymodelout.png)

The **run** function on the missing object with a dataset as the second argument will impose missing values on the data. Also, we can add the missing object on the third argument of the **run** function. The summary of the result will provide two new columns: **FMI1** and **FMI2**. These are the fraction missing information for each parameter using two different methods.

The result object can be specified and investigated:

    Output <- simResult(1000, SimData, SimModel, SimMissing)
    getCutoff(Output, 0.05)
    plotCutoff(Output, 0.05)
    summary(Output)

The figure below shows the graph provided by the **plotCutoff** function:

![Example 7 SSD](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version02/ex7/ex7fit.png)

The figure below shows the screen provided by the **summary** function:

![Example 7 Summary Result 1](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version02/ex7/ex7summaryresult1.png)

![Example 7 Summary Result 2](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version02/ex7/ex7summaryresult2.png)

Note that the simulation could be slow because we create five copies of a dataset (i.e., multiple imputation) in each replication. Therefore, we need to run the MTMM model for five times in each replication. 

The summary of the **simResult** object will provide four new columns: the means and the standard deviations of **FMI1** and **FMI2** across replications. 

[Here](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version02/ex7/ex7.R) is the summary of the whole script in this example.

# Remarks

## No Missing Columns

If users wish to not impose missing values on a set of variables, they can specify the ignoreCols argument in the missing object in the Line 46 as:

    SimMissing <- simMissing(pmMCAR=0.2, numImps=5, ignoreCols=c(1, 4, 7))

Variables 1, 4, and 7 will not have any missing values.

# Function Review

* **simMissing** Create a missing object