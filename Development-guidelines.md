The ChoiceModels package will be part of UDST, but it may make more sense to begin developing it in a UAL fork.

### Option 1: work directly in UDST

The `master` branch of `UDST/choicemodels` would contain our live development copy, with new features going into branches and then rapidly merged into `master` through pull requests. Stable release versions would be "tagged" in the history. This is how the `statsmodels` package is developed.

Advantages:
- Only one fork to keep track of
- Clear to UDST visitors that there's active development in progress


### Option 2: work in UAL for now and update UDST periodically

The `master` branch of `UDST/choicemodels` would contain the stable version for public consumption. The `UAL/choicemodels` fork would be our live development copy, with new features in branches. Individual features would be merged frequently into the `master` branch of `UAL` fork though pull requests, and then periodically we'd merge large sets of changes into the `UDST` fork. This is how some other `UDST` projects are developed.

Advantages:
- Easier to distinguish the version for general consumption (UDST) from the development version (UAL)
- Easier to reference the production version of the codebase
- People can "watch" the UDST copy for notification of major updates without being swamped by our work in progress