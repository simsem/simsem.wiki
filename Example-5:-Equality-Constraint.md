Model Description
This example will show how to specify a full SEM model with random parameters and a trivial model misspecification. Furthermore, this example will illustrate how to set an equality constraint. The specification of the factors and indicators in the exogenous side is similar to the syntax provided in the Example 1. In this example, we will add trivial cross-loadings as a trivial misspecification. We still need to make sure that the indicator variances are still equal to 1. The two exogenous factors predict one endogenous factor. The effect from the first factor is normally distributed with the mean of 0.6 and the standard deviation of 0.05. The effect from the second factor is uniformly distributed with the lower and the upper bounds of 0.3 and 0.5. The endogenous factor has two indicators. The factor loadings of the endogenous factor are constrained to equality in the analysis model (in order to set the scale of measurement) . The endogenous factor loadings are uniformly distributed with the lower and the upper bounds of 0.6 to 0.8. The endogenous factor's error variance is the value that makes the endogenous factor's overall variance equal to 1. As a result, the regression coefficients and the factor loadings can be interpreted as standardized coefficients. However, fixing overall variances as 1 can be done only in data generation. The analysis model will fix the endogenous factor's error variance to 1 instead (not the overall variance). Therefore, the analysis result will not provide the standardized coefficients. 

We will have two types of trivial misspecification in this model. First, all possible cross loadings are in a uniform distribution from -0.2 to 0.2. Second, all possible error correlations parameters are in a normal distribution with mean of 0 and SD of 0.1.

![Example 5 Model](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex5/ex5model.png)

# Syntax

![Example 5 Constraint Y](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex5/ex5constraintY.png)

![Example 5 Summary Constraint Y](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex5/ex5summaryconstraint.png)

The figure below shows the graph provided by the **plotCutoff** function:

![Example 5 SSD](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex5/ex5fit.png)

[Here](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/ex5/ex5.R) is the summary of the whole script in this example.

# Remark

![Example 5 Constraint X](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex5/ex5constraintX.png)

![Example 5 Summary Constraint X](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex5/ex5summaryconstraintX.png)
