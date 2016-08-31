The ChoiceModels package will be part of UDST, but it may make sense to begin developing it in a UAL fork.

### Option 1: work directly in UDST

The `master` branch of `UDST/choicemodels` would contain our live development copy, with new features going into branches and then rapidly merged into `master` through pull requests. Stable release versions would be "tagged" in the history. This is how the `statsmodels` package is managed.

Advantages:
- Only one fork to keep track of
- Only one pull request needed to add code
- Clear to UDST visitors that there's active development in progress


### Option 2: work in UAL for now and update UDST periodically

The `master` branch of `UDST/choicemodels` would contain the stable version for public consumption. The `UAL/choicemodels` fork would be our live development copy, with new features in branches. Individual features would be merged frequently into the `master` branch of the `UAL` fork though pull requests, and then periodically we'd merge larger sets of changes into the `UDST` copy. This is how some other `UDST` projects are managed.

Advantages:
- Easier to reference the production version of the codebase, which is what most outside visitors would be interested in
- People can "watch" the UDST copy for notification of major updates without being swamped by our work in progress
- Easier to track the differences between release versions