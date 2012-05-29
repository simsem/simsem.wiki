# Model Description

This example will show how to make the simulation study when the sample size is not equal across replications and the model parameters are random. That is, we will find the sample size value that the power of the target parameter is equal to .8 when the target parameter is actually random. This example is a SEM model with two factors. The first factor contains six indicators. The second factor contains four indicators. The target parameter is the regression coefficient from Factor 1 to Factor 2 that is varied from 0 to 0.9 in standardized scale. 

![Example 19 Model](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex19/ex19model.png)

The figure below shows the graph provided by the **plotCutoff** function:

![Example 19 SSD](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex19/ex19fit.png)

[Here](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/ex19/ex19.R) is the summary of the whole script in this example.
