This page contains all the information needed to get started with AI OnDemand, separated by whether you are a part of the Crick (internal) or an external user, which will require additional setup.

## Internal
To access AI OnDemand, you'll need to contact HPC (on Slack) asking to be added as a user. Once this has been done, login to OnDemand as usual and there will be a "Napari DDT" app available to you.

We recommend selecting the `cpu` node type to host Napari, as the heavy computation will be done elsewhere on the GPU nodes. In the event of a timeout, submitted jobs will continue to run. Re-running the pipeline on a new Napari session will load completed results, avoiding recomputation, but this may conflict with partially-finished jobs so use caution.

Note that while using AIoD in this way, ensure that the "Execution Profile" selected within the Napari plugin is set to "crick" in order to best utilise the HPC. For further details on this and other options, see the [usage page](https://github.com/FrancisCrickInstitute/AIoD-Model-Registry/wiki/Napari-Plugin#usage).

## External
### Simple (Local/Cloud compute)
#### Local
To run AI OnDemand locally, simply follow the [Napari plugin installation instructions](https://github.com/FrancisCrickInstitute/AIoD-Model-Registry/wiki/Napari-Plugin#installation), and everything else is handled from there.

Note that Nextflow will orchestrate how jobs are run, and that locally running inherently means fewer resources, and thus a lower ability to "segment at scale". This is useful for some basic testing, but for larger datasets this option becomes impractical, if not infeasible.

#### Cloud
To run AI OnDemand using cloud compute, you will first need to [submit a new Nextflow profile](https://github.com/FrancisCrickInstitute/AIoD-Model-Registry/wiki/Nextflow-Pipeline#add-a-profile) with the required information for that platform, as outlined in the [Nextflow documentation](https://www.nextflow.io/docs/latest/executor.html).

### Advanced (HPC Cluster)
In order to use AI OnDemand, several things need to be in place:
1. You'll need a virtual desktop environment to host/run Napari on HPC.
    - This is primarily to ease submitting jobs to the cluster, and secondarily to ensure that Napari and the `ai-on-demand` plugin are correctly installed.
    - Per the name, we use OnDemand to allow easy access to Napari, though many other approaches/solutions are available.
    - Whichever approach is used, it is important to note that our Napari plugin uses Python's `subprocess` module to run Nextflow at the command line, which must be in the appropriate environment in order for job submission to work correctly.ß
2. An institution-specific profile for the Nextflow pipeline
    - If your HPC uses SLURM, we recommend using the existing Crick profile as a template, and then [submitting your own](https://github.com/FrancisCrickInstitute/AIoD-Model-Registry/wiki/Nextflow-Pipeline#add-a-profile).
    - If your HPC uses another scheduler/setup, then you will need to [submit a new profile](https://github.com/FrancisCrickInstitute/AIoD-Model-Registry/wiki/Nextflow-Pipeline#add-a-profile) with the appropriate executor and options.
    - In the unlikely event that Nextflow does not support your executor, then you will be restricted to running AI OnDemand locally and thus limited in scale.
3. An internet connection to download any models from the model registry specified by a URL, which are then downloaded and cached. Without this, only models specified by accessible paths will be available.

As noted on the [[Model Registry]] page, we take advantage of access rights to limit the availability of models (to those that can see the path, if provided) and to cache model results at the appropriate level (lab-/group-wide, individual etc.). Depending on the setup, this may require ensuring appropriate user access controls are implemented at the necessary scope to expose/hide models across an institution as desired.