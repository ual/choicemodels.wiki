### Project objectives
- create an open-source python library for estimating advanced discrete choice models
- interface should resemble statsmodels and scikit-learn, for ease of use and potential future integration
- robust codebase: well organized, well documented, unit-tested, etc.
- computationally efficient
- packaged and distributed through PyPI, conda-forge
- cross-compatible with python 2 and 3
- end users will be researchers and practitioners in travel modeling, land use modeling, other fields

### Timeline
- tk

### Resources and similar tools

Take notes on functionality, implementation, limitations, etc:
- GMNL (R package)
- Statsmodels
- Scikit-learn
- Python Biogeme
- MNL implementations in UrbanSim and ActivitySim
- Angelo Guevara papers
- Michael Jordan's student Fabian worked on expectation maximization algorithms a few years ago; code was well engineered
- Vij's work on latent classes borrowed from this, and was later extended by Feras
- Timothy's work on mixed logit

#### GMNL (R package)
- open-source with GPL-2/3 license
- focuses on MNL, mixed MNL, latent class MNL, mixed-mixed MNL
- plus scale heterogeneity MNL, generalized MNL
- several thousand lines of code

- homepage - http://msarrias.weebly.com/gmnl-package-in-r.html 
- package index - https://cran.r-project.org/web/packages/gmnl/index.html 
- paper - http://msarrias.weebly.com/uploads/3/7/7/8/37783629/gmnl_v2_vignette.pdf 
- API - https://cran.r-project.org/web/packages/gmnl/gmnl.pdf
- code mirror - https://github.com/cran/gmnl


### Development guidelines


### Tasks
- diagram out the functionality of each type of model, and the estimation algorithms we'd use
- is there a clear order in which we should work on features?