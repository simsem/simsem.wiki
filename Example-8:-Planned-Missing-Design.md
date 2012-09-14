# Model Description

This example will show how to implement a planned missing data. The model of this example is confirmatory factor analysis model with 4 factors and 12 indicators in each factor. We will make a three-form design such that the Indicators 1-3 in each factor are observed in all form, Indicators 4-6 are missing in Form 1, Indicators 7-9 are missing in Form 2, and Indicators 10-12 are missing in Form 3. The factor loading of all indicators are uniformly distributed from 0.4 to 0.9. The factor correlations are uniformly distributed from 0.1 to 0.6. The error variances are constrained such that the indicators variances will be equal to 1. The trivial model misspecification is specified in cross-loadings only, which is uniformly distributed from -0.2 to 0.2.

![Example 8 Model](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex8/ex8model.png)

# Syntax

The parameter model is specified:

    loading <- matrix(0, 48, 4)
    loading[1:12, 1] <- NA
    loading[13:24, 2] <- NA
    loading[25:36, 3] <- NA
    loading[37:48, 4] <- NA
    loading.mis <- matrix("runif(1, -0.2, 0.2)", 48, 4)
    loading.mis[is.na(loading)] <- 0
    LY <- bind(loading, "runif(1, 0.4, 0.9)", misspec=loading.mis)
      
    faccor <- matrix(NA, 4, 4)
    diag(faccor) <- 1
    RPS <- binds(faccor, "runif(1, 0.1, 0.6)")

    RTE <- binds(diag(48))

    CFA.model <- model(LY=LY, RPS=RPS, RTE=RTE, modelType="CFA")

Next, we need to specify a missing object specifying the three-form design. We need to make a group of variables in Set X (variables without any missing values), Set 1, Set 2, and Set 3. Subjects with Form 1 will answer the variables in Set X, Set 1 and Set 2. Subjects with Form 2 will answer the variables in Set X, Set 1 and Set 3. Subjects with Form 3 will answer the variables in Set X, Set 2 and Set 3. After we specify the sets of variables, we group them together in a list and make a missing object:

    setx <- c(1:3, 13:15, 25:27, 37:39)
    set1 <- setx + 3
    set2 <- set1 + 3
    set3 <- set2 + 3
    itemGroups <- list(setx, set1, set2, set3)
    missModel <- miss(nforms=3, itemGroups=itemGroups, m=5)

The **nforms** argument means the number of forms in the planned missing data design. The **itemGroups** argument means the list representing sets of variables. The number of sets must be greater than the number of forms by 1. Then, the **numImps** argument is the number of imputations. 

The data, model, and result objects are made and investigated:

    Output <- sim(5, n=1000, CFA.model, miss=missModel)
    getCutoff(Output, 0.05)
    plotCutoff(Output, 0.05)
    summary(Output)

The figure below shows the graph provided by the **plotCutoff** function:

![Example 8 SSD](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex8/ex8fit.png)

Again, the simulation could be slow because we use five copies of a dataset (multiple imputation) in each replication. 

[Here](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version03/ex8/ex8.R) is the summary of the whole script in this example.

# Remark

## Two-Method Design

Users may implement a two-method design. For example, Indicators 1 is an expensive measurement and users wish to measure it for only 50% of all subjects. The missing object in Line 33 can be changed to:

    missModel <- miss(twoMethod=c(1, 0.5), numImps=5)

where the **twoMethod** argument is the specification of the two-method design. It takes a vector with two arguments: the index of variable that researchers wish to impose missing values and the proportion of missing values.
