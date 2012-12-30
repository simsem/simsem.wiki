# Model Description

This example will demonstrate how to model an auxiliary variable in the data and how to create data with missing data that is missing at random (MAR) given the auxiliary variable. The auxiliary variable is not the variables of interest but it influences the missing pattern (e.g., the higher the value of the auxiliary variable is, the higher the chance of missing in a target variable). In this example, we will make all target variables have a chance of missing if the specified auxiliary variables are greater a given value (e.g., its mean).

The model in this example is two-factor confirmatory factor analysis model with three indicators each. The factor loadings are uniformly distributed from 0.5 to 0.7. The factor correlation is uniformly distributed from 0.3 to 0.5. The error covariances are set to make the indicator variance of 1. Next, an auxiliary variable with a variance of 1 is included in the model and it correlates with measurement errors ranging from -0.4 to 0.4 based on a uniform distribution. For the model misspecification, the cross loadings range from -0.2 to 0.2 based on a uniform distribution. The overall percent of missing values is 10%. However, for each case the data may be missing if and only if the auxiliary-variable value is greater than 0.5. Because the auxiliary variable has the mean of 0 and the variance of 1, the auxiliary-variable value can be interpreted as standard score.

![Example 12 Model](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version02/ex12/ex12model.png)

# Syntax

All relevant distribution objects are specified:

    u57 <- simUnif(0.5, 0.7)
    u4 <- simUnif(-0.4, 0.4)
    u35 <- simUnif(0.3, 0.5)

The model parameters are specified:

    loading <- matrix(0, 7, 2)
    loading[1:3, 1] <- NA
    loading[4:6, 2] <- NA
    LX <- simMatrix(loading, "u57")  
      
    latent.cor <- matrix(NA, 2, 2)
    diag(latent.cor) <- 1
    RPH <- symMatrix(latent.cor, "u35")  
      
    error.cor <- diag(7)
    error.cor[1:6, 7] <- NA
    error.cor[7, 1:6] <- NA
    RTD <- symMatrix(error.cor, "u4")  
      
    VX <- simVector(rep(NA, 7), 1)  
      
    CFA.Model.Aux <- simSetCFA(LX = LX, RPH = RPH, RTD = RTD, VX = VX)

There are two new things here. First, the correlations between the auxiliary variable and the target-variables measurement errors are freely estimated. Second, the **VX** command is the total variances of indicators. As shown in Example 1, this is the default of the program. This command is explicitly shown here to emphasize the existence of the auxiliary variable.
 
Trivial model misspecification can be specified:

    mis.loading <- matrix(0, 7, 2)
    mis.loading[1:3, 2] <- NA
    mis.loading[4:6, 1] <- NA
    mis.LY <- simMatrix(mis.loading, "u2")  
      
    CFA.Mis.Model <- simMisspecCFA(LY = mis.LY)

Note that the auxiliary variables are not involved with trivial model misspecification: the cross loadings are not related to Variable 7. 

We create a data object (with 200 cases) based on this model:

    SimData <- simData(CFA.Model.Aux, 200, misspec = CFA.Mis.Model)

Actually, we can use **CFA.Model.Aux** for creating a model object. However, accounting for an auxiliary variable is a tedious task. This package allows you to only set the model for the analysis model and specify the list of auxiliary variables. Then, the package will create the model accounting for auxiliary variables (in the full information maximum likelihood) or take out the list of auxiliary variables and analyze by the analysis model in the multiple imputation. 
	
Now, you may specify the analysis model (i.e., with six variables). If you already have the model with auxiliary variables, you may extract only a part of the model, **CFA.Model.Aux**, by the **extract** function:

    CFA.Model <- extract(CFA.Model.Aux, y=1:6)

The y argument is the index of target variables. We need to keep the first six variables for the analysis model. You may use the **summary** function to check the new object. 
	
The model object is created:

    SimModel <- simModel(CFA.Model)

This model object will have only six target variables. Then, we need to specify the missing object to impose missing values such that missingness depends on the auxiliary variable. To repeat, the missing values are imposed only when the covariate value of a case is over 0.5. The missing object is specified:

    SimMissing <- simMissing(pmMAR=0.1, cov=7, numImps=5, threshold=0.5)

The **pmMAR** argument is the percentage of overall missing values. The **cov** argument is the index of covariate in a dataset (a variable that will not have missing values). The **numImps** argument is the number of imputations, which implies that the following data analysis will use multiple imputation. The **pCov** argument is the proportion of data that have missing values based on MAR process. 

The selection is based on the values of the specified covariate. The proportion of the auxiliary variable over 0.5 is approximately 31%. Therefore, there is a 32% (overall missing / proportion of auxiliary variable = .1 / .31 = .32) chance that the other variables corresponding to the case which the value of auxiliary variable is over 0.5 will be missing. 
	
To generate a dataset, impose missing values, and analyze the generated data. The syntax is:

    data <- run(SimData, dataOnly=FALSE)
    data <- run(SimMissing, data)
    out <- run(SimModel, data, simMissing=SimMissing)
    summary(out)

The figure below shows the screen provided by the **summary** function:

![Example 12 summary modelOut](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version02/ex12/ex12summaryModelOut.png)

The first line is to create data. The **dataOnly = FALSE** provides the data, population parameter values and other setups in the data generation as well. The second line imposes missing values on the data. The third line analyzes the data with a specified missing object. The list of auxiliary variables is the **cov** argument in the missing object. The fourth line summarizes the output from data analysis. In multiple imputation, all variables are used in the multiple imputation and the auxiliary variables will be excluded from the data analysis. If full information maximum likelihood is used (not specify the **numImps** argument in the missing object), the auxiliary variables will be included in the model. See Remarks for further details. 

The result object is specified and investigated:

    Output <- simResult(1000, SimData, SimModel, SimMissing)
    getCutoff(Output, 0.05)
    plotCutoff(Output, 0.05)
    summary(Output)

The figure below shows the graph provided by the **plotCutoff** function:

![Example 12 SSD](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version02/ex12/ex12fit.png)

The figure below shows the screen provided by the **summary** function from the result object:

![Example 12 Summary Result](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version02/ex12/ex12summaryresult.png)

[Here](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version02/ex12/ex12.R) is the summary of the whole script in this example.

# Remarks

## Full Information Maximum Likelihood

To use the full-information maximum likelihood, the syntax in Line 33 can be specified as:

    SimMissing <- simMissing(pmMAR=0.1, cov=7, threshold=0.5)

The **numImps** is not specified here (it can also be set it to 0 for the full information maximum likelihood method).

## Methods to account for auxiliary variables

The techniques used to account for auxiliary variables in the full information maximum likelihood method in this package are both extra-dependent-variables and saturated-correlates approaches. For all path analysis models, the extra dependent-variables approach is used. For all confirmatory factor analysis and structural equation modeling models, the saturated-correlates approach is mainly used. When an indicator with no measurement error exists (see Examples 11 or 12), the extra-dependent-variables approach is used such that the factors on the indicators predict the auxiliary variables. See [here](http://www.tandfonline.com/doi/abs/10.1080/10705510802154307) for the details of both approaches.

## Specifying Auxiliary Variables in the **simModel** function

The list of auxiliary variables can be specified when building the model object. Line 40 can be changed to:

    SimModel <- simModel(CFA.Model, auxiliary = 7)

The auxiliary argument can take the index (column number) or the variable name of the desired auxiliary variable.

## Not Use Covariate as Auxiliary Variable

If we want to create data that the missingness depends on the value of an auxiliary variable but analyze the data by not accounting for the auxiliary variable, the syntax in Lines 33-35 can be changed to:

SimMissing <- simMissing(pmMAR=0.1, cov=7, numImps=5, threshold = 0.5, covAsAux=FALSE)

SimModel <- simModel(CFA.Model, indLab=1:6)

The **covAsAux** argument in the **simMissing** function means to not include the specified covariate as auxiliary variable but treat as the real variable in data analysis. In other words, all seven variables are used in data analysis. Therefore, the **indLab** argument in the **simModel** is used to extract only the first six variables in data analysis. By this way, the auxiliary variable will not be accounted, as well as analyzed, by model object.

# Function Review

* **extract** Extract a subset of a specified object