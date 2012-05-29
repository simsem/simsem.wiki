# Model Description

This example will show how to make the simulation study such that the sample size is not equal across replications. That is, the sample size is increasing from 50 to 1000 by 1. Then, we will find the sample size value that the power of a given parameter is equal to .8 and the fit indices cutoff of the estimated sample size value. Let’s go back to the confirmatory factor analysis (CFA) model with two factors and three indicators each. Factor loadings are .7. Error variances are s to make the indicator variances equal to 1. The factor correlation is .5. We will find the sample size that provides the power of 0.8 in detecting the factor correlation.

![Example 17 Model](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex17/ex17model.png)

The figure below shows the graph provided by the **plotCutoff** function:

![Example 17 SSD](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex17/ex17fit.png)

[Here](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/ex17/ex17.R) is the summary of the whole script in this example.
