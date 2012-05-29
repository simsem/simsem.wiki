# Model Description

This example changes the analysis model to a path analysis model. This is another example of adding trivial model misspecification. In this example, the population model also has random parameters (parameters with population values that vary across replications). 

The hypothesized model is a full mediation model (all black paths). Users might be not sure about the exact population values of the parameters in the model. Therefore, they specify parameters in ranges to represent this uncertainty. The effects from Y1 to Y3 and Y2 to Y3 range from 0.3 to 0.5 in a uniform distribution. The effect from Y3 to Y4 ranges from 0.5 to 0.7. The correlation between two exogenous variables ranges in a normal distribution with the mean of 0.3 and the standard deviation of 0.1. To keep all parameters in a standardized scale, all error variances are computed such that their indicator variances equal 1. 

In the population model, the mediator does not explain all effects from the independent variables to the dependent variable. The trivial misspecification in this model is the potential direct effects from Y1 and Y2 to Y4. These effects are specified in a uniform distribution with the lower and upper bounds of -0.1 and 0.1.

![Example 4 Model](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex4/ex4model.png)

# Syntax

The figure below shows the graph provided by the **plotCutoff** function:

![Example 4 SSD](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/ex4/ex4fit.png)

[Here](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/ex4/ex4.R) is the summary of the whole script in this example.
