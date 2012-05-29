# Model Description

This example demonstrates how to analyze data with this package using multiple imputation and how to use a Monte Carlo approach for model evaluation. The **PoliticalDemocracy** dataset from Bollen (1989; data are available in the _lavaan_ package) will be used. The analysis model is a mediation model among three factors. The fixed factor method of scale identification is used. The resulting standardized parameter estimates are used for data generation. Then, cross-loadings with uniform distribution from -0.2 to 0.2 are added to the parameter estimates to generate trivial model misspecification. Then, the generated data (from both real parameters and trivial misspecification) is be analyzed and provide the distribution of fit indices.

![Example 14 Model](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex14/ex14model.png)

The figure below shows the graph provided by the **plotCutoff** function:

![Example 14 SSD](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex14/ex14fit.png)

[Here](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/ex14/ex14.R) is the summary of the whole script in this example.
