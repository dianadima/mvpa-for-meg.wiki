Scripts for non-parametric significance testing of decoding results.

# Functions

`randomize_accuracy` Randomizes a vector of subject-level statistics (e.g. accuracy) by subtracting the chance level (e.g. 50/0.5) and performing a specified number of iterations of sign permutations to get an empirical null distribution of the mean or t-statistic across subjects. A one-tailed p-value is calculated taking the observed statistic into account.

`randomize_labels` A fixed-effects version to use when we don't have subject-level statistics. Randomizes the labels and compares the observed classifier scores with each shuffled version of the labels. Can deal with iterated cross-validation and tests either the accuracy or the sensitivity and specificity.

`run_stats` Runs sign-shuffling permutation testing by calling `randomize_accuracy` and corrects for multiple comparisons across time, space, or both. Can perform omnibus thresholding, FDR correction, a combination of both, or temporal/spatiotemporal cluster correction. Observed statistic provided can be: `subjects x time` or `subjects x space x time` or `subjects x time x time`.

## RandSVM

The functions in this directory implement randomization of the entire classification procedure, i.e. rerunning the decoding analysis with shuffled labels to get a null distribution (yes, I've done this and it takes forever). Not recommended - sign shuffling (as in `randomize_accuracy`) leads to similar results.