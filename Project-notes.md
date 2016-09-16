## Models to include

#### Logit (binomial)
- adapt from MNL, or just wrap StatsModels

#### Multinomial Logit
- begin with Timothy’s implementation

#### Nested Logit
- begin with Timothy’s implementation

#### Mixed Logit (with Normal mixing distributions)
- begin with Timothy’s implementation

#### Latent Class
- begin with Feras’s implementation

#### Mixed-Mixed (i.e. mixed + latent class)
- ?


## Approaches to improving the suitability of MNL for location choice modeling

#### Using instrumental variables to reduce bias in price coefficients
- This could end up either as a prescribed use pattern, or as a class of hybrid model that ChoiceModels can automatically configure

#### Include a variety of methods for sampling alternatives from large choice sets 
- See Guevara’s papers
- This could end up as a configuration option for various ChoiceModels classes

#### Representations of constrained supply, or price adjustment based on supply and demand
- These could be types of hybrid models that ChoiceModels can automatically configure


## Ongoing side tasks

- unit testing
- documentation of API
- documentation of math
- benchmarking for correctness against other implementations
- benchmarking for speed and memory efficiency
- maintaining PEP8 coding practices
- maintaining python 2+3 compatibility
- maintaining scripts for installation, distribution, continuous integration


## Other types of models to potentially include

#### Asymmetric MNL 
- Clog-log, Scobit, Uneven Logit, Asymmetric Logit
- from Timoythy’s PyLogit package

#### Scale Heterogeneity MNL and Generalized MNL
- from GMNL R package
