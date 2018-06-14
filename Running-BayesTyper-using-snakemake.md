The BayesTyper workflow involves a number of steps from generating variant candidates, over counting k-mers to running BayesTyper itself as described in more detail in the [Readme](https://github.com/bioinformatics-centre/BayesTyper).

We provide a *snakemake* workflow that automates the execution of the different parts of the pipeline all the way from BAM file(s) to final genotype estimates ready for downstream analysis.

## Setting up BayesTyper with *snakemake* ##
1. Install [*snakemake*](http://snakemake.readthedocs.io/en/stable/getting_started/installation.html)
    * **Tip:** Snakemake requires *Python3* and the BayesTyper workflow further uses the *Pandas* python package. Use ´conda create -n <project_name> python=3.6 snakemake pandas´ and ´conda activate <project_name>´ to quickly get up and running 
2. Download the [latest](https://github.com/bioinformatics-centre/BayesTyper/releases/latest) BayesTyper release ( *snakemake* files included)
3. Edit the `config.yaml` and `samples.tsv` files located together with the workflow and move them to the directory where you want the outputs from the pipeline to be placed.
    * **Important:** The header of `samples.tsv` must match that in the template file.
## Running BayesTyper using *snakemake* ##
1. Navigate to the directory containing the config.yaml and samples.tsv files
2. Execute the workflow using `snakemake <path_to_call_candidates_and_genotype.smk>`
    * **Tip:** To execute on a cluster using the *slurm* scheduler use `snakemake --jobs <max_num_jobs> --cluster "sbatch -t {params.runtime} --mem=64g --cores 16" --snakefile <path_to_call_candidates_and_genotype.smk>`. To execute in other environments, please refer to the [*snakemake* documentation](http://snakemake.readthedocs.io/en/stable/executable.html).



