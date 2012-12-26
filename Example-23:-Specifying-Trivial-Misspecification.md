# Model Description

This example shows how to use the program to put different types of trivial misspecification. In almost all previous examples, the specified trivial misspecification settings are _random_ (e.g., all cross loadings are uniformly distributed from -0.2 to 0.2). Three other methods of misspecification are introduced in this example: _fixed_, _maximal_, and _ranged_ methods. 

Like the [Example 7](https://github.com/simsem/simsem/wiki/Example-7:-Analyzing-Real-Data-and-then-Run-Monte-Carlo-Simulation), the Monte Carlo approach in model fit evaluation will be used. The target dataset is the the Holzinger and Swineford (1939) data that have three factors with three indicators each. The data will be analyzed by confirmatory factor analysis with three factors with three indicators each. The resulting standardized parameter estimates will be used for data generation. 

![Example 23 Model](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex23/ex23model.png)

Before doing the Monte Carlo simulation for model fit evaluation, different methods for imposing trivial misspecification can be used. We will implement the different examples using different methods for imposing trivial misspecification here. The first example is to not put any trivial misspecification. The second and third examples are to put a fixed method of misspecification. The fixed method is to find an exemplar of maximally acceptable misspecifications (e.g., a misspecified cross loading of size .3). In the second example, the cross loadings from Factor 2 to Indicator 1 and Factor 3 to Indicator 4 with the magnitude of 0.3 are imposed on top of the estimated standardized parameters.

![Example 23 Misspecification 1](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex23/ex23misspec1.png)

In the third example, the cross loadings from Factor 1 to Indicator 6 and Factor 2 to Indicator 9 with the magnitude of 0.3 are imposed on top of the estimated standardized parameters.

![Example 23 Misspecification 2](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex23/ex23misspec2.png)

The fourth and the fifth examples shows how to impose the trivial misspecification by the random method. The random method treats a model misspecification as random and it has a distribution. Thus, the random method can account for a wide range of possible misspecified models. The fourth example is to make all cross-loadings as uniform distribution from -0.3 to 0.3. The fifth example is to make all cross-loadings as normal distribution with the mean of 0 and the standard deviation of 0.15. See the figures below of all possible cross-loadings (red lines).

![Example 23 Misspecification 3](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex23/ex23misspec3.png)

The sixth example shows how to impose the trivial misspecification by the maximal method. The maximal method also accommodates the fact that there could be a range of trivial misspecifications. However, instead of using a random value within the range, the maximal method selects the misspecification that provides maximum misfit and uses it to define the population. In the sixth example, several sets of different cross-loadings are drawn from uniform distribution from -0.3 to 0.3. Then, the set providing the largest population misfit (quantified by RMSEA) is picked and impose on the real parameters. 

The seventh example shows how to impose the trivial misspecification by the ranged method. The ranged method will keep drawing a set of trivial misspecification and pick one that has a desired population misfit (e.g., RMSEA ranges from .02 to .05). The seventh example draws different sets of cross-loadings from uniform distribution from -0.3 to 0.3 and pick the set of cross-loadings that has population RMSEA between .02 and .05.

From these different trivial misspecification, we will find the _p_ value whether the obtained fit indices from the real data are in the ranged of simulated sampling distributions using different methods of trivial misspecification. We will also show the power of the Monte Carlo method in rejecting minimally unacceptable misfit. In this severely misspecified model, we will add three cross-loadings (i.e., Factor 1 to Indicator 4, Factor 2 to Indicator 7, and Factor 3 to Indicator 1; See Figure below) having uniform distribution from 0.6 to 0.9. Again, we will draw multiple sets of severely cross-loadings and pick the set providing the minimum misfit. We will be referred this method as the _minimal_ method.

![Example 23 Misspecification 4](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex23/ex23misspec4.png)

# Syntax

Similar to the [Example 7](https://github.com/simsem/simsem/wiki/Example-7:-Analyzing-Real-Data-and-then-Run-Monte-Carlo-Simulation), the target dataset can be analyzed. The analysis can be done by either **cfa** function in the lavaan package or the **analysis** function:

    library(lavaan)
    loading <- matrix(0, 9, 3)
    loading[1:3, 1] <- NA
    loading[4:6, 2] <- NA
    loading[7:9, 3] <- NA
    targetmodel <- estmodel(LY = loading, modelType = "CFA", indLab = paste("x", 1:9, sep=""))
    out <- analyze(targetmodel, HolzingerSwineford1939)

The sample size of the dataset is saved:

    samplesize <- nrow(HolzingerSwineford1939)

If trivial mispecification is not specified, the model template can be created from the lavaan output by the **model.lavaan** function and the simulation can be obtained by the **sim** function:

    template1 <- model.lavaan(out, std = TRUE)
    simOut1 <- sim(1000, n = samplesize, template1)
    getCutoff(simOut1, alpha = 0.05)
    pValue(out, simOut1)

The _std_ argument is used to create data based on standardized parameters. This feature helps in specifying cross-loadings to be in standardized parameters (for the following simulations).

The figure below shows the graph provided by the **getCutoff** function when there is no misspecification:

![Example 23 cutoff 1](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex23/ex23cutoff1.png)

The figure below shows the graph provided by the **pValue** function when there is no misspecification:

![Example 23 pvalue 1](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex23/ex23pvalue1.png)

In the second example, the trivial misspecification is specified as fixed. The cross loadings from Factor 2 to Indicator 1 and Factor 3 to Indicator 4 with the magnitude of 0.3 are specified as trivial misspecification and are added to the **model.lavaan** function:

    loadingMis2 <- matrix(0, 9, 3)
    loadingMis2[1,2] <- 0.3
    loadingMis2[4,3] <- 0.3
    template2 <- model.lavaan(out, LY = loadingMis2, std = TRUE)
    simOut2 <- sim(1000, n = samplesize, template2, createOrder = c(1, 3, 2))
    getCutoff(simOut2, alpha = 0.05)
    pValue(out, simOut2)

Note that the trivial misspecification in factor loadings is specified in the _LY_ argument of the **model.lavaan** function. The trivial misspecifications for other matrices and vectors are available. Further, the _createOrder_ argument is specified to fill all unspecified parameters (e.g., residual variances) before adding trivial misspecification (i.e., 3 before 2). That is, the misspecification is added after the error variances are calculated.

The figure below shows the graph provided by the **getCutoff** function with the fixed misspecification:

![Example 23 cutoff 2](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex23/ex23cutoff2.png)

The figure below shows the graph provided by the **pValue** function with the fixed misspecification:

![Example 23 pvalue 2](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex23/ex23pvalue2.png)

In the third example, the trivial misspecification is specified as fixed. The cross loadings from Factor 1 to Indicator 6 and Factor 2 to Indicator 9 with the magnitude of 0.3 are specified as trivial misspecification and are added to the **model.lavaan** function:

    loadingMis3 <- matrix(0, 9, 3)
    loadingMis3[6,1] <- 0.3
    loadingMis3[9,2] <- 0.3
    template3 <- model.lavaan(out, LY = loadingMis3, std = TRUE)
    simOut3 <- sim(1000, n = samplesize, template3, createOrder = c(1, 3, 2))
    getCutoff(simOut3, alpha = 0.05)
    pValue(out, simOut3)

The figure below shows the graph provided by the **getCutoff** function with the second fixed misspecification:

![Example 23 cutoff 3](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex23/ex23cutoff3.png)

The figure below shows the graph provided by the **pValue** function with the second fixed misspecification:

![Example 23 pvalue 3](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex23/ex23pvalue3.png)

In the fourth example, the trivial misspecification is specified as random. All possible cross loadings are specified as uniform distribution from -0.3 to 0.3 and are added to the **model.lavaan** function:

    loadingMis4 <- matrix(0, 9, 3)
    loadingMis4[4:9, 1] <- "runif(1, -0.3, 0.3)"
    loadingMis4[c(1:3, 7:9),2] <- "runif(1, -0.3, 0.3)"
    loadingMis4[1:6,3] <- "runif(1, -0.3, 0.3)"
    template4 <- model.lavaan(out, LY = loadingMis4, std = TRUE)
    simOut4 <- sim(1000, n = samplesize, template4, createOrder = c(1, 3, 2))
    getCutoff(simOut4, alpha = 0.05)
    pValue(out, simOut4)

The figure below shows the graph provided by the **getCutoff** function with the random misspecification:

![Example 23 cutoff 4](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex23/ex23cutoff4.png)

The figure below shows the graph provided by the **pValue** function with the random misspecification:

![Example 23 pvalue 4](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex23/ex23pvalue4.png)

In the fifth example, the trivial misspecification is specified as random. All possible cross loadings are specified as normal distribution with the mean of 0 and the standard deviation of 0.15 and are added to the **model.lavaan** function:

    loadingMis5 <- matrix(0, 9, 3)
    loadingMis5[4:9, 1] <- "rnorm(1, 0, 0.15)"
    loadingMis5[c(1:3, 7:9),2] <- "rnorm(1, 0, 0.15)"
    loadingMis5[1:6,3] <- "rnorm(1, 0, 0.15)"
    template5 <- model.lavaan(out, LY = loadingMis5, std = TRUE)
    simOut5 <- sim(1000, n = samplesize, template5, createOrder = c(1, 3, 2))
    getCutoff(simOut5, alpha = 0.05)
    pValue(out, simOut5)

The figure below shows the graph provided by the **getCutoff** function with the second random misspecification:

![Example 23 cutoff 5](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex23/ex23cutoff5.png)

The figure below shows the graph provided by the **pValue** function with the second random misspecification:

![Example 23 pvalue 5](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex23/ex23pvalue5.png)

In the sixth example, the trivial misspecification is specified as maximal. Several sets of different cross-loadings are drawn from uniform distribution from -0.3 to 0.3. Then, the set providing the largest population misfit (quantified by RMSEA) is picked and impose on the real parameters. The maximal method of trivial misspecification can be specified:

    loadingMis6 <- matrix(0, 9, 3)
    loadingMis6[4:9, 1] <- "runif(1, -0.3, 0.3)"
    loadingMis6[c(1:3, 7:9),2] <- "runif(1, -0.3, 0.3)"
    loadingMis6[1:6,3] <- "runif(1, -0.3, 0.3)"
    template6 <- model.lavaan(out, LY = loadingMis6, std = TRUE)
    simOut6 <- sim(1000, n = samplesize, template6, createOrder = c(1, 3, 2), optMisfit = "max", 
        optDraws = 100)
    getCutoff(simOut6, alpha = 0.05)
    pValue(out, simOut6)

In the **sim** function, the **optMisfit** is specified as "max" to find the set of parameters with the _maximum_ trivial misspecification. The **optDraws ** is the number of draws used to find the maximum misfit.

The figure below shows the graph provided by the **getCutoff** function with the maximal misspecification:

![Example 23 cutoff 6](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex23/ex23cutoff6.png)

The figure below shows the graph provided by the **pValue** function with the maximal misspecification:

![Example 23 pvalue 6](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex23/ex23pvalue6.png)

In the seventh example, the trivial misspecification is specified as ranged. Several sets of different cross-loadings are drawn from uniform distribution from -0.3 to 0.3. Then, the set providing the population misfit (quantified by RMSEA) between 0.2 and 0.5 is picked and impose on the real parameters. The ranged method of trivial misspecification can be specified:

    loadingMis7 <- matrix(0, 9, 3)
    loadingMis7[4:9, 1] <- "runif(1, -0.1, 0.1)"
    loadingMis7[c(1:3, 7:9),2] <- "runif(1, -0.1, 0.1)"
    loadingMis7[1:6,3] <- "runif(1, -0.1, 0.1)"
    template7 <- model.lavaan(out, LY = loadingMis7, std = TRUE)
    simOut7 <- sim(1000, n = samplesize, template7, createOrder = c(1, 3, 2), misfitType = "RMSEA", 
        misfitBounds = c(0.02, 0.05), maxDraw = 200)
    getCutoff(simOut7, alpha = 0.05)
    pValue(out, simOut7)

In the **sim** function, the _misfitBound_ argument is specified as a vector of the minimum and maximum values of the population misfit to be retained, the _misfitType_ argument represents the type of population misfit, which is RMSEA here (see help page for more details), and the _maxDraw_ argument is the maximum number of draws used to find the specified population misfit. 

The figure below shows the graph provided by the **getCutoff** function with the specified range of misspecification:

![Example 23 cutoff 7](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex23/ex23cutoff7.png)

The figure below shows the graph provided by the **pValue** function with the specified range of misspecification:

![Example 23 pvalue 7](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex23/ex23pvalue7.png)

From above, we can calculate the _p_ value based on different specification of trivial misspecification. Currently, we will find the power of each method of trivial misspecification. First, the alternative model with severe misspecification is created by the minimal method. That is, three cross-loadings (Factor 1 to Indicator 4, Factor 2 to Indicator 7, and Factor 3 to Indicator 1) are uniformly distributed from 0.6 and 0.9. Next, those cross-loadings are drawn multiple times and the set that provides the minimal population misfit is picked. The minimally severe misspecification can be specified:

    loadingMisAlt <- matrix(0, 9, 3)
    loadingMisAlt[4, 1] <- "runif(1, 0.6, 0.9)"
    loadingMisAlt[7, 2] <- "runif(1, 0.6, 0.9)"
    loadingMisAlt[1, 3] <- "runif(1, 0.6, 0.9)"
    templateAlt <- model.lavaan(out, LY = loadingMisAlt, std = TRUE)
    simOutAlt <- sim(1000, n = samplesize, templateAlt, createOrder = c(1, 3, 2), optMisfit="min", 
        optDraws = 100)
    getCutoff(simOutAlt, alpha = 0.05)
    pValue(out, simOutAlt)

In the **sim** function, the **optMisfit** argument is specified as "min" in order to pick the minimum value of population misfit. The **optDraws** is the number of draws used to find the maximum misfit. The power of rejecting the minimally severe misspecified model can be calculated by the **getPowerFit** function:

    getPowerFit(simOutAlt, nullObject=simOut1) 
    getPowerFit(simOutAlt, nullObject=simOut2) 
    getPowerFit(simOutAlt, nullObject=simOut3) 
    getPowerFit(simOutAlt, nullObject=simOut4) 
    getPowerFit(simOutAlt, nullObject=simOut5) 
    getPowerFit(simOutAlt, nullObject=simOut6) 
    getPowerFit(simOutAlt, nullObject=simOut7) 

The first argument is the simulation from the severely misspecified model (alternative model) and the second argument is the simulation from the no or trivially misspecified model (null model).

The figure below shows the graph provided by the **getPowerFit** function when the null model has no misspecification: 

![Example 23 getPower 1](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex23/ex23power1.png)

The figure below shows the graph provided by the **getPowerFit** function when the null model has the fixed misspecification: 

![Example 23 getPower 2](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex23/ex23power2.png)

The figure below shows the graph provided by the **getPowerFit** function when the null model has the second fixed misspecification: 

![Example 23 getPower 3](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex23/ex23power3.png)

The figure below shows the graph provided by the **getPowerFit** function when the null model has the random misspecification: 

![Example 23 getPower 4](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex23/ex23power4.png)

The figure below shows the graph provided by the **getPowerFit** function when the null model has the second random misspecification: 

![Example 23 getPower 5](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex23/ex23power5.png)

The figure below shows the graph provided by the **getPowerFit** function when the null model has the maximal-method misspecification: 

![Example 23 getPower 6](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex23/ex23power6.png)

The figure below shows the graph provided by the **getPowerFit** function when the null model has the specified range method of misspecification: 

![Example 23 getPower 7](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex23/ex23power7.png)

We can use **summaryPopulation**, **summaryMisspec**, and **summaryFit** to extract the information about real parameter, misspecified parameter, and fit indices:

    summaryPopulation(simOut4)
    summaryMisspec(param4)
    summaryFit(param4)

We can also use **plotMisfit** function to investigate the relationship between the value of misspecification (e.g., cross loadings) with the population fit index:

    plotMisfit(simOut4, misParam = "1.f1=~x9")

The first argument is the parameter result object. The second argument is the target misspecified parameter.

The figure below shows the graph provided by the **plotMisfit** function:

![Example 23 plot misfit](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex23/ex23plotMisfit1.png)

[Here](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version03/ex23/ex23.R) is the summary of the whole script in this example.

# Function Review

* **summaryPopulation** Summarize real parameters
* **summaryMisspec** Summarize misspecified parameters
* **plotMisfit** Plot the misspecified parameters against the population fit indices
