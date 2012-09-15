# Model Description

This example will demonstrate how to model an auxiliary variable in the data and how to create data with missing data that is missing at random (MAR) given the auxiliary variable. The auxiliary variable is not the variables of interest but it influences the missing pattern (e.g., the higher the value of the auxiliary variable is, the higher the chance of missing in a target variable). In this example, we will make all target variables have a chance of missing if the specified auxiliary variables are greater a given value (e.g., its mean).

The model in this example is two-factor confirmatory factor analysis model with three indicators each. The factor loadings are uniformly distributed from 0.5 to 0.7. The factor correlation is uniformly distributed from 0.3 to 0.5. The error covariances are set to make the indicator variance of 1. Next, an auxiliary variable with a variance of 1 is included in the model and it correlates with measurement errors ranging from -0.4 to 0.4 based on a uniform distribution. For the model misspecification, the cross loadings range from -0.2 to 0.2 based on a uniform distribution. The overall percent of missing values is 10%. However, for each case the data may be missing if and only if the auxiliary-variable value is greater than 0.5. Because the auxiliary variable has the mean of 0 and the variance of 1, the auxiliary-variable value can be interpreted as standard score.

![Example 10 Model](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex10/ex10model.png)

# Syntax

The model parameters and trivial misspecification are specified:

    loading <- matrix(0, 7, 2)
    loading[1:3, 1] <- NA
    loading[4:6, 2] <- NA
    mis.loading <- matrix(0, 7, 2)
    mis.loading[1:3, 2] <- "runif(1, -0.2, 0.2)"
    mis.loading[4:6, 1] <- "runif(1, -0.2, 0.2)"
    LY <- bind(loading, "runif(1, 0.5, 0.7)", misspec=mis.loading)

    latent.cor <- matrix(NA, 2, 2)
    diag(latent.cor) <- 1
    RPS <- binds(latent.cor, "runif(1, 0.3, 0.5)")

    error.cor <- diag(7)
    error.cor[1:6, 7] <- NA
    error.cor[7, 1:6] <- NA
    RTE <- binds(error.cor, "runif(1, -0.4, 0.4)")

    VX <- bind(rep(NA, 7), 1)

    CFA.Model.Aux <- model(LY = LY, RPS = RPS, RTE = RTE, VY = VX, modelType="CFA") 

There are two new things here. First, the correlations between the auxiliary variable and the target-variables measurement errors are freely estimated. Second, the **VX** command is the total variances of indicators. As shown in Example 1, this is the default of the program. This command is explicitly shown here to emphasize the existence of the auxiliary variable. Note that the auxiliary variables are not involved with trivial model misspecification: the cross loadings are not related to Variable 7. 
 
Next, Variable 7 is a covariate and predict the missing pattern of Variables 1-6. The missing object can be specified to handle missing at random process:

    missmodel <- miss(pmMAR=0.1, cov=7, ignoreCols="group", threshold = 0.5)

The **pmMAR** argument is the percentage of overall missing values. The **cov** argument is the index of covariate in a dataset (a variable that will not have missing values). The **ignoreCols** is the variable that does not have any missing values and does not involve in predicting missing pattern. The **threshold** argument is the value that dividse between the area to impose missing and the area not to impose missing (the area with missing values is always above the threshold). Note that the **m** argument for the number of imputations is not specified so the full-information maximum likelihood is used. The default threshold is the mean of the covariate. Currently, in any cases with Y7 > 0.5, the missing values will be imposed so that the overall missing is 10%.

In details, the proportion of the auxiliary variable over 0.5 is approximately 31%. Therefore, there is a 32% (overall missing / proportion of auxiliary variable = .1 / .31 = .32) chance that the other variables corresponding to the case which the value of auxiliary variable is over 0.5 will be missing. 

A data set can be generated and imposed the missing values:

    dat <- generate(CFA.Model.Aux, n=200)
    dat <- impose(missmodel, dat)

Actually, we can use **CFA.Model.Aux** for a Monte Carlo simulation. However, accounting for an auxiliary variable is a tedious task. This package allows you to only set the model for the analysis model and specify the list of auxiliary variables. Then, the package will create the model accounting for auxiliary variables (in the full information maximum likelihood) or take out the list of auxiliary variables and analyze by the analysis model in the multiple imputation. 
	
Now, you may specify the analysis model (i.e., with six variables):

    loading2 <- matrix(0, 6, 2)
    loading2[1:3, 1] <- NA
    loading2[4:6, 2] <- NA
    
    latent.cor2 <- matrix(NA, 2, 2)
    diag(latent.cor2) <- 1
    
    error.cor2 <- diag(NA, 6)

    CFA.Model <- estmodel(LY = loading2, PS = latent.cor2, TE = error.cor2, modelType="CFA", 
        indLab=paste0("y", 1:6))
	
The auxiliary variable can be included or excluded from the analysis model. We may analyze the generated data with six variables in the model and account for the auxiliary variable by the _aux_ argument:

    out <- analyze(CFA.Model, dat, aux="y7")

The _aux_ argument is an index or a name of auxiliary variable. See the technical details below. Alternatively,

    out <- analyze(CFA.Model, dat, miss=missmodel)

By default, the covariates (variables in the _cov_ argument) are used as auxiliary variables. Thus, the auxiliary variables are accounted here.

The result object is specified and investigated:

    Output <- sim(1000, n=200, model=CFA.Model, generate=CFA.Model.Aux, miss=missmodel)
    getCutoff(Output, 0.05)
    plotCutoff(Output, 0.05)
    summary(Output)

The figure below shows the graph provided by the **plotCutoff** function:

![Example 10 SSD](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex10/ex10fit.png)

The figure below shows the screen provided by the **summary** function from the result object:

![Example 10 Summary Result](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex10/ex10summaryresult.png)

[Here](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version03/ex10/ex10.R) is the summary of the whole script in this example.

# Remarks

## Multiple imputation

To use the multiple imputation, the syntax in Line 24 can be specified as:

    missmodel <- miss(pmMAR=0.1, cov=7, ignoreCols=8, threshold = 0.5, m=5)

## Methods to account for auxiliary variables

The techniques used to account for auxiliary variables in the full information maximum likelihood method in this package are both extra-dependent-variables and saturated-correlates approaches. For all path analysis models, the extra dependent-variables approach is used. For all confirmatory factor analysis and structural equation modeling models, the saturated-correlates approach is mainly used. When an indicator with no measurement error exists (see Examples 11 or 12), the extra-dependent-variables approach is used such that the factors on the indicators predict the auxiliary variables. See [here](http://www.tandfonline.com/doi/abs/10.1080/10705510802154307) for the details of both approaches.

## Not Use Covariate as Auxiliary Variable

If we want to create data that the missingness depends on the value of an auxiliary variable but analyze the data by not accounting for the auxiliary variable, the syntax in Lines 33-35 can be changed to:

    missmodel <- miss(pmMAR=0.1, cov=7, ignoreCols="group", threshold = 0.5, covAsAux=FALSE)
    out <- analyze(CFA.Model, dat, miss=missmodel)

The **covAsAux** argument in the **simMissing** function means to not include the specified covariate as auxiliary variable but treat as the real variable in data analysis. In other words, all seven variables are used in data analysis. Therefore, the **indLab** argument in the **model** function is used to extract only the first six variables in data analysis. By this way, the auxiliary variable will not be accounted, as well as analyzed, by model object.
