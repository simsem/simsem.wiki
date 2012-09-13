This example will show how to specify matrix and vector objects to represent a multiple-group model. We will illustrate the code in the factorial-invariance context of six indicators with a sequence of four models: (a) noninvariance, (b) configural invariance, (c) weak invariance, and (d) strong invariance. In the noninvariance model, factor structure between two groups are different (one vs. two factors). In the configural invariance, factor loading structure across groups are the same such that the first three factors are loaded on Factor 1 and the last three factors are loaded on Factor 2. The factor loading values across groups are not necessarily equal. In the weak invariance model, the factor loadings values are equal across groups. Factor variances are allowed to vary across groups--Factor variances in only one group are fixed and the constraints on factor loadings are used for scale identification in the other group. Finally, in the strong invariance model, measurement intercepts are constrained to be equal across groups. The factor means are allowed to vary across groups--Factor means in only one group are fixed and the constraints on intercepts are used for scale identification in the other group. Note that this invariance testing is based on fixed-factor method of scale identification.

# Factorial Noninvariance 

![Example 6 model A](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex6/ex6modelA.png)

## Syntax 

    loading1.a <- matrix(NA, 6, 1)
    LY1.a <- bind(loading1.a, 0.7)
    loading2.a <- matrix(0, 6, 2)
    loading2.a[1:3, 1] <- NA
    loading2.a[4:6, 2] <- NA
    LY2.a <- bind(loading2.a, 0.7)
    
    RPS1.a <- binds(as.matrix(1))
    
    latentcor2.a <- matrix(NA, 2, 2)
    diag(latentcor2.a) <- 1
    RPS2.a <- binds(latentcor2.a, 0.5)
    
    RTE.a <- binds(diag(6))
    
    VTE.a <- bind(rep(NA, 6), 0.51)
    
    noninvariance <- model(LY = list(LY1.a, LY2.a), RPS = list(RPS1.a, RPS2.a), RTE = list(RTE.a, RTE.a), VTE=list(VTE.a, VTE.a), ngroups=2, modelType = "CFA")


    dat.a <- generate(noninvariance, 200)
    out.a <- analyze(noninvariance, dat)


    Output.a <- sim(1000, noninvariance, n=200) # Need to be fixed
    getCutoff(Output.a, 0.05)
    plotCutoff(Output.a, 0.05)
    summary(Output.a)

The figures below shows the graph provided by the **summary** function:

![Example 6 summary A1](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex6/ex6summaryA1.png)

![Example 6 summary A2](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex6/ex6summaryA2.png)

The figure below shows the graph provided by the **plotCutoff** function:

![Example 6 SSD A](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex6/ex6fitA.png)

# Configural Invariance

![Example 6 model B](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex6/ex6modelB.png)

## Syntax 

    loading.b <- matrix(0, 6, 2)
    loading.b[1:3, 1] <- NA
    loading.b[4:6, 2] <- NA
    LY.b <- bind(loading.b, 0.7)
    
    latentcor.b <- matrix(NA, 2, 2)
    diag(latentcor.b) <- 1
    RPS.b <- binds(latentcor.b, 0.5)
    
    RTE.b <- binds(diag(6))
    
    VTE.b <- bind(rep(NA, 6), 0.51)
    
    configural <- model(LY = LY.b, RPS = RPS.b, RTE = RTE.b, VTE=VTE.b, ngroups=2, modelType = "CFA")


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

![Example 6 model C](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex6/ex6modelC.png)

## Syntax 

    loading.c <- matrix(0, 6, 2)
    loading.c[1:3, 1] <- c("load1", "load2", "load3")
    loading.c[4:6, 2] <- c("load4", "load5", "load6")
    LY.c <- bind(loading.c, 0.7)
    
    latentcor.c <- matrix(NA, 2, 2)
    diag(latentcor.c) <- 1
    RPS.c <- binds(latentcor.c, 0.5)
    
    RTE.c <- binds(diag(6))
    
    VTE.c <- bind(rep(NA, 6), 0.51)
    
    VPS1.c <- bind(rep(1, 2))
    VPS2.c <- bind(rep(NA, 2), c(1.1, 1.2))
    
    weak <- model(LY = LY.c, RPS = RPS.c, VPS=list(VPS1.c, VPS2.c), RTE = RTE.c, VTE=VTE.c, ngroups=2, modelType = "CFA")


    Output.c <- sim(1000, weak, n=200)
    getCutoff(Output.c, 0.05)
    plotCutoff(Output.c, 0.05)
    summary(Output.c)

The figures below shows the graph provided by the **summary** function:

![Example 6 summary C1](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex6/ex6summaryC1.png)

![Example 6 summary C2](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex6/ex6summaryC2.png)

The figure below shows the graph provided by the **plotCutoff** function:

![Example 6 SSD C](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex6/ex6fitC.png)

# Strong Invariance

![Example 6 model D](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex6/ex6modelD.png)

## Syntax 

    loading.d <- matrix(0, 6, 2)
    loading.d[1:3, 1] <- paste0("load", 1:3)
    loading.d[4:6, 2] <- paste0("load", 4:6)
    LY.d <- bind(loading.d, 0.7)
    
    latentcor.d <- matrix(NA, 2, 2)
    diag(latentcor.d) <- 1
    RPS.d <- binds(latentcor.d, 0.5)
    
    RTE.d <- binds(diag(6))
    
    VTE.d <- bind(rep(NA, 6), 0.51)

    TY.d <- bind(paste0("int", 1:6), 0)
    
    VPS1.d <- bind(rep(1, 2))
    VPS2.d <- bind(rep(NA, 2), c(1.1, 1.2))
    
    AL1.d <- bind(rep(0, 2))
    AL2.d <- bind(rep(NA, 2), c(-0.5, 0.2))
    
    strong <- model(LY = LY.d, RPS = RPS.d, VPS=list(VPS1.d, VPS2.d), RTE = RTE.d, VTE=VTE.d, TY=TY.d, AL=list(AL1.d, AL2.d), ngroups=2, modelType = "CFA")


    Output.d <- sim(1000, strong, n=200)
    getCutoff(Output.d, 0.05)
    plotCutoff(Output.d, 0.05)
    summary(Output.d)

The figures below shows the graph provided by the **summary** function:

![Example 6 summary D1](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex6/ex6summaryD1.png)

![Example 6 summary D2](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex6/ex6summaryD2.png)

The figure below shows the graph provided by the **plotCutoff** function:

![Example 6 SSD D](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex6/ex6fitD.png)
