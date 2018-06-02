# Model Description

The first example is confirmatory factor analysis (CFA) model with two factors and three indicators each. Factor loadings are .7. Error variances are .51 to make the indicator variances equal to 1. The factor correlation is .5. 

![Example 1 Model](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex1/ex1model.png)

When using simsem, users specify models in a LISREL matrix format. To specify a CFA model, three matrices are required: the factor loading, error covariance, and factor covariance matrices. This package has two options to specify error covariance and factor covariance matrices. First, similar to the LISREL format, matrices can represent covariance matrices. Second, unlike LISREL, covariance matrices can be separated into a correlation matrix and a variance vector. The second option is a useful feature in this package such that standardized parameter values can be directly specified in the code. The second option will be introduced first in this example. Then, the option for specifying the covariance matrix will be introduced in the [second example](https://github.com/simsem/simsem/wiki/Example-2:-Covariance-Matrix-Specification). 

# Syntax

When creating matrices for data generation and analysis, _simsem_ will create a matrix object. Matrix objects have two components: free/fixed parameters and popultation parameter/starting values. In the free/fixed parameters part, the elements of the matrix can be divided into two types: 1) **NA** or text (the name of a parameter, such as "param1") and 2) numbers. **NA** or text means that the element is freely estimated in the model. Numbers means that the element is fixed as a specified number, usually as 0. For example, with fixed factor method for scaling identification, factor loading matrix parameters will be **NA** in elements (1,1), (2,1), (3,1), (4,2), (5,2), and (6,2) (these are the estimated factor loadings). Other elements in the matrix are 0. This can be scripted in R as:

    loading <- matrix(0, 6, 2) #create a matrix of all 0s
    loading[1:3, 1] <- NA #specify free parameters with NA
    loading[4:6, 2] <- NA

Note that texts can be specified for free parameters too. 

    loading <- matrix(0, 6, 2) #create a matrix of all 0s
    loading[1:3, 1] <- c("a1", "a2", "a3") #specify free parameters with texts
    loading[4:6, 2] <- c("a4", "a5", "a6")

Any elements that have the same text will be equally constrained, which will be shown in the [fifth example](https://github.com/simsem/simsem/wiki/Example-5:-Equality-Constraint). 

The second part of the matrix object is a matrix of population parameter values (for data generation) or starting values (for data analysis) of the free parameters. In data simulation, these population parameters will be used as the data generation model. The elements of this matrix can be a number that provides the same population value across replications or a text for a random parameter (which will be clarified in the [third example](https://github.com/simsem/simsem/wiki/Example-3:-Model-Misspecification)). In this example, all population parameters/starting values of the factor loading matrix are 0.7. Thus, a new matrix with 6 rows and 2 columns is created and the (1,1), (2,1), (3,1), (4,2), (5,2), and (6,2) elements are specified as 0.7 (the factor loadings). The _R_ script is

    loadingValues <- matrix(0, 6, 2)  
    loadingValues[1:3, 1] <- 0.7  
    loadingValues[4:6, 2] <- 0.7

Next, combine two parts to create the factor loading matrix object by the **bind** command:

    LY <- bind(loading, loadingValues)

If the parameter/starting values of a matrix are the same for all parameters, instead of specifying as a matrix, one parameter/starting value can be put in the **bind** command:

    LY <- bind(loading, 0.7)

Users can view all specifications in a matrix object by using the summary function by:

    summary(LY)

In the population parameters/starting values portion, if an element is not free, the population parameters/starting value will be automatically set as blanks.  

As explained above, the covariance matrix can be separated into two parts: a vector of error variances (or indicator variances) and error correlations. By default, indicator variances (as well as factor variances, which will be described later) are set to 1. Thus, the factor loading can be interpreted as standardized factor loadings. The error variances by default are free parameters. From this example, the error variances are .51, which implies that indicator variances are 1 (i.e., .7×1×.7 + .51). Therefore, we will not set any error variances (or any indicator variances) and use the program default by skipping the error-variance specification and set only error correlations. There are no error correlations in this example; therefore, the error correlation matrix is set to be an identity matrix without any free parameters:

    error.cor <- matrix(0, 6, 6)
    diag(error.cor) <- 1

Because there are no free parameters in the error correlation matrix, parameter/starting values are not applicable. Next, make the error correlation matrix a symmetric matrix object by using the **binds** function:

    RTE <- binds(error.cor)

The **binds** command is actually the **bind** command with setting the _symmetric_ argument as TRUE. The **binds** function limits users control over free parameters and constants such that the elements above and below the diagonal line are the same (i.e., symmetric). The population parameter/starting values are not required with the **binds** command (as well as with **bind**) so there is only one attribute of the free parameters in this function.  

The last matrix is the factor covariance matrix. Again, the factor covariance matrix can be separated into two parts: a vector of factor variances (or factor residual variances) and a matrix of factor correlation (or factor residual correlation). The default in this program is that the factor variances are constrained to be 1. All exogenous and endogenous factor variances are fixed parameters (i.e., fixed factor method of scale identification). Therefore, the only thing we need to specify is the factor correlation. For all correlation matrices, the diagonal elements are 1. In this model, we allow the only one element of factor correlation to be freely estimated and have the parameter/starting value of 0.5. Thus, latent correlation matrix is specified as:

    latent.cor <- matrix(NA, 2, 2) #specify a 2x2 matrix of NAs
    diag(latent.cor) <- 1 #set the diagonal of the matrix to 1

The matrix object is created for this factor correlation by

    RPS <- binds(latent.cor, 0.5) #Defaults to making all NA values in the matrix .5

At this point, all required matrices for CFA are specified. The next step is to create an object containing the set of matrices (the factor loading matrix, the factor correlation matrix, and the error correlation matrix). The _R_ script will be:

    CFA.Model <- model(LY = LY, RPS = RPS, RTE = RTE, modelType="CFA")

This example uses CFA; therefore, the **modelType** argument of **CFA** function is used. Similar to the LISREL notation, **LY** means the factor loading matrix, **RPS** means the factor correlation matrix, and **RTE** means the error correlation matrix. You may notice that **RPS** and **RTE** begin with _‘R’_ to be indicated as correlation matrices. This step will apply all defaults of this package, in this case: free error variances and to fix factor variances to 1. This default can be seen by the summary function:

    summary(CFA.Model)

The first part of the summary is the parameter table used for data analysis using **lavaan**. The second part is the matrices and vectors used for data generation. Note that the X-side LISREL notation is no longer supported. 

Instead of specifying the **modelType** argument, the **model.cfa** function may be used: 

    CFA.Model <- model.cfa(LY = LY, RPS = RPS, RTE = RTE)

This object will be referred to as model template. The model template can be used for data generation, data analysis, or Monte Carlo simulation. 

A data based on the model template can be created by the **generate** function:  

    dat <- generate(CFA.Model, 200)

The first argument is the model template. The second argument is a desired sample size, which is 200 in this example. Next, the model template can be used in data analysis by the **analyze** function:

    out <- analyze(CFA.Model, dat)

The first argument is the model template. The second argument is the target dataset. Please check [Example 13](https://github.com/simsem/simsem/wiki/Example-13:-Analyzing-Real-Data-and-Monte-Carlo-Approach-for-Model-Fit-Evaluation) for a more convenient way in data analysis. The output is provided in the **lavaan** object. In the future, models will be fit with various SEM packages. Currently, the model can be only fit with the **lavaan** package, which is the default of this program. 

Finally, the model template can be used to create many simulated data sets and analyze each one by the **sim** function:

    Output <- sim(1000, n=200, CFA.Model)

The first attribute is the number of replications. The second attribute is the sample size (See [Example 17](https://github.com/simsem/simsem/wiki/Example-17:-Simulation-with-Varying-Sample-Size) for varying sample size). The third attribute is the model template. Sometimes, the model template for data generation and data analysis are different (see [Example 6](https://github.com/simsem/simsem/wiki/Example-6:-Power-Analysis-in-Model-Evaluation)). For this example, the data generation and data analysis are based on the same model template. After submitting this command, the program will simulate 1000 datasets and analyze each of the datasets by the specified model. The output are summarized in the result object. The result object contains all information from each replication in the simulation (e.g., parameter estimates, standard errors, fit indices values, and parameter values) and can be used to summarize results from the simulation:

    summary(Output)

The figure below shows the output of the **summary** function:

![Example 1 Result Object Summary](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex1/ex1result.png)

The summary on the screen has mainly three sections: the fit indices cutoffs based on each alpha level, the summary of parameter estimates and standard errors, and the correlation among fit indices. For the cutoffs, note that the larger the alpha level, the more lenient the cutoffs are. For the parameter estimates and the standard errors, there are seven columns provided:

1. _Estimate.Average_: Average of parameter estimates
2. _Estimate.SD_: Standard deviation of parameter estimates (the empirical standard errors)
3. _Average.SE_: Average of standard errors of each parameter estimate
4. _Power_: The proportion of significant parameter estimates
5. _Std.Est_: Average of standardized parameter estimates
6. _Std.SD_: Standard deviation of standardized parameter estimates (the empirical standard errors) 
7. _Average.Param_: Population parameter values underlying simulated data
8. _Average.Bias_: Average relative bias of parameter estimates 
(relative bias = (population parameter - average parameter estimate)/ population parameter
9. _Coverage_: Proportion replication with confidence intervals containing the population parameter values.

Those values in columns 5-7 have different meanings when parameters are treated as random, which are shown in the [Example 4](https://github.com/simsem/simsem/wiki/Example-4:-Random-Parameters). Note that we use the _lavaan_-style parameter names: `=~` is loading, `~~` is covariance, `~` is regression, and `~1` is intercept. By default, the indicator names are _y1_, _y2_, ... and the factor names are _f1_, _f2_, ... . Please see the remark below for how to change the indicator and factor labels. The number preceding all parameter names are the group numbers.

If users want the fit indices cutoffs, the **summaryFit** function can be used:

    summaryFit(Output)

The figure below shows the output of the **summaryFit** function:

![Example 1 Result Object Summary Fit](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex1/ex1summaryFit.png)

If users want the parameter estimates and the standard errors of all replications only, the **summaryParam** function can be used:

    summaryParam(Output)

The figure below shows the output of the **summaryParam** function:

![Example 1 Result Object Summary Parameter](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex1/ex1summaryparam.png)

The result object are ready for creating the sampling distribution of fit indices. You can find a fit indices cutoff based on the percentile point of the sampling distribution of fit indices. For example, we wish to find the 95th percentile (alpha level = .05). The **getCutoff** function can be used:

    getCutoff(Output, 0.05)

The first argument is the result object. The second argument is the alpha level. You can see the sampling distribution of fit indices with the cutoffs in a set of figures:

    plotCutoff(Output, 0.05)

The figure below shows the graph provided by the **plotCutoff** function:

![Example 1 SSD](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex1/ex1fit.png)

The result object is set in a specific seed number (i.e., 123321). Therefore, the result should be replicated. The seed number could be changed by adding the **seed** argument in the **sim** function:

    Output <- sim(1000, n=200, CFA.Model, seed=751785)

If users who have a computer with multiple processors, this package can ask _R_ to run with multiple processors by setting the **multicore** argument as **TRUE**: 

    Output <- sim(1000, n=200, CFA.Model, multicore=TRUE)

The default is to use the maximum numbers of the processors in the machine. The users can specify their desired number of processors by adding the **numProc** argument:

    Output <- sim(1000, n=200, CFA.Model, multicore=TRUE, numProc=2)

[Here](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version03/ex1/ex1.R) is the summary of the whole script in this example.

# Remarks

## Error and factor variances

Users may want to explicitly specify the error variances and the factor variances. This can be done by changing Lines 13-14 to:

    error.var <- rep(NA, 6)
    VTE <- bind(error.var, 0.51)  
      
    factor.var <- rep(1, 2)
    VPS <- bind(factor.var)  
      
    CFA.Model <- model(LY = LY, RPS = RPS, RTE = RTE, VTE = VTE, VPS = VPS, modelType="CFA")

where **VTE** is the vector of the error variance and **VPS** is the vector of the factor variance

## Indicator and factor intercepts

Users may want to include the indicators intercepts or the factor intercepts (or means) by changing Lines 13-14 to

    intercept <- rep(NA, 6)
    TY <- bind(intercept, 0)  
      
    factor.mean <- rep(0, 2)
    AL <- bind(factor.mean)  
      
    CFA.Model <- model(LY = LY, RPS = RPS, RTE = RTE, TY = TY, AL = AL, modelType="CFA")

where **TY** is the vector of the indicator intercepts and **AL** is the vector of the factor intercepts

## Indicator variances

_simsem_ can directly specify the indicator variances (instead of the error variances) by

    indicator.var <- rep(NA, 6)
    VY <- bind(indicator.var, 1)  
      
    CFA.Model <- model(LY = LY, RPS = RPS, RTE = RTE, VY = VY, modelType="CFA")

where **VY** is the vector of the indicator variances. You cannot specify the error variances of indicators and the overall indicators variances at the same time.

## Indicator means

_simsem_ can directly specify indicator means (instead of measurement intercepts) by

    indicator.mean <- rep(NA, 6)
    MY <- simVector(indicator.mean, 0)  
      
    CFA.Model <- model(LY = LY, RPS = RPS, RTE = RTE, MY = MY, modelType="CFA")

where **MY** is the vector of indicator means. Users cannot specify indicator intercepts and the overall indicators means at the same time. 

## More details in parameter summary

In the **summaryParam** function, relative bias, standardized bias, and relative bias in standard errors can be calculated by setting the **detail** argument as **TRUE**. 

    summaryParam(Output, detail=TRUE)

The figure below shows the output of the **summaryParam** function with more details:

![Example 1 Result Object Summary Parameter Detail]()

Details of how they are calculated are available in help file of the **summaryParam** function:

    ?summaryParam 

## More details in parameter summary

In the **summaryParam** function, relative bias, standardized bias, and relative bias in standard errors can be calculated by setting the **detail** argument as **TRUE**. 

    summaryParam(Output, detail=TRUE)

The figure below shows the output of the **summaryParam** function with more details:

![Example 1 Result Object Summary Parameter Detail](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex1/ex1summaryparamdetail.png)

Details of how they are calculated are available in help file of the **summaryParam** function:

    ?summaryParam 

## Change indicator and factor labels

The indicator and factor labels can be specified in the **model** function by using the _indLab_ and _facLab_ arguments:

**This function still does not work well currently**

    CFA.Model <- model(LY = LY, RPS = RPS, RTE = RTE, VTE=VTE, modelType = "CFA", indLab=c("pos1", "pos2", 
        "pos3", "neg1", "neg2", "neg3"), facLab=c("posaffect", "negaffect"))

## More methods for the result object

Many functions have been written as the useful methods of the result object. Users may check them by accessing the help file of the result object class:

    class?SimResult

Most methods listed in the help file will be introduced in later examples. Currently, users may check the **summaryConverge**, **summaryPopulation**, and **summaryShort** functions.

## Get Additional Outputs

The result objects save model fit indices, parameter estimates, and standard errors from each replication. Sometimes, additional outputs (e.g., modification indices or factor scores) are of interest. Users may use the _outfun_ argument in the **sim** function to get extra output from lavaan object. For example, users can save the modification indices of each replication:

    outfun <- function(object) {
        lavInspect(object, "mi")
    }
    Output <- sim(1000, n=200, CFA.Model, outfun=outfun)

Then, the modification indices of each replication can be extracted from the result object:

    getExtraOutput(Output)

The output is saved as a list. Users may use for loop, **sapply**, or **lapply** to analyze the output. For example, the average modification indices of cross-loadings are extracted:

    mi <- getExtraOutput(Output)
    crossloadmi <- rep(NA, length(mi))
    for(i in 1:length(mi)) {
        crossloadmi[i] <- mean(getElement(mi, i)$mi[4:9])
    }

The _crossloadmi_ object is a vector of the average modification indices of cross-loadings from all replications.

# Function Review

* **bind** Create matrix and vector objects
* **binds** Create symmetric matrix object
* **model** Create model template for data generation, data analysis, or Monte Carlo simulation.
* **generate** Create data from the model template
* **analysis** Analyze data from the model template
* **sim** Create result of simulation
* **summary** Summarize all objects in the _simsem_ package
* **summaryFit** Summary of fit indices
* **summaryParam** Summary of parameter estimates and standard errors
* **getCutoff** Get the fit indices cutoff with a priori alpha level
* **plotCutoff** Plot the sampling distribution of fit indices
* **summaryShort** Provide a brief description of all objects in the _simsem_ package
* **model.cfa** A shortcut for the **model** function where CFA is the type of model.
* **getExtraOutput** Get the additional outputs specified in the _outfun_ argument of the **sim** function
