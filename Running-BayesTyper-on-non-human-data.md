BayesTyper has been developed with human data in mind, however there is no theoretical problem with running BayesTyper on data from other organisms. When running on other organisms please be aware of the following:

* BayesTyper only supports haploid and diploid chromosomes and the ploidy is currently hard-coded in the program as follows: 
    * For female samples (*F* in the `<samples>.tsv` input file), chromosomes named *X* or *chrX* will be diploid and chromosomes named *chrY* or *Y* will not be genotyped. 
    * For male samples (*M* in the `<samples>.tsv` input file), chromosomes named *X*, *chrX*, *Y* or *chrY* will be haploid. 
    * All other chromosomes (not named *X*, *chrX*, *Y* or *chrY*) will be diploid (excluding chromosomes in the *decoy* reference file).
* The decoy reference file should contain all chromosomes were the ploidy is unknown such as mitochondrial or unplaced contigs (unless they are known to be autosomal). Also **remove all *alternative* contigs** from both the genome and decoy reference file.
* We recommend that you do not filter the candidate variants prior to running BayesTyper.
* The candidate variants should contain SNVs, indels and structural variants. Include already known variants if available for the organism. For structural variants include only variants with breakpoint resolution.
* The input candidate variants should ideally contain at least 1 million SNVs (needed for accurate estimation of noise parameters).
* Genomic and noise rate parameters are only estimated from regions between variants and SNVs on diploid chromosomes, respectively. For this reason it is currently **not possible to run BayesTyper on entirely haploid genomes**.

**Note:** We are currently working on a new release that will allow the user to specify the ploidy levels for all chromosomes. In addition to this, we are also working on improving the genomic and noise rate estimators, such that they also work on haploid genomes.
