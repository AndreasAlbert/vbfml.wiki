
# Training frame work implementation

The core of this package is an implementation of the data input into keras. It is assumed that the input data is available as one or multiple ROOT files per physics data set. Each ROOT file contains a TTree, the branches of which can be used as input features for training. Each entry in the TTree (typically corresponding to one collision event in the context of HEP analysis), is understood as an independent sample for training. The main feature of the implementation is that it natively handles the case of multiple input physics data sets. 

## Data sets 

The most basic conceptual unit is a data set. A data set represents events from a single physics production process with a defined cross section. Each data set is represented by a `vbfml.input.sequences.DatasetInfo` object. These objects are typically generated automatically using factory functions such as `vbfml.training.input.load_datasets_bucoffea`, which creates data set objects based a folder full of appropriately named ROOT files.


### From data sets to training class
Of course, in reality, a physics data set by itself will not necessarily correspond to a specific class of events in training. For example, we might have data sets `Z`, `W` and `signal`, but in the training, we want to merge `Z` and `W` into a common class (`background`). For this purpose, each data set can be assigned a `label` property. By default, the label is equal to the name of the data set (`Z` and `W` in this case). To achieve a merging of the samples, we would simply set the label property of the both data sets to a new, identical value, e.g.:

`datasets['z'].label = 'background'`.

Operations like this one are made easier using `vbfml.training.util.select_and_label_datasets`, which supports regular expression based matching of data set names. 

### Data set weights
Each data set can be assigned a numerical `weight` attribute. If data sets are generated using the utility function mentioned above, this weight is automatically set to the ratio of cross section and the initial sum of generator weights. This information must be available as independent branches in the input trees.


## Reading of input data

Data is read from disk with the `vbfml.input.sequences.MultiDatasetSequence` class. It inherits from [keras.utils.Sequence](https://www.tensorflow.org/api_docs/python/tf/keras/utils/Sequence), which defines the basic interface:

```python3
mds = MultiDatasetSequence(...)
number_of_training_btaches = len(dms)

# First training batch
features, labels, weights = mds[0]
```



