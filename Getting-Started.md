This page contains all the information needed to get started with AI OnDemand (AIoD), separated by whether you are a part of the Crick (internal) or an external user, which will require additional setup.

## Internal
To access AIoD, you should use the "Napari DDT" on OnDemand. If you cannot see this, you'll need to contact HPC (on Slack) asking to be added as a user.

Note that if your initially requested session times out, submitted jobs will continue to run. Re-running the pipeline on a new Napari session will load any completed results, avoiding recomputation, just first check (using `squeue`) if your previous run is still going!

Note that while using AIoD in this way, ensure that the "Execution Profile" selected within the Napari plugin is set to `crick` in order to best utilise the HPC. For further details on this and other options, see the [usage page](https://github.com/FrancisCrickInstitute/AIoD-Model-Registry/wiki/Napari-Plugin#usage).

## External
### Simple (Local/Cloud compute)
#### Local
To run AI OnDemand locally, simply follow the [Napari plugin installation instructions](https://github.com/FrancisCrickInstitute/AIoD-Model-Registry/wiki/Napari-Plugin#installation), and everything else is handled from there.

Note that Nextflow will orchestrate how jobs are run, and that running "locally" (i.e. on a single machine) inherently means fewer resources, and thus a lower ability to "segment at scale". This is useful for some basic testing, but for larger or many datasets this option becomes impractical, if not infeasible. Nextflow also has incomplete support for multiple GPUs on local machines, so until that is fixed you may need to to use e.g. `maxForks = 1` to avoid multiple jobs using the same GPU. If you do not have a GPU on your machine, then the models will run very slowly!

#### Cloud
To run AI OnDemand using cloud compute, you will first need to [submit a new Nextflow profile](https://github.com/FrancisCrickInstitute/AIoD-Model-Registry/wiki/Nextflow-Pipeline#add-a-profile) with the required information for that platform, as outlined in the [Nextflow documentation](https://www.nextflow.io/docs/latest/executor.html) for the specific provider you're using.

### Advanced (HPC Cluster)
> [!WARNING]
> This section is intended for members of HPC teams to ensure everything is setup correctly.

In order to fully use AIoD, several things need to be in place:
1. You'll need a virtual desktop environment to host/run Napari on HPC.
    - This is primarily to ease submitting jobs to the cluster, and secondarily to ensure that both Napari and our `ai-on-demand` plugin for it are correctly installed, for which we have a [conda environment YAML file](https://github.com/FrancisCrickInstitute/ai-on-demand/blob/main/ai-od.yml).
    - Per the name, we use OnDemand ([Open OnDemand](https://openondemand.org/)) to allow easy access to Napari, though many other approaches/solutions are available.
    - Whichever approach is used, it is important to note that our Napari plugin uses Python's `subprocess` module to run Nextflow at the command line, which must be in the appropriate environment in order for job submission to work correctly.
2. An institution-specific profile for the Nextflow pipeline
    - If your HPC uses SLURM, we recommend using the existing Crick profile as a template, and then [submitting your own](https://github.com/FrancisCrickInstitute/AIoD-Model-Registry/wiki/Nextflow-Pipeline#add-a-profile).
    - If your HPC uses another scheduler/setup, then you will need to [submit a new profile](https://github.com/FrancisCrickInstitute/AIoD-Model-Registry/wiki/Nextflow-Pipeline#add-a-profile) with the appropriate executor and options.
    - In the unlikely event that Nextflow does not support your executor/scheduler, then you will be restricted to running AI OnDemand locally and thus limited in scale. In that instance, we recommend contacting the Nextflow team to request support for your executor!
3. An internet connection (specifically, the ability to allow incoming traffic) to download any models from the model registry specified by a URL, which are then downloaded and cached. Without this, only models specified by accessible filepaths will be available.
    - If firewalls or other cybersecurity is in place that makes this a problem, then I recommend that the relevant models are downloaded by a privileged user, moved in a centrally-accessible location, and then you [add a new filepath](https://github.com/FrancisCrickInstitute/AIoD-Model-Registry/wiki/Model-Registry#add-a-new-filepath) for that model so that your users can see it.

> [!NOTE]
> Headless usage is possible by just running the Nextflow pipeline directly, but this is not recommended as it is less user-friendly and requires more manual intervention (though improving this is on my to-do list, it is much simpler to use the Napari plugin).

As noted on the [[Caching]] page, we take advantage of access rights to limit the availability of models (to those that can see the path, if provided) and to cache model results at the appropriate level (lab-/group-wide, individual etc.). Depending on the setup, this may require ensuring appropriate user access controls are implemented at the necessary scope to expose/hide models across an institution as desired. In an HPC environment, this is likely already done! It is then on the users to define where their cache is located.

Note that if you have issues with getting this setup, please see the [[Raising Issues]] page and we can look into it, but note that we are primarily focused on the development of AIoD functionality, and are unlikely to directly help with infrastructure in other institutions.