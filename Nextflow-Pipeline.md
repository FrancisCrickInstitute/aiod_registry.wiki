
## Overview
Nextflow is a scientific workflow system, enabling scalable and reproducible workflows, managing compute resource allocation on a range of systems/environments. Our Nextflow pipeline, [`Segment-Flow`](https://github.com/FrancisCrickInstitute/Segment-Flow), handles the pipeline to run the segmentation models across the input data, splitting the data where necessary to maximise utilisation of large compute, as well as specifying the job submissions and parameterisation of those submitted jobs, scaling the requests to the input data to minimise wait times and compute usage.

This page will provide details on how to add additional models and computation profiles, and give an overview of the available pipelines and their steps.

## Contributing
### Add a Profile
To run the Nextflow pipeline in a different compute environment, an appropriate [Nextflow profile](https://www.nextflow.io/docs/latest/config.html#config-profiles) will need to be added to the [`Segment-Flow` repo](https://github.com/FrancisCrickInstitute/Segment-Flow).

The key things needed for the profile:
1. The executor
    - A list of available executors and their required options can be found in the [Nextflow documentation](https://www.nextflow.io/docs/latest/executor.html)
2. Options for running jobs with different labels
    - The specific options will depend upon the executor, but the requirements (memory, time, GPUs etc.) need to be specified for the different type of jobs (specified by different labels)
    - To see the labels and some example requires, see the [Crick profile](https://github.com/FrancisCrickInstitute/Segment-Flow/blob/master/profiles/crick.conf)
3. Cache directory for conda environments
    - The `conda.cacheDir` specifies where conda environments should be stored. A central location ensures these are only constructed once, rather than per user. See [[Caching]] for more details.

`nf-core` has a useful walkthrough on institutional profiles which may help when writing one: https://nf-co.re/docs/usage/tutorials/step_by_step_institutional_profile.

_Note for external users: even though the Crick uses SLURM, there are likely to be differences across institutions in terms of the partition/queue names, and cluster options available!_

### Add a Model
This section will cover what is needed to add a new model to `Segment-Flow`. To see how to add a model to the model registry, and thus be available from the Napari plugin, see [this page](https://github.com/FrancisCrickInstitute/AIoD-Model-Registry/wiki/Model-Registry#contributing-a-new-model).

#### Model Version (Simple)
As model versions are handled by the model registry schema, an additional version will need to be added to the JSON. See our page on [contributing](https://github.com/FrancisCrickInstitute/AIoD-Model-Registry/wiki/Model-Registry#contributing-a-new-model-version) for more information.

If any additional steps are needed when running the model, either in preprocessing, handling results, or anything else, this will need to be added to the relevant Python script for that model in the [`models` module](https://github.com/FrancisCrickInstitute/Segment-Flow/tree/master/modules/models/resources/usr/bin).

_Note: In the future, it will be possible to add a model version via the Napari plugin, providing no additional changes to the underlying Python script are required!_

#### Base Model (Advanced)
> [!WARNING]
> Adding a new base model is expected only for model authors, or users sufficiently proficient with running models, using PyTorch/TensorFlow etc. If you want to use a model that is not currently available but do not know how to go about this, please see the [[Raising Issues]] page to raise a request.

To add a new base model, a new process in the Nextflow pipeline and an associated Python script will need to be added. This is specific to the model, and so will need to be custom written. At a minimum, Nextflow will provide the following command line arguments to the script:
- The input filepath (to the image): `--img-path`
- The filename of the output mask: `--mask-fname`
- The directory for the output mask: `--output-dir`
- Filepath for the model checkpoint: `--model-chkpt`
- The indices for the substack: `--idxs <start_y> <end_y> <start_x> <end_x> <start_z> <end_z>`
- (Optional) the model type/version: `--model-type`
- (Optional) a filepath to a model config file to load: `--model-config`
- (Optional) the preprocessing parameters: `--preprocess-params`
- (Optional) the number of channels the image has: `--channels`
- (Optional) the number of Z slices the image has: `--num-slices`

> [!NOTE]
> The arguments above are determined from the input parameters to the Nextflow pipeline and so are written automatically. If a new model requires additional parameters, these should be handled through the model config. If for some reason they cannot, these will need to be added to the Nextflow pipeline, and then parsed in the Python script. Please [raise an issue](https://github.com/FrancisCrickInstitute/AIoD-Model-Registry/wiki/Raising-Issues) in this case.

In the [`models` module](https://github.com/FrancisCrickInstitute/Segment-Flow/tree/master/modules/models/resources/usr/bin) we have `utils.py` which provides the `argparse` parser to handle the above inputs, as well as functions for saving the masks, loading the relevant substack for that job, and getting the right device (for PyTorch). Use of these functions is mandatory for consistent output and to ensure the pipeline runs correctly and to simplify future maintenance.

For examples, please see the existing [model scripts](https://github.com/FrancisCrickInstitute/Segment-Flow/tree/master/modules/models/resources/usr/bin), and the [`runMODEL` process](https://github.com/FrancisCrickInstitute/Segment-Flow/blob/master/modules/models/main.nf) (all underlying scripts are named in the format: `run_<model_name>.py`).

Additionally, a schema will need to be added to the model registry, details of which can be found [here](https://github.com/FrancisCrickInstitute/AIoD-Model-Registry/wiki/Model-Registry#contributing-a-new-model).

If you have any issues with this, or need support, please see our page on [[Raising Issues]].

## Pipelines
### Inference
This pipeline runs pre-trained models on the selected data, and consists of several steps:
1. Download selected model
    - If the [model schema](https://github.com/FrancisCrickInstitute/AIoD-Model-Registry/wiki/Model-Registry#schema) defines the location as a URL, the model is downloaded into the [model cache](https://github.com/FrancisCrickInstitute/AIoD-Model-Registry/wiki/Caching#caching-models)
2. Preprocess the data (optional, depends on input parameters)
3. Split the data into chunks/substacks
    - The data is chunked into subsets according to the `num_substacks` and `overlap` Nextflow parameters
    - These can be modified via a UI in the "Advanced Options" section of the Napari plugin
4. Run model on chunks of data
    - Preprocessing (if set) will be applied to each chunk within each job
    - Other details of running the model are all contained in the relevant Python script in the [`models` module](https://github.com/FrancisCrickInstitute/Segment-Flow/tree/master/modules/models/resources/usr/bin)
5. Combine chunks into final stack, such that there is 1 corresponding output file per input file
    - Minimal postprocessing to align masks is performedd if the `postprocess` parameter is set

### Fine-tuning/Re-training
TODO