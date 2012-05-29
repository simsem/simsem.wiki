# Model Description

This example will show how to create a model with a covariate and analyze the data with or without the covariate. The target model has two factors with three indicators each. The second factor is regressed on the first factor. The parameters are shown in the figure below. The variable Y7 is an indicator-level covariate. The effect of the covariate ranges from 0.3 to 0.5 in standardized metric. The trivial misspecification is also added during the data generation process as shown in the box below.

![Example 15 Model 1](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex15/ex15model.png)

We will analyze the simulated data by 1) excluding the covariate from the analysis, 2) accounting for the covariate as the model described above, 3) accounting for the covariate by orthogonalization, and 4) accounting for the covariate at the factor level, as shown in the figure below.

![Example 15 Model 2](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex12/ex15model2.png)


[Here](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/ex15/ex15.R) is the summary of the whole script in this example.
