## simsem v.0.0-7

There are two major updates on this version.

1. The alternative method for data generation is available, which is referred as sequential method. The data will create from exogenous factors first. Then, the data will be passed along the arrows in SEM diagram and adding the generated residuals until we get the observed variables data. 
2. The nonnormal distribution data generation is available. The nonnormal data can be modeled on the indicator distributions directly or on the factor distributions (and error distributions). The package uses Gaussian copula for nonnormal data generation. See the details of Gaussian copula in the provided examples.
