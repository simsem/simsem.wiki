# Model Description

All previous examples have shown how to find a cutoff in order to discriminate between trivial misspecification and severe misspecification using simulated sampling distributions. This example shows how to build two models: a correct population model in which users do not wish to reject the null hypothesis of good model fit and an incorrect population in which users wish to reject the null hypothesis of good model fit. A cutoff is created from a correct population with a trivial model misspecification, and the data is created from the other population that users wish to reject. Finally, we will determine the proportion of replications simulated from a model with serious misspecification rejected by the cutoffs (i.e., statistical power).

In this example, the correct population is the one-factor model with six indicators. All factor loadings are 0.7. All error variances are calculated so that all indicator variances are 1. The trivial misspecification of the correct model includes all possible small error correlations. The other population model is a two-factor model with three indicators each. The factor correlation of the other model ranges from 0.7 to 0.8 in a uniform distribution. We assume that the two factors are not correlated enough to be considered as one factor, thus the model is misspecified and we wish to reject the null hypothesis of good model fit . Thus, we hope that a high proportion of the replications from the two-factor model are rejected (high power). 

![Example 10 Model](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex10/ex10model.png)

# Syntax

The correct population model with trivial misspecification is specified as:

    loading.null <- matrix(0, 6, 1)
    loading.null[1:6, 1] <- NA
    LY.NULL <- bind(loading.null, 0.7)
    RPS.NULL <- binds(diag(1))
    RTE <- binds(diag(6), misspec=matrix("rnorm(1,0,0.1)", 6, 6))
    
    CFA.NULL <- model(LY = LY.NULL, RPS = RPS.NULL, RTE = RTE, modelType="CFA")
    
The result object from the correct population model is specified:

    Output.NULL <- sim(1000, n=500, CFA.NULL)
	
From here, we can find cutoffs or plot cutoffs of the correct population model:

    plotCutoff(Output.NULL, 0.05)

The figure below shows the graph provided by the **plotCutoff** function:

![Example 10 Null SSD](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex10/ex10fit.png)

Then we create the other (misspecified) model:

    loading.alt <- matrix(0, 6, 2)
    loading.alt[1:3, 1] <- NA
    loading.alt[4:6, 2] <- NA
    loading.alt.mis <- matrix("runif(1,-.2,.2)", 6, 2)
    loading.alt.mis[is.na(loading.alt)] <- 0
    LY.ALT <- bind(loading.alt, 0.7, misspec=loading.alt.mis)
    
    latent.cor.alt <- matrix(NA, 2, 2)
    diag(latent.cor.alt) <- 1
    RPS.ALT <- binds(latent.cor.alt, "runif(1,0.7,0.9)")
    
    CFA.ALT <- model(LY = LY.ALT, RPS = RPS.ALT, RTE = RTE, modelType="CFA")

The result object from the other model is created:

    Output.ALT <- sim(1000, n=500, model=CFA.NULL, generate=CFA.ALT)

Note that the same model object is used and we wish that the result of the analysis will provide a bad fit index. We expect the fit indices obtained from the data from the misspecified model indicate worse fit than the fit indices from the correct model with trivial misspecification. Then, as previous examples, we can find the fit indices cutoffs from the correct model:

    cutoff <- getCutoff(Output.NULL, alpha=0.05)

Now, we save the cutoff in order to find power.

We can find the proportion of samples from the other model that was rejected by the cutoffs by the **getPowerFit** function as

    getPowerFit(Output.ALT, cutoff=cutoff)

The first argument is the result object based on the alternative model or the model we wish to reject. The second argument, **cutoff**, is the cutoffs saved from the correct model.

The cutoffs can be plot on a figure of overlapping histograms from the samples from both populations by the **plotPowerFit** function as

    plotPowerFit(Output.ALT, Output.NULL, alpha=0.05)

The figure below shows the graph provided by the **plotPower** function:

![Example 10 Power](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex10/ex10power1.png)

The first argument is the alternative model or the model we wish to reject. The second argument is the null model or the correct model. The third argument is the alpha level. We may set a priori cutoffs, such as RMSEA < .05, CFI > .95, TLI > .95, and SRMR < .06, and use these cutoffs to find the power:

    cutoff2 <- c(RMSEA = 0.05, CFI = 0.95, TLI = 0.95, SRMR = 0.06)
    getPowerFit(Output.ALT, cutoff=cutoff2)
    plotPowerFit(Output.ALT, cutoff=cutoff2)

The figure below shows the graph provided by the **plotPower** function with **cutoff2**:

![Example 10 Power Cutoff2](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex10/ex10power2.png)

The **plotPowerFit** function will plot all fit indices. If you wish to plot only some of fit indices, you can use a **usedFit** argument:

    plotPowerFit(Output.ALT, cutoff=cutoff2, usedFit=c("RMSEA", "CFI"))

The figure below shows the graph provided by the **plotPower** function with specifying **usedFit**:

![Example 10 Power Cutoff2 usedFit](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version03/ex10/ex10power2usedFit.png)

[Here](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version03/ex10/ex10.R) is the summary of the whole script in this example.

# Function Review

* **getPowerFit** Get the power given cutoffs
* **plotPowerFit** Visualize the power of rejection in sampling distribution
