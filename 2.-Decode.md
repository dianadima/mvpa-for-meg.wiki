Scripts here implement different types of decoding approaches in terms of feature selection (space/time) and cross-validation. Scripts in the main directory implement a linear SVM based on the LibLinear library. A LibSVM implementation is supported in the `libsvm` directory (which can run a non-linear kernel), and a slower Matlab implementation in the `matlab` directory. All functions take optional name-value pairs that are specified in the documentation for each function and control SVM and analysis parameters.

# Functions

## SVM decoding

The following three functions run on 2D data (`trials x features`) + labels, and do model training and cross-validation. 

`svm_train` Trains a SVM model with the specified parameters and outputs model and weights. Weight patterns are also calculated using the data covariance matrix, as per Haufe et al. 2014.

`svm_decode_kfold` Runs kfold cross-validation with specified number of folds and specified number of cross-validation iterations. Outputs accuracy, F-score, sensitivity, specificity, confusion matrix, weights. Can create random stratified folds using Matlab's `cvpartition` or pre-specified folds. 

`svm_decode_holdout` Trains SVM on a training dataset and tests it on a separate (held-out) dataset. Options and outputs as above.

## Time-resolved decoding

The following functions run on 3D data (`sensors/sources x time x trials`) and perform time-resolved decoding.

`time_resolved_kfold` Time-resolved decoding with k-fold cross-validation. Data is sensors/sources x time x trials. Can do feature selection, trial averaging, whitening. Decoding is done using independent windows of specified length. 

`time_resolved_holdout` As above on separate training and test sets.

`temporal_generalization` Trains a model at each time point/window and tests it on all time points/windows. Implements a random split-half cross-validation for speed.


## Searchlight decoding

The following functions run on 3D data (`sensors/sources x time x trials`) and perform space and time-resolved decoding.

`searchlight_kfold` Searchlight time-resolved decoding with k-fold cross-validation, based on spatial structure obtained from get_source_info/get_sensor_info. Can also do decoding at each sensor/source or using any specified sensor/source clusters as long as these are given in a cell array of the right size. 

`searchlight_holdout` As above on separate training and test sets.

