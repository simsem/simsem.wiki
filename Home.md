# simsem: SIMulated Structural Equation Modeling

This R package has been developed for facilitating analysts to simulate and analyze data within the structural equation modeling (SEM) framework. This package aims to help analysts to create simulated data from their hypotheses or their analytic results from obtained data. The simulated data can be used for different purposes, such as power analysis, model fit evaluation, and planned missing design. This highlights of the current version is

1. _building simulated sampling distribution for fit indices._ This package will help researchers tailor their fit indices cutoff based on a priori alpha level and a priori definition of trivial model misspecification. In other words, this package will help researchers simulate data based on their actual model with their defined trivial model misspecification. Then, the fit indices from the simulated data can be used to create empirical sampling distribution and find the fit indices cutoff based on the sampling distribution. The actual parameters can be specified manually or obtained from the result of data analysis. If the actual parameters are obtained from the result of data analysis, this approach may be called parametric bootstrap or Monte Carlo approach. The Bollen-Stine bootstrap approach for data generation is also available, as well as creating nonnormal distribution by Gaussian copula. 

2. _Power analysis._ This package will help analysts find power of both parameter estimates and model evaluation. This package can find the power by accounting for missing data. The missing data imposed into the simulated data can be 1) missing completely at random, 2) missing at random, 3) missing not at random, and 4) planned missing data (_n_-form design or two-method design). The longitudinal perspective of missing data (i.e., attrition) can be modeled. The sample size and percent missing can be varied continuously and the power plot given values of sample size or percent missing can be built.

## Announcement

### [June 22, 2012] Latest Update: simsem, Version 0.2-7

This version is only available in KRAN. We have fixed some minor bugs in the program. We also add four new examples about how to specify trivial misspecification (Example 22) and nested model comparison (Example 23, 24, and 25).

### [June 17, 2012] Latest Update: simsem, Version 0.2-6 

This version is only available in KRAN. This version allows users to compare nested or nonnested models using the Monte Carlo approach (see the **pValueNested** and **pValueNonNested** functions), as well as comparing nonnested model based on likelihood-ratio test (see the **likRatioFit** function). The functions to find and plot the fit indices cutoff and power in nonnested model comparison are also available (see the **getCutoffNonNested**, **plotCutoffNonNested**, **getPowerFitNonNested**, and **plotPowerFitNonNested** functions). The varying parameter feature (e.g., continuous sample size) for the nonnested model comparison, however, is not ready yet. We also fixed some minor bugs we found in the program and change the output styles of some functions.  

## Developers
[Sunthud Pornprasertmanit](http://people.ku.edu/~s044p855/)

Patrick Miller

[Alexander Schoemann] (https://sites.google.com/site/alexandermschoemann/home)

Terry Jorgensen

Scott Drotar

## Program
The project is still under development. The package can be installed by copying this line into the R program:

    install.packages("simsem")

If you are interested in the source code, please click the code tab. You may install the testing recently developed version from KRAN (KU R Archive Network) by copying this line into R program:

    install.packages("simsem", repos="http://rweb.quant.ku.edu/kran")

Please report any bugs or give me any suggestions by [email](mailto:psunthud@ku.edu).

## Materials

* [Simsem Vignette and Examples](https://github.com/simsem/simsem/wiki/Vignette)
* [The simsem R documentaion](https://github.com/simsem/simsem/raw/master/simsem.Rcheck/simsem-manual.pdf)

## Presentations

Pornprasertmanit, S., Wu, W., & Little, T. D. (October, 2012). _Taking into account sampling variability of model selection indices: A parametric bootstrap approach._ Proposal submitted for the Tenth Annual Society of Multivariate Experimental Psychology Graduate Student Pre-conference, Vancouver, Canada. [Abstract] (https://github.com/simsem/simsem/raw/master/Conference%20presentations/Nonnested%20model%20comparison%20abstract%20for%20SMEP%20with%20authors%20name.pdf), [Example Code] (https://github.com/simsem/simsem/blob/master/Conference%20presentations/SMEPexample.R).

Pornprasertmanit, S., Wu, W., & Little, T. D. (July, 2012). _Using a parametric bootstrap approach for nested model comparisons in structural equation modeling._ Presentation at the International Meeting of the Psychometric Society, Lincoln, NE. [Presentation] (https://github.com/simsem/simsem/raw/master/Conference%20presentations/IMPS%20nested%20model%20comparison.pdf), [Example Code] (https://github.com/simsem/simsem/blob/master/Conference%20presentations/IMPS%20nested%20model%20comparison%20example.R).

Schoemann, A. M., Pornprasertmanit, S., & Miller, P. (July, 2012). _simsem: SIMulated Structural Equation Modeling in R._ Presentation at the International Meeting of the Psychometric Society, Lincoln, NE. [Presentation] (https://github.com/simsem/simsem/blob/master/Conference%20presentations/IMPS_simsem.pdf?raw=true),  [Example Code] (https://github.com/simsem/simsem/blob/master/Conference%20presentations/IMPS_simsem.R).

Schoemann, A. M., Little, T. D., Rhemtulla, M., & Pornprasertmanit, S. (May, 2012). _From discrete conditions to continuous factors: Rethinking methodological simulations._ Presentation at the Modern Modeling Methods (M3) Conference, Storrs, CT. [Presentation] (https://github.com/simsem/simsem/blob/master/Conference%20presentations/M3.2012.simulation.talk.pdf?raw=true), [Example Code] (https://github.com/simsem/simsem/blob/master/M3.examples.R).

Pornprasertmanit, S., Wu, W., & Little, T. D. (May, 2012). _Monte Carlo Approach to Model Fit Evaluation in Structural Equation Modeling: How to Specify Trivial Misspecification._ Presentation given at the American Psychological Society Annual Convention, Chicago, IL. [Presentation] (http://dl.dropbox.com/u/51983777/Publication/APS%20Paper%20final.pdf"), [Example Code](https://github.com/simsem/simsem/blob/master/Conference%20presentations/APS%20misfit%20example.R).

Schoemann, A. M., & Pornprasertmanit, S. (February, 2012). _simsem: An R package for the future generation of SEM._ Presentation given at the first CRMDA workgroup symposium series in the Center of Research Methods and Data Analysis, University of Kansas. [Presentation](http://dl.dropbox.com/u/15234014/simsem%20pro%20sem%20120304.pdf), [Example Code](http://dl.dropbox.com/u/15234014/simsem%20pro%20sem%20120304.R).

## Version History

* [Version History](https://github.com/simsem/simsem/wiki/Version-History-%28Official%29)
* [Version History in Technical Details](https://github.com/simsem/simsem/wiki/Version-History-%28Technical%29)

## Acknowledgement

The development of _simsem_ has been supported by the University of Kansas Center for Research Methods and Data Analysis. 

Partial support for this project was provided by grant NSF 1053160 (Wei Wu & Todd D. Little, co-PIs) and the Center for Research Methods and Data Analysis at the University of Kansas (Todd D. Little, director). Any opinions, findings, and conclusions or recommendations expressed in this material are those of the author(s) and do not necessarily reflect the views of the funding agencies.