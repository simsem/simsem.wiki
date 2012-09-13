This example will show how to specify matrix and vector objects to represent a multiple-group model. We will illustrate the code in the factorial-invariance context of six indicators with a sequence of four models: (a) noninvariance, (b) configural invariance, (c) weak invariance, and (d) strong invariance. The letters (a, b, c, and d) will used to denote the objects below for each model. In the noninvariance model, factor structure between two groups are different (one vs. two factors). In the configural invariance, factor loading structure across groups are the same such that the first three factors are loaded on Factor 1 and the last three factors are loaded on Factor 2. The factor loading values across groups are not necessarily equal. In the weak invariance model, the factor loadings values are equal across groups. Factor variances are allowed to vary across groups--Factor variances in only one group are fixed and the constraints on factor loadings are used for scale identification in the other group. Finally, in the strong invariance model, measurement intercepts are constrained to be equal across groups. The factor means are allowed to vary across groups--Factor means in only one group are fixed and the constraints on intercepts are used for scale identification in the other group. Note that this invariance testing is based on fixed-factor method of scale identification.

# Factorial Noninvariance 

In this model, the factor structure between groups are different. Group 1 has only one factor whereas Group 2 has two factors. All factor-loading values are 0.7. The factor correlation in Group 2 is 0.5. The measurement error variances are 0.51. Measurement intercepts are 0. The factor means are fixed to 0. The fixed-factor approach of scale identification is used.

**For the factorial noninvariance model only, the simsem 0.3-6 or higher is needed (which is available on KRAN now. There is a bug in the sim function when the factorial noninvariance is run in version 0.3-5.**

![Example 6 model A](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex6/ex6modelA.png)

## Syntax 

In this model, we need matrix and vector objects to represent factor loading, factor variances and covariances, and measurement error variances and covariances. Because two groups have different factor structure, separate matrix objects are needed. Note that all elements in Group 1 and 2 have 1 and 2 tags, respectively.

    loading1.a <- matrix(NA, 6, 1)
    LY1.a <- bind(loading1.a, 0.7)
    
    loading2.a <- matrix(0, 6, 2)
    loading2.a[1:3, 1] <- NA
    loading2.a[4:6, 2] <- NA
    LY2.a <- bind(loading2.a, 0.7)

Factor variances are fixed to 1 as a default. Separate factor correlation objects are needed for two groups:
    
    RPS1.a <- binds(as.matrix(1)) #as.matrix is required to set 1 as a matrix.
    
    latentcor2.a <- matrix(NA, 2, 2)
    diag(latentcor2.a) <- 1
    RPS2.a <- binds(latentcor2.a, 0.5)

Measurement error variances and correlations are the same across groups. Only one measurement error variance object and measurement error correlation object are needed:
    
    RTE.a <- binds(diag(6))
    VTE.a <- bind(rep(NA, 6), 0.51)

Next, all matrix and vector objects are used to build a model template. The **model** function is still used. To account for multiple groups, initially, the _ngroups_ argument should be specified as the number of groups. Then, each model argument will be specified as a list of objects from each group. 
    
    noninvariance <- model(LY = list(LY1.a, LY2.a), RPS = list(RPS1.a, RPS2.a), RTE = list(RTE.a, RTE.a), 
        VTE=list(VTE.a, VTE.a), ngroups=2, modelType = "CFA")

Notice that the **LY**, **RPS**, **RTE**, **VTE** are specified as a list of the object from Group 1 and 2. From here, users may use the **summary** or **draw** functions to investigate the model template. If the objects across two groups are essentially the same (i.e., **RTE** and **VTE** in this example), those objects can be specified directly without a list:

    noninvariance <- model(LY = list(LY1.a, LY2.a), RPS = list(RPS1.a, RPS2.a), RTE = RTE.a, VTE=VTE.a, 
        ngroups=2, modelType = "CFA")

Note that, although **RTE** and **VTE** are specified as the same object, the elements across groups are not equally constrained. To set the equality constraint, the names of parameters are needed. See the examples of weak and strong invariance below. The model template can be used to create data by the **generate** function:

    dat.a <- generate(noninvariance, 200)

The sample size means the sample size within each group. Thus, in this example, the total sample size is 200\*2 = 400. If different sample sizes across group can be specified with a list:

    dat.a <- generate(noninvariance, list(200, 100))

Thus, the `dat.a` object will have 200 subjects in Group 1 and 100 subjects in Group 2. The model template can be used for data analysis by the **analyze** function:

    out.a <- analyze(noninvariance, dat.a)

Finally, the Monte Carlo simulation can be run by the **sim** function:

    Output.a <- sim(1000, noninvariance, n=200) 
    getCutoff(Output.a, 0.05)
    plotCutoff(Output.a, 0.05)
    summary(Output.a)

The figures below shows the graph provided by the **summary** function:

![Example 6 summary A1](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex6/ex6summaryA1.png)

![Example 6 summary A2](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex6/ex6summaryA2.png)

The figure below shows the graph provided by the **plotCutoff** function:

![Example 6 SSD A](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex6/ex6fitA.png)

If users wish to simulate data with different sample size across groups, the sample size value can be specified as a list:

    Output.a2 <- sim(1000, noninvariance, n=list(200, 100)) 

# Configural Invariance

In this model, the factor structure between groups are the same; however, the factor loading values are not equally constrained across groups. All factor-loading values are 0.7. The factor correlations are 0.5. The measurement error variances of both groups are 0.51. The measurement intercepts are 0. The factor means are fixed to 0.

![Example 6 model B](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex6/ex6modelB.png)

## Syntax 

In this model, because the position of free parameters, the values of fixed parameters, and the population values of the free parameters are the same across groups. Only one object of each part of the model template is needed:

    loading.b <- matrix(0, 6, 2)
    loading.b[1:3, 1] <- NA
    loading.b[4:6, 2] <- NA
    LY.b <- bind(loading.b, 0.7)
    
    latentcor.b <- matrix(NA, 2, 2)
    diag(latentcor.b) <- 1
    RPS.b <- binds(latentcor.b, 0.5)
    
    RTE.b <- binds(diag(6))
    
    VTE.b <- bind(rep(NA, 6), 0.51)

The **model** function can be used to make the model template.
    
    configural <- model(LY = LY.b, RPS = RPS.b, RTE = RTE.b, VTE=VTE.b, ngroups=2, modelType = "CFA")

The Monte Carlo simulation can be run by the **sim** function:

    Output.b <- sim(1000, configural, n=200) 
    getCutoff(Output.b, 0.05)
    plotCutoff(Output.b, 0.05)
    summary(Output.b)

The figures below shows the graph provided by the **summary** function:

![Example 6 summary B1](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex6/ex6summaryB1.png)

![Example 6 summary B2](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex6/ex6summaryB2.png)

The figure below shows the graph provided by the **plotCutoff** function:

![Example 6 SSD B](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex6/ex6fitB.png)

# Weak Invariance

In this model, the factor structure between groups are the same and the factor loading values are not equally constrained across groups. The factor variances of Group 1 are fixed to 1. The factor variances of Group 2 are free with the population values of 1.1 and 1.2 for each factor. All factor-loading values are 0.7. The factor correlations are 0.5. The measurement error variances of both groups are 0.51. The measurement intercepts are 0. The factor means are fixed to 0.

![Example 6 model C](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex6/ex6modelC.png)

## Syntax 

In this model, labels are needed for the factor loading matrix in order to equally constrain the parameter estimates across groups:

    loading.c <- matrix(0, 6, 2)
    loading.c[1:3, 1] <- c("load1", "load2", "load3")
    loading.c[4:6, 2] <- c("load4", "load5", "load6")
    LY.c <- bind(loading.c, 0.7)

If the `LY.c` is applied to both groups, the parameter estimates are constrained because the free factor loadings in both groups have the same labels. The factor correlation, measurement error variances, and measurement error correlations can be specified:
    
    latentcor.c <- matrix(NA, 2, 2)
    diag(latentcor.c) <- 1
    RPS.c <- binds(latentcor.c, 0.5)
    
    RTE.c <- binds(diag(6))
    
    VTE.c <- bind(rep(NA, 6), 0.51)

The factor variances of each groups needed to specified differently.
    
    VPS1.c <- bind(rep(1, 2))
    VPS2.c <- bind(rep(NA, 2), c(1.1, 1.2))

The **model** function is used to combine different matrix and vector objects into the same model template. Note that only `VPS` is needed to be specified as a list because two groups have different parameter values.
    
    weak <- model(LY = LY.c, RPS = RPS.c, VPS=list(VPS1.c, VPS2.c), RTE = RTE.c, VTE=VTE.c, ngroups=2, 
        modelType = "CFA")

The Monte Carlo simulation from the weak invariance model can be run:

    Output.c <- sim(1000, weak, n=200)
    getCutoff(Output.c, 0.05)
    plotCutoff(Output.c, 0.05)
    summary(Output.c)

The figures below shows the graph provided by the **summary** function:

![Example 6 summary C1](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex6/ex6summaryC1.png)

![Example 6 summary C2](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex6/ex6summaryC2.png)

Users will notice that the parameter estimates of the factor loadings across groups are equal.

The figure below shows the graph provided by the **plotCutoff** function:

![Example 6 SSD C](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex6/ex6fitC.png)

# Strong Invariance

In this model, the factor loadings, factor variances, and factor correlations are the same as the weak-invariance model. The measurement intercepts are constrained to be equal across groups and have population values of 0. The factor means of the first group are fixed to 0. The factor means of the second group are free and the population values are -0.5 and 0.2 for each factor. The measurement error variances of both groups are 0.51. 

![Example 6 model D](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex6/ex6modelD.png)

## Syntax 

In this model, factor loading, factor correlation, factor variances, measurement error variances, and measurement error correlations specification are the same as the weak-invariance model:

    loading.d <- matrix(0, 6, 2)
    loading.d[1:3, 1] <- paste0("load", 1:3)
    loading.d[4:6, 2] <- paste0("load", 4:6)
    LY.d <- bind(loading.d, 0.7)
    
    latentcor.d <- matrix(NA, 2, 2)
    diag(latentcor.d) <- 1
    RPS.d <- binds(latentcor.d, 0.5)
    
    RTE.d <- binds(diag(6))
    
    VTE.d <- bind(rep(NA, 6), 0.51)

    VPS1.d <- bind(rep(1, 2))
    VPS2.d <- bind(rep(NA, 2), c(1.1, 1.2))

Labels are needed for the measurement intercept vector in order to equally constrain the parameter estimates across groups:

    TY.d <- bind(paste0("int", 1:6), 0)

The factor means of each groups needed to specified differently.
    
    AL1.d <- bind(rep(0, 2))
    AL2.d <- bind(rep(NA, 2), c(-0.5, 0.2))

The **model** function is used to combine different matrix and vector objects into the same model template. Note that `VPS` are `AL` are needed to be specified as a list because two groups have different parameter values.
        
    strong <- model(LY = LY.d, RPS = RPS.d, VPS=list(VPS1.d, VPS2.d), RTE = RTE.d, VTE=VTE.d, TY=TY.d, 
        AL=list(AL1.d, AL2.d), ngroups=2, modelType = "CFA")

A Monte Carlo simulation for the strong-invariance model can be run:

    Output.d <- sim(1000, strong, n=200)
    getCutoff(Output.d, 0.05)
    plotCutoff(Output.d, 0.05)
    summary(Output.d)

The figures below shows the graph provided by the **summary** function:

![Example 6 summary D1](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex6/ex6summaryD1.png)

![Example 6 summary D2](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex6/ex6summaryD2.png)

The figure below shows the graph provided by the **plotCutoff** function:

![Example 6 SSD D](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex6/ex6fitD.png)

[Here](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version03/ex6/ex6.R) is the summary of the whole script in this example.

# Remarks

## Change group-variable labels

The group-variable labels can be specified in the **model** function by using the _groupLab_ arguments:

    noninvariance <- model(LY = list(LY1.a, LY2.a), RPS = list(RPS1.a, RPS2.a), RTE = list(RTE.a, RTE.a), 
        VTE=list(VTE.a, VTE.a), ngroups=2, modelType = "CFA", groupLab="site")
