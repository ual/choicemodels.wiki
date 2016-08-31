## Project objectives

- Create an open-source python library for estimating advanced discrete choice models
- Interface should resemble statsmodels and scikit-learn, for ease of use and potential future integration
- Robust codebase: well organized, well documented, unit-tested, etc.
- Computationally efficient
- Packaged and distributed through PyPI, conda-forge
- Cross-compatible with python 2 and 3
- End users will be researchers and practitioners in travel modeling, land use modeling, other fields


## Timeline
- tk


## Resources and similar tools

Take notes on functionality, implementation, limitations, etc:
- GMNL (R package)
- Python Biogeme
- Statsmodels
- Scikit-learn
- MNL implementations in UrbanSim and ActivitySim
- Angelo Guevara papers
- Michael Jordan's student Fabian worked on expectation-maximization (EM) algorithms a few years ago; code was well engineered
- Vij's work on latent classes borrowed from this, and was later extended by Feras
- Timothy's work on mixed logit


### GMNL (R package)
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


### Python Biogeme
- python executable wrapper of C++ code

Links:
- [homepage](http://biogeme.epfl.ch/home.html)
- [how-to](http://biogeme.epfl.ch/documentation/pythonfirstmodel.pdf)


### Statsmodels
- popular python library for statistical estimation
- open-source with modified BSD 3-clause license
- includes basic MNL only
- code is developed in public on Github
- should be a good model for our library
- development has slowed down in last couple years
- extensions to MNL do not seem to be on their roadmap, based on a skim of the wiki and mailing list
- their development strategy is to use a single master branch with “tags” for release versions, and one-off development branches for each feature in progress

Links:
- [homepage](http://statsmodels.sourceforge.net)
- [documentation](http://statsmodels.sourceforge.net/stable/index.html)
- [live code](https://github.com/statsmodels/statsmodels/)
- [guidelines for developer contributions](http://statsmodels.sourceforge.net/devel/dev/index.html)
- [mailing list](https://groups.google.com/forum/#!forum/pystatsmodels)
- [old thread discussing strategies for extending MNL](https://groups.google.com/forum/#!searchin/pystatsmodels/mnl%7Csort:relevance/pystatsmodels/yiPqfX-UQ3A/DF5b9QgJ1XwJ)



## Development guidelines


## Tasks
- diagram out the functionality of each type of model, and the estimation algorithms we'd use
- is there a clear order in which we should work on features?