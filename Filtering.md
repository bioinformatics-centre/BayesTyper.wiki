Four ‘hard’ filters are applied to the `bayesTyper genotype` output callset by default: 
* Variant­ filter: Remove variants with only heterozygote genotypes. At least 10 samples are needed for this filter.
* Genotype filter: Remove genotypes containing alleles with fewer than 1 sampled k­mer (NAK).
* Genotype filter: Remove genotypes containing alleles with a fraction of observed (non­ zero coverage) k­mers (FAK) below 1-e<sup>-0.275*x*</sup>, where *x* is the sample­ specific mean of the negative binomial distribution used to model the k­mer coverage.
* Genotype filter: Remove genotypes with a genotype posterior probability (GPP) below 0.99.

A BayesTyper callset can be refiltered using `bayesTyperTools filter -v <genotype_output_prefix>.vcf -o <output_prefix> --min-homozygote-genotypes <INT> --min-genotype-posterior <FLOAT> --min-number-of-kmers <FLOAT> --kmer-coverage-file <genotype_output_prefix>_genomic_parameters.txt`

* `<genotype_output_prefix>_genomic_parameters.txt` is produced by `bayesTyper genotype`.

**Important:** No information is lost during filtering. An unfiltered callset (remove all previous filters) can therefore be recreated by using `bayesTyperTools filter -v <genotype_output_prefix>.vcf -o <output_prefix> --min-homozygote-genotypes 0 --min-genotype-posterior 0 --min-number-of-kmers 0 --kmer-coverage-file ""`

**Note:** Independent genotyping units produced by `bayesTyper cluster` can be filtered before concatenation and the filtering workload can hence be distributed across multiple nodes on a cluster.