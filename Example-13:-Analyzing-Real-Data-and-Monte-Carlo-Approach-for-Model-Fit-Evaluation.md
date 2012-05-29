# Model Description

This example will show how to analyze data by this package. The aim of this package is not to fit structural equation models from real data. For fitting structural equation models in R we reccomend the _sem_, _lavaan_ and _OpenMx_ packages. This package, rather, will use the result for data analysis as parameters in data generation of a simulation study. This procedure will yield a distribution of fit indices from simulated data, which can compare with the result of the real data. This procedure is called a Monte Carlo approach for model evaluation. 

This example will show how to analyze the Holzinger and Swineford (1939) data that have three factors with three indicators each. The data will be analyzed by confirmatory factor analysis with three factors with three indicators each. The fixed factor method of scale identification is used. The resulting standardized parameter estimates will be used for data generation. Then, cross-loadings with uniform distribution from -0.2 to 0.2 are added to the parameter estimates to generate trivial model misspecification. Then, the generated data (from both real parameters and trivial misspecification) is analyzed and provide the distribution of fit indices.

![Example 13 Model](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex13/ex13model.png)

The figure below shows the graph provided by the **plotCutoff** function:

![Example 13 SSD](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex13/ex13fit.png)

[Here](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/ex13/ex13.R) is the summary of the whole script in this example.
