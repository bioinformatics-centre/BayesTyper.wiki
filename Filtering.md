The `BayesTyper genotype` procedure applies four ‘hard’ filters by default: 
* Variant­ filter: Remove variants with only heterozygote genotypes 
* Genotype filter: Remove genotypes containing alleles with fewer than one sampled k­mer (NAK)
* Remove genotypes containing alleles with a fraction of observed (non­ zero coverage) k­mers (FAK) below 1-e<sup>-0.275</sup> *x*, where *x* is the sample­ specific mean of the negative binomial distribution used to model the k­mer coverage
* Remove genotypes with a genotype posterior probability below 0.99

A BayesTyper callset can be refiltered using `bayesTyperTools filter -o <output_prefix> -v <bayestyper_calls>.vcf -g <ref_build>_canon.fa -d <ref_build>_decoy.fa --kmer-coverage-filename integrated_calls_kmer_coverage_estimates.txt --min-number-of-homozygote <INT> --min-number-of-kmers <INT> --min-genotype-posterior <FLOAT>`

**Tip:** Independent genotyping units produced by `BayesTyper cluster` can be filtered before concatenation and the filtering workload can hence be distributed across multiple nodes on a cluster.