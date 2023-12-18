AI OnDemand is designed to simplify the process of both running segmentation models, and using HPC to run them. It is also designed to help facilitate model usage across labs/groups/institutions, and sharing results to avoid unnecessary computation.

## Sharing Models
By default, all models defined in the [[Model Registry]] which are specified either by a URL or by an accessible path are available to that user. If a user cannot see a model defined by a path, then ensure that they have access to that path (assuming that path is part of the same insitution).

### Sharing New Model Versions
Otherwise, one may want to share a new model version created by finetuning or re-training.
**TODO**


## Sharing Results
### Segmentation Masks
As noted in the [[Caching]] page, masks are stored in a model-version-specific cache directory, but they can be exported from within the Napari plugin, using the available dropdown to specify file format, and a checkbox to binarise the mask output (resulting in a black image, with white masks).

Outside of the plugin, you will need to move/copy the pipeline output (`.npy` NumPy files) from the cache directory to the desired location. It is recommend to use the Napari plugin and import the masks, or use the masks generated from the pipeline, and then export as described above.