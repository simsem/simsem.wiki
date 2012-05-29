# Model Description

This example model has three factor each measured over three timepoints (a cross-lagged panel model). The three factors have mediational relationship: Factor 1 causes Factor 2 and then Factor 2 causes Factor 3. The causal regression coefficient ranges from 0.3 to 0.5 and is constant across time. The autoregressive regression paths range from 0.5 to 0.7 and is constant across time. The factor residual variances in the same variables across time are equal. The factor residual variances values of each variable are the values that make the total factor variances in Time 2 equal 1. 

Each factor has three indicators each. Factor loadings range from 0.5 to 0.7. The factor loadings from the same factor and the same indicator are constant across time. Measurement error variance values are set such that the indicator variances will equal 1. The measurement errors from the same indicators are the same across time. The first-order measurement error correlation from the same indicators is 0.2 and the second-order error correlation is 0.04. The relationship is shown in the figure below.

![Example 16 Model 1](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex16/ex16modelgen.png)

Then, the data will be analyzed by two models. First, the simulated data are analyzed by longitudinal mediation model described above. Second, the only data from Time 3 are observed. We analyze it by cross-sectional mediation analysis as the model described below.

![Example 16 Model 2](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex16/ex16modelrun.png)


[Here](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/ex16/ex16.R) is the summary of the whole script in this example.
