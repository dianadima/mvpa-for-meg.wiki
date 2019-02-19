Scripts here get spatial information for spatially resolved decoding and prepare data for classification.

# Functions

## Spatial information
These functions give outputs that are called by decoding and plotting functions:


`get_sensor_info` Gets a neighbour structure from a MEG dataset using `ft_prepare_neighbours`. This can be later used for feature selection, searchlight decoding and plotting in sensor-space decoding functions. 

`get_source_info` Gets spatial information from a Fieldtrip sourcemodel in a cell array containing source cluster indices. Used for plotting and feature selection in source-space decoding functions. Supported options are:

*  `inside` - makes cube-shaped clusters of a given resolution (in mm) around each source inside brain. 
*  `all` - as above for all sources in the sourcemodel
*  `aal90` - groups sources in 90 ROIs corresponding to the AAL atlas (Tzourio-Mazoyer et al., 2002)

## Data preprocessing

`read_meg_data` Reads, epochs and preprocesses MEG data based on a specified trigger.

`prepare_binary_data` Creates a two-class dataset and label vector for classification.

`create_pseudotrials` Averages trials within condition in random subgroups of specified size, using a specified number of random permutations. The function takes a dataset of any dimensions and, for multiple classes, a label vector.

`whiten_data` Applies multivariate noise normalization (Guggenmos et al., 2018) by calculating error covariance on the training set and applying it to the test set. Inputs are the two-class 3D (space x time x trials) training data, training labels and test data.

## Beamforming

The `Beamforming` folder has functions for beamforming MEG data using an LCMV beamformer.

`get_lcmv_data` Gets whole-brain virtual sensor data based on a specified trigger and a template 10 mm sourcemodel.

`get_lcmv_data_commfilt` Gets whole-brain virtual sensor data based on 2 specified triggers using a common filter and a template 10 mm sourcemodel.

'get_lcmv_data_aal` Gets 90 virtual sensor timeseries based on 2 specified triggers using a common filter and a template 10 mm sourcemodel. The 90 virtual sensors correspond to peak sources in the specified frequency range in each of 90 AAL regions.


