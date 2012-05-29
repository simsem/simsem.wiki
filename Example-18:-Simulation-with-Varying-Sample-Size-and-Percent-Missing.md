# Model Description

This example will show how to make the simulation study such that both sample size and percent completely missing at random are not equal across replications. That is, the sample size is increasing from 50 to 500 by 5 and the percent completely missing at random could be 0, 0.1, 0.2, 0.3, or 0.4. Then, we will find the combination of sample size and percent completely missing at random values that the power of a given parameter is equal to .8 and the fit indices cutoff of the estimated sample size value. The model in this example is the conditional growth curve model. That is, the model is the growth curve model from Example 3. The intercept and the slope factors are predicted by a grouping variable. The grouping variable has two conditions with equal probability (the average and the variance of the binary variable are 0.5 and 0.25). The effects of the grouping variables onto the intercept and slope are 0.5 and 0.1. We will find the power in detecting these two effects.

![Example 18 Model](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex18/ex18model.png)

The figure below shows the graph provided by the **plotCutoff** function:

![Example 18 SSD](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex18/ex18fit.png)

[Here](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/ex18/ex18.R) is the summary of the whole script in this example.
