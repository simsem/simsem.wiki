# Contents

## Introduction

simsem provides three methods for running a simulation. First, simsem provides a model specification framework by matrices. The framework is designed to have additional features that current SEM packages do not have (e.g., random parameters, sophisticated model misspecification, nonnormal factor distribution, and fixed covariate data). Second, simsem can take lavaan syntax in data generation and data analysis in running a simulation. This approach is easier for those who are familiar with lavaan. Third, simsem can use the OpenMx model to generate data based on starting values. Here are the advantages and disadvantages of all approaches:

### The advantages of simsem matrix style

* Generate data based on standardized parameters
* Data generation with random parameters
* Data generation with model misspecification
* Control the order of 1) finding unspecified parameters (e.g., find residual variances when total variances are specified), 2) imposing equality/nonlinear constraints, and 3) imposing model misspecification
* Sequential method for data generation (generate data at the factor level and use them to create indicator data)
* Nonnormal factor distribution and nonnormal error distribution
* Create data based on exogenous covariates
* Bollen-Stine bootstrap
* Slightly faster

### The advantages of the lavaan syntax style

* Generate data based on standardized parameters (see version 0.5-13 for the full support)
* Syntax-based input for both data generation and data analysis
* Create endogenous ordered categorical variables

### The advantages of the OpenMx object

* Create endogenous ordered categorical variables
* Simulate data based on definition variables
* Mixture model

### Common features for all styles

* Parallel processing
* Nonnormal indicator distribution (by copula or Vale and Maurelli's method)
* Impose missing data (MCAR, MAR, or planned missing data)
* Simulation with different samples or percent missing across replications
* Nonlinear constraints and defined parameters
* Generate data from lavaan output
* Multiple imputation
* Modeling auxiliary variables
* Power analysis of the significance of parameter estimates and power analysis in rejecting bad models using absolute model fit, nested model comparison, or nonnested model comparison, accuracy in parameter estimation, coverage rate of confidence intervals.
* Transform generated data and extract additional outputs
* Run a simulation based on a population data set or a list of sample data sets
* Run a simulation until the specified number of convergent replications is obtained
* Users can write a function that returns a vector of parameter estimates, standard errors, fit indices, and convergence status and use the function in analyzing generated data, which will be automatically saved in the simulation result.

User can generate data using one format and analyze data by a different format. See examples for [single group analysis](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version05/exMultipleFormat/singleGroup.R) and [multiple group analysis](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version05/exMultipleFormat/multipleGroup.R).

This vignette is organized in examples. New users are recommended to read (or skim) at the starred examples. The first part is the list of examples using matrix specification. The second part is the list of examples using lavaan syntax. The third part is the list of examples using OpenMx. The last part is the list of examples for simsem version 0.2 (or lower).

## simsem matrix specification (version 0.3 or higher)

* [Example 1: Getting Started*](https://github.com/simsem/simsem/wiki/Example-1:-Getting-Started)
* [Example 2: Covariance Matrix Specification*](https://github.com/simsem/simsem/wiki/Example-2:-Covariance-Matrix-Specification)
* [Example 3: Model Misspecification*](https://github.com/simsem/simsem/wiki/Example-3:-Model-Misspecification)
* [Example 4: Random Parameters*](https://github.com/simsem/simsem/wiki/Example-4:-Random-Parameters)
* [Example 5: Equality Constraint*](https://github.com/simsem/simsem/wiki/Example-5:-Equality-Constraint)
* [Example 6: Multiple Groups](https://github.com/simsem/simsem/wiki/Example-6:-Multiple-Groups)
* [Example 7: Analyzing Real Data and then Run Monte Carlo Simulation](https://github.com/simsem/simsem/wiki/Example-7:-Analyzing-Real-Data-and-then-Run-Monte-Carlo-Simulation)
* [Example 8: Missing Data Handling](https://github.com/simsem/simsem/wiki/Example-8:-Missing-Data-Handling)
* [Example 9: Planned Missing Design](https://github.com/simsem/simsem/wiki/Example-9:-Planned-Missing-Design)
* [Example 10: Missing at Random and Auxiliary Variable](https://github.com/simsem/simsem/wiki/Example-10:-Missing-at-Random-and-Auxiliary-Variable)
* [Example 11: Power Analysis in Model Evaluation](https://github.com/simsem/simsem/wiki/Example-11:-Power-Analysis-in-Model-Evaluation)
* [Example 12: Nonnormal Distribution](https://github.com/simsem/simsem/wiki/Example-12:-Nonnormal-Distribution)
* [Example 13: Nonnormal Factor Distribution](https://github.com/simsem/simsem/wiki/Example-13:-Nonnormal-Factor-Distribution)
* [Example 14: Single Indicator](https://github.com/simsem/simsem/wiki/Example-14:-Single-Indicator)
* [Example 15: Analyzing Real Data with Multiple Imputation](https://github.com/simsem/simsem/wiki/Example-15:-Analyzing-Real-Data-with-Multiple-Imputation)
* [Example 16: Modeling an Endogenous Covariate](https://github.com/simsem/simsem/wiki/Example-16:-Modeling-an-Endogenous-Covariate)
* [Example 17: Select a Set of Variables for Analysis](https://github.com/simsem/simsem/wiki/Example-17:-Select-a-set-of-variables-for-analysis)
* [Example 18: Simulation with Varying Sample Size](https://github.com/simsem/simsem/wiki/Example-18:-Simulation-with-Varying-Sample-Size)
* [Example 19: Simulation with Varying Sample Size and Percent Missing](https://github.com/simsem/simsem/wiki/Example-19:-Simulation-with-Varying-Sample-Size-and-Percent-Missing)
* [Example 20: Simulation with Varying Sample Size and Parameters](https://github.com/simsem/simsem/wiki/Example-20:-Simulation-with-Varying-Sample-Size-and-Parameters)
* [Example 21: Power of Rejecting Misspecified Models with Varying Sample Size](https://github.com/simsem/simsem/wiki/Example-21:-Power-of-Rejecting-Misspecified-Models-with-Varying-Sample-Size)
* [Example 22: Power of Rejecting Misspecified Models with Varying Sample Size and Percent Missing](https://github.com/simsem/simsem/wiki/Example-22:-Power-of-Rejecting-Misspecified-Models-with-Varying-Sample-Size-and-Percent-Missing)
* [Example 23: Specifying Trivial Misspecification](https://github.com/simsem/simsem/wiki/Example-23:-Specifying-Trivial-Misspecification)
* [Example 24: Nested Model Comparison](https://github.com/simsem/simsem/wiki/Example-24:-Nested-Model-Comparison)
* [Example 25: Nested Model Comparison with Varying Sample Size](https://github.com/simsem/simsem/wiki/Example-25:-Nested-Model-Comparison-with-Varying-Sample-Size)
* [Example 26: Nested Model Comparison with Varying Sample Size and Percent Missing](https://github.com/simsem/simsem/wiki/Example-26:-Nested-Model-Comparison-with-Varying-Sample-Size-and-Percent-Missing)
* [Example 27: Analyzing Real Data for Nested Model Comparison](https://github.com/simsem/simsem/tree/master/SupportingDocs/Examples/Version03/ex27/ex27.R)
* [Example 28: Nonnested Model Comparison](https://github.com/simsem/simsem/tree/master/SupportingDocs/Examples/Version03/ex28/ex28.R)
* [Example XX: Modeling an Exogenous Covariate](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version05/exMultipleFormat/covData.R)
* [Example XX: Simulating Moderated Mediation with Exogenous Covariates](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version05/exMultipleFormat/moderatedMediation.R)
* [Example XX: Helpful Methods for Examining Simulation Result](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version05/exMultipleFormat/simResultMethods.R)
* [Example XX: Latent Variable Scores](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version05/exMultipleFormat/latentScores.R)
* [Example XX: Confidence Interval Width](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version05/exMultipleFormat/ciWidth.R)
* [Example XX: Higher-order Factor Models](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version05/exMultipleFormat/higherOrderSimsem.R)
* [Accessing Help Files](https://github.com/simsem/simsem/wiki/Accessing-Help-Files)

## lavaan syntax specification (version 0.5 or higher)

(The number listed follows the order of examples in the simsem matrix specification)

* [Example 2: Getting Started*](https://github.com/simsem/simsem/wiki/Example-2:-Getting-Started-%28lavaan-input%29)
* [Example 5: Equality Constraint*](https://github.com/simsem/simsem/wiki/Example-5:-Equality-Constraint-%28lavaan-input%29)
* [Example 6: Multiple Groups](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version05/ex6/ex6.R)
* [Example 7: Analyzing Real Data and then Run Monte Carlo Simulation](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version05/ex7/ex7.R)
* [Example 8 Missing Data Handling](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version05/ex8/ex8.R)
* [Example 9 Planned Missing Design](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version05/ex9/ex9.R)
* [Example 10: Missing at Random and Auxiliary Variable](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version05/ex10/ex10.R)
* [Example 11: Power Analysis in Model Evaluation](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version05/ex11/ex11.R)
* [Example 12: Nonnormal Distribution](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version05/ex12/ex12.R)
* [Example 14: Single Indicator](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version05/ex14/ex14.R)
* [Example 15: Analyzing Real Data with Multiple Imputation](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version05/ex15/ex15.R)
* [Example 16: Modeling an Endogenous Covariate](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version05/ex16/ex16.R)
* [Example 17: Select a Set of Variables for Analysis](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version05/ex17/ex17.R)
* [Example 18: Simulation with Varying Sample Size](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version05/ex18/ex18.R)
* [Example 19: Simulation with Varying Sample Size and Percent Missing](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version05/ex19/ex19.R)
* [Example 21: Power of Rejecting Misspecified Models with Varying Sample Size](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version05/ex21/ex21.R)
* [Example 22: Power of Rejecting Misspecified Models with Varying Sample Size and Percent Missing](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version05/ex22/ex22.R)
* [Example 24: Nested Model Comparison](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version05/ex24/ex24.R)
* [Example 25: Nested Model Comparison with Varying Sample Size](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version05/ex25/ex25.R)
* [Example 26: Nested Model Comparison with Varying Sample Size and Percent Missing](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version05/ex26/ex26.R)
* [Example 27: Analyzing Real Data for Nested Model Comparison](https://github.com/simsem/simsem/tree/master/SupportingDocs/Examples/Version05/ex27/ex27.R)
* [Example 28: Nonnested Model Comparison](https://github.com/simsem/simsem/tree/master/SupportingDocs/Examples/Version05/ex28/ex28.R)
* [Example XX: Ordered Categorical Indicators](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version05/exMultipleFormat/ordered.R)
* [Example XX: Bootstrap Confidence Interval](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version05/exMultipleFormat/bootci.R)
* [Example XX: Higher-order Factor Models](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version05/exMultipleFormat/higherOrderLavaan.R)
* [Accessing Help Files](https://github.com/simsem/simsem/wiki/Accessing-Help-Files)

## OpenMx model specification (version 0.5 or higher)

(The number listed follows the order of examples in the simsem matrix specification)

* [Example 2: Getting Started*](https://github.com/simsem/simsem/wiki/Example-2:-Getting-Started-%28OpenMx-input%29)
* [Example 5: Equality Constraint*](https://github.com/simsem/simsem/wiki/Example-5:-Equality-Constraint-%28OpenMx-input%29)
* [Example 6: Multiple Groups](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version05mx/ex6/ex6.R)
* [Example 7: Analyzing Real Data and then Run Monte Carlo Simulation](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version05mx/ex7/ex7.R)
* [Example 8 Missing Data Handling](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version05mx/ex8/ex8.R)
* [Example 9 Planned Missing Design](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version05mx/ex9/ex9.R)
* [Example 10: Missing at Random and Auxiliary Variable](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version05mx/ex10/ex10.R)
* [Example 11: Power Analysis in Model Evaluation](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version05mx/ex11/ex11.R)
* [Example 12: Nonnormal Distribution](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version05mx/ex12/ex12.R)
* [Example 14: Single Indicator](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version05mx/ex14/ex14.R)
* [Example 15: Analyzing Real Data with Multiple Imputation](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version05mx/ex15/ex15.R)
* [Example 16: Modeling an Endogenous Covariate](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version05mx/ex16/ex16.R)
* [Example 17: Select a Set of Variables for Analysis](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version05mx/ex17/ex17.R)
* [Example 18: Simulation with Varying Sample Size](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version05mx/ex18/ex18.R)
* [Example 19: Simulation with Varying Sample Size and Percent Missing](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examplesmx/Version05/ex19/ex19.R)
* [Example 21: Power of Rejecting Misspecified Models with Varying Sample Size](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version05mx/ex21/ex21.R)
* [Example 22: Power of Rejecting Misspecified Models with Varying Sample Size and Percent Missing](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version05mx/ex22/ex22.R)
* [Example 24: Nested Model Comparison](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version05mx/ex24/ex24.R)
* [Example 25: Nested Model Comparison with Varying Sample Size](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version05mx/ex25/ex25.R)
* [Example 26: Nested Model Comparison with Varying Sample Size and Percent Missing](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version05mx/ex26/ex26.R)
* [Example 27: Analyzing Real Data for Nested Model Comparison](https://github.com/simsem/simsem/tree/master/SupportingDocs/Examples/Version05mx/ex27/ex27.R)
* [Example 28: Nonnested Model Comparison](https://github.com/simsem/simsem/tree/master/SupportingDocs/Examples/Version05mx/ex28/ex28.R)
* [Example XX: Ordered Categorical Indicators](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version05mx/exMisc/orderedMx.R)
* [Example XX: Definition Variables](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version05mx/exMisc/definitionVarMx.R)
* [Example XX: Growth Mixture Model](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version05mx/exMisc/mixtureMx.R)
* [Example XX: Profile-Likelihood Confidence Interval](https://github.com/simsem/simsem/blob/master/SupportingDocs/Examples/Version05mx/exMisc/mxci.R)
* [Running a Simulation with simsem for Almost All OpenMx Demo Examples](https://github.com/simsem/simsem/tree/master/SupportingDocs/Examples/Version05mx/exDemo)
* [Accessing Help Files](https://github.com/simsem/simsem/wiki/Accessing-Help-Files)

## simsemClassic or simsem version 0.2-*

* [Example 1: Getting Started](https://github.com/simsem/simsem/wiki/Example-1:-Getting-Started-%28Version-0.2%29)
* [Example 2: Covariance Matrix Specification](https://github.com/simsem/simsem/wiki/Example-2:-Covariance-Matrix-Specification-%28Version-0.2%29)
* [Example 3: Model Misspecification](https://github.com/simsem/simsem/wiki/Example-3:-Model-Misspecification-%28Version-0.2%29)
* [Example 4: Random Parameters](https://github.com/simsem/simsem/wiki/Example-4:-Random-Parameters-%28Version-0.2%29)
* [Example 5: Equality Constraint](https://github.com/simsem/simsem/wiki/Example-5:-Equality-Constraint-%28Version-0.2%29)
* [Example 6: Power Analysis in Model Evaluation](https://github.com/simsem/simsem/wiki/Example-6:-Power-Analysis-in-Model-Evaluation-%28Version-0.2%29)
* [Example 7: Missing Data Handling](https://github.com/simsem/simsem/wiki/Example-7:-Missing-Data-Handling-%28Version-0.2%29)
* [Example 8: Planned Missing Design](https://github.com/simsem/simsem/wiki/Example-8:-Planned-Missing-Design-%28Version-0.2%29)
* [Example 9: Nonnormal Distribution](https://github.com/simsem/simsem/wiki/Example-9:-Nonnormal-Distribution-%28Version-0.2%29)
* [Example 10: Nonnormal Factor Distribution](https://github.com/simsem/simsem/wiki/Example-10:-Nonnormal-Factor-Distribution-%28Version-0.2%29)
* [Example 11: Single Indicator](https://github.com/simsem/simsem/wiki/Example-11:-Single-Indicator-%28Version-0.2%29)
* [Example 12: Missing at Random and Auxiliary Variable](https://github.com/simsem/simsem/wiki/Example-12:-Missing-at-Random-and-Auxiliary-Variable-%28Version-0.2%29)
* [Example 13: Analyzing Real Data and Monte Carlo Approach for Model Fit Evaluation](https://github.com/simsem/simsem/wiki/Example-13:-Analyzing-Real-Data-and-Monte-Carlo-Approach-for-Model-Fit-Evaluation-%28Version-0.2%29)
* [Example 14: Analyzing Real Data with Multiple Imputation](https://github.com/simsem/simsem/wiki/Example-14:-Analyzing-Real-Data-with-Multiple-Imputation-%28Version-0.2%29)
* [Example 15: Modeling a Covariate](https://github.com/simsem/simsem/wiki/Example-15:-Modeling-a-Covariate-%28Version-0.2%29)
* [Example 16: Select a Set of Variables for Analysis](https://github.com/simsem/simsem/wiki/Example-16:-Select-a-set-of-variables-for-analysis-%28Version-0.2%29)
* [Example 17: Simulation with Varying Sample Size](https://github.com/simsem/simsem/wiki/Example-17:-Simulation-with-Varying-Sample-Size-%28Version-0.2%29)
* [Example 18: Simulation with Varying Sample Size and Percent Missing](https://github.com/simsem/simsem/wiki/Example-18:-Simulation-with-Varying-Sample-Size-and-Percent-Missing-%28Version-0.2%29)
* [Example 19: Simulation with Varying Sample Size and Parameters](https://github.com/simsem/simsem/wiki/Example-19:-Simulation-with-Varying-Sample-Size-and-Parameters-%28Version-0.2%29)
* [Example 20: Power of Rejecting Misspecified Models with Varying Sample Size](https://github.com/simsem/simsem/wiki/Example-20:-Power-of-Rejecting-Misspecified-Models-with-Varying-Sample-Size-%28Version-0.2%29)
* [Example 21: Power of Rejecting Misspecified Models with Varying Sample Size and Percent Missing](https://github.com/simsem/simsem/wiki/Example-21:-Power-of-Rejecting-Misspecified-Models-with-Varying-Sample-Size-and-Percent-Missing-%28Version-0.2%29)
* [Example 22: Specifying Trivial Misspecification](https://github.com/simsem/simsem/wiki/Example-22:-Specifying-Trivial-Misspecification-%28Version-0.2%29)
* [Example 23: Nested Model Comparison](https://github.com/simsem/simsem/wiki/Example-23:-Nested-Model-Comparison-%28Version-0.2%29)
* [Example 24: Nested Model Comparison with Varying Sample Size](https://github.com/simsem/simsem/wiki/Example-24:-Nested-Model-Comparison-with-Varying-Sample-Size-%28Version-0.2%29)
* [Example 25: Nested Model Comparison with Varying Sample Size and Percent Missing](https://github.com/simsem/simsem/wiki/Example-25:-Nested-Model-Comparison-with-Varying-Sample-Size-and-Percent-Missing-%28Version-0.2%29)
* [Summary of Model Specification](https://github.com/simsem/simsem/wiki/Summary-of-Model-Specification)
* [Accessing Help Files](https://github.com/simsem/simsem/wiki/Accessing-Help-Files)
* [Distribution Objects](https://github.com/simsem/simsem/wiki/Distribution-Objects)
* [Public Classes and Functions](https://github.com/simsem/simsem/wiki/Public-Classes-and-Functions)
* [Symbols of Vectors and Matrices](https://github.com/simsem/simsem/wiki/Symbols-of-Vectors-and-Matrices)
* [Fit Indices Details](https://github.com/simsem/simsem/raw/master/SupportingDocs/Examples/Fit%20Indices%20Details.pdf)

