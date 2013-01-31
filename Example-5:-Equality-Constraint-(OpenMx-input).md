# Model Description

This example will show how to specify a full SEM model with equality constraints. As the target model, two exogenous factors predict one endogenous factor. The effect from the first factor is 0.6. The effect from the second factor is 0.3. The endogenous factor has two indicators. The factor loadings of the endogenous factor are constrained to equality in the analysis model (labelled as _con1_). The endogenous factor loadings are 0.6. The endogenous factor's error variance is 0.64. 

![Example 5 Model](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version05/ex5/ex5model.png)

# Syntax

As previous examples, RAM matrices can be specified using A, S, F, and M. The A matrix can be specified: 

    Avalues <- matrix(0, 11, 11)
    Avalues[1:3, 9] <- 0.7 # Factor loadings from Factor 1 to y1, y2, and y3
    Avalues[4:6, 10] <- 0.7 # Factor loadings from Factor 2 to y4, y5, and y6
    Avalues[7:8, 11] <- 0.6 # Factor loadings from Factor 3 to y7 and y8
    Avalues[11, 9] <- 0.6 # Regression coefficient of Factor 3 on Factor 1
    Avalues[11, 10] <- 0.3 # Regression coefficient of Factor 3 on Factor 2
    Afree <- matrix(FALSE, 11, 11)
    Afree[1:3, 9] <- TRUE
    Afree[4:6, 10] <- TRUE
    Afree[7:8, 11] <- TRUE
    Afree[11, 9] <- TRUE
    Afree[11, 10] <- TRUE
    Alabels <- matrix(NA, 11, 11)
    Alabels[7:8, 11] <- "con1" # Common labels from Factor 3 to y7 and y8
    A <- mxMatrix(type="Full", nrow=11, ncol=11, values=Avalues, free=Afree, labels=Alabels, 
        byrow=TRUE, name="A")

Note that the labels are needed for equality constraints in data analysis. The S matrix can be specified:

    Svalues <- diag(c(rep(0.51, 6), rep(0.64, 2), rep(1, 3)))
    Svalues[9, 10] <- Svalues[10, 9] <- 0.5 # Covariance between Factor 1 and Factor 2
    Sfree <- matrix(FALSE, 11, 11)
    diag(Sfree)[1:8] <- TRUE
    Sfree[9, 10] <- Sfree[10, 9] <- TRUE
    S <- mxMatrix(type="Symm", nrow=11, ncol=11, values=Svalues, free=Sfree, byrow=TRUE, name="S")

The F matrix can be specified:

    Fvalues <- cbind(diag(8), matrix(0, 8, 3))
    F <- mxMatrix(type="Full", nrow=8, ncol=11, free=FALSE, values=Fvalues, byrow=TRUE, name="F")

The M matrix can be specified:

    Mvalues <- rep(0, 11)
    Mfree <- c(rep(TRUE, 8), rep(FALSE, 3))
    M <- mxMatrix(type="Full", nrow=1, ncol=11, values=Mvalues, free=Mfree, name="M")

The OpenMx model can be specified:

    popModel <- mxModel("Latent Regression Model",
        type="RAM",
        A, S, F, M,
        mxRAMObjective("A","S","F","M", dimnames=c(paste0("y", 1:8), "f1", "f2", "f3"))
    )

A Monte Carlo simulation can be implemented:

    Output <- sim(1000, popModel, n=200)
    getCutoff(Output, 0.05)
    plotCutoff(Output, 0.05)
    summary(Output)

The figure below shows the graph provided by the **plotCutoff** function:

![Example 5 SSD](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Version05mx/ex5/ex5fit.png)

Note that the AIC and BIC are provided only because the `mxFit` argument was not specified. To get more information for practical fit indices, the `mxFit` argument should be specified as TRUE:

    Output <- sim(1000, popModel, n=200, mxFit=TRUE)

[Here](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version05mx/ex5/ex5.R) is the summary of the whole script in this example.
