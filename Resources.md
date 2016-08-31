#### Related software packages
- GMNL (R package)
- Python Biogeme
- Statsmodels
- Scikit-learn

#### Other resources to draw from
- MNL implementations in UrbanSim and ActivitySim
- Timothy's PyLogit package
- Angelo Guevara papers
- Michael Jordan's student Fabian worked on expectation-maximization (EM) algorithms a few years ago; code was well engineered
- Vij's work on latent classes borrowed from this, and was then extended by Feras


## GMNL (R package)
- open-source with GPL-2/3 license
- focuses on MNL, mixed MNL, latent class MNL, mixed-mixed MNL
- plus scale heterogeneity MNL, generalized MNL
- several thousand lines of code

Links:
- [homepage](http://msarrias.weebly.com/gmnl-package-in-r.html)
- [package index](https://cran.r-project.org/web/packages/gmnl/index.html)
- [paper](http://msarrias.weebly.com/uploads/3/7/7/8/37783629/gmnl_v2_vignette.pdf)
- [API](https://cran.r-project.org/web/packages/gmnl/gmnl.pdf)
- [code mirror](https://github.com/cran/gmnl)


## Python Biogeme
- python executable wrapper of C++ code

Links:
- [homepage](http://biogeme.epfl.ch/home.html)
- [how-to](http://biogeme.epfl.ch/documentation/pythonfirstmodel.pdf)


## Statsmodels
- popular python library for statistical estimation
- open-source with BSD 3-clause license
- the interface uses one set of classes for model estimation and a separate set for storing results
- includes basic MNL only ([MNLogit class](http://statsmodels.sourceforge.net/stable/discretemod.html))
- code is developed in public on GitHub, progress has slowed in last couple years
- extensions to MNL do not seem to be on their roadmap, based on a skim of the wiki and mailing list
- their development workflow uses a single master branch with "tags" for release versions, and one-off development branches for each feature in progress

Links:
- [homepage](http://statsmodels.sourceforge.net)
- [documentation](http://statsmodels.sourceforge.net/stable/index.html)
- [live code](https://github.com/statsmodels/statsmodels/)
- [wiki](https://github.com/statsmodels/statsmodels/wiki/_pages)
- [guidelines for developer contributions](http://statsmodels.sourceforge.net/devel/dev/index.html)
- [mailing list](https://groups.google.com/forum/#!forum/pystatsmodels)
- [old thread discussing strategies for extending MNL](https://groups.google.com/forum/#!searchin/pystatsmodels/mnl%7Csort:relevance/pystatsmodels/yiPqfX-UQ3A/DF5b9QgJ1XwJ)
- [stack overflow tag](http://stackoverflow.com/questions/tagged/statsmodels)


## Scikit-learn
- popular python library for machine learning, focused more on prediction and less on statistical tests
- open-source with BSD 3-clause license
- each model is a class with `fit` and `predict` methods
- minimal Logit support ([LogisticRegression class](http://scikit-learn.org/stable/modules/linear_model.html#logistic-regression))
- code is developed in public on GitHub

Links:
- [homepage](http://scikit-learn.org/)
- [live code](https://github.com/scikit-learn/scikit-learn)
- [API documentation](http://scikit-learn.org/stable/modules/classes.html)
- [wiki](https://github.com/scikit-learn/scikit-learn/wiki)
- [guidelines for developer contributions](https://github.com/scikit-learn/scikit-learn/wiki/Contributors-Guide)
- [mailing list](https://sourceforge.net/p/scikit-learn/mailman/scikit-learn-general/)
- [stack overflow tag](http://stackoverflow.com/questions/tagged/scikit-learn)


## Timothy's PyLogit package
- Looks fantastic!

Links:
- https://github.com/timothyb0912/pylogit


## UrbanSim
- basic MNL (also 2-level nested Logit?)
- uses `numpy` for matrix algebra
- uses L-BFGS-B from `scipy.optimize` to maximize the log-likelihood

Links:
- [live code](https://github.com/udst/urbansim/)
- [documentation](http://udst.github.io/urbansim/)
- [mnl.py](https://github.com/UDST/urbansim/blob/master/urbansim/urbanchoice/mnl.py)
- [pmat.py](https://github.com/UDST/urbansim/blob/master/urbansim/urbanchoice/pmat.py)


## ActivitySim
- extends UrbanSim MNL to improve Nested Logit handling
- includes some `pandas` dependencies as well as `numpy`
- MNL is handled in the `simple_simulate` method ([code](https://github.com/UDST/activitysim/blob/master/activitysim/activitysim.py#L442))
- NL is handled in the `nested_simulate` method ([code](https://github.com/UDST/activitysim/blob/master/activitysim/activitysim.py#L332))
- not sure how models are estimated

Links:
- [live code](https://github.com/UDST/activitysim)
- [documentation](http://udst.github.io/activitysim/)
- [scientific computing best practices](https://github.com/UDST/activitysim/wiki/Software-Management)
- [activitysim.py](https://github.com/UDST/activitysim/blob/master/activitysim/activitysim.py)
- [nl.py](https://github.com/UDST/activitysim/blob/master/activitysim/nl.py)