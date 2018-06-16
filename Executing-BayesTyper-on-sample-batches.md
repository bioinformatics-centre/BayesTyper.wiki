It is currently only possible to run *BayesTyper* on 30 samples at the time. Hence, to run on more samples:
1. Generate a set of variant candidates across all samples
2. Run *BayesTyper* on batches of 30 samples using variant candidates from **all** samples as variant input
3. Combine the results using `bcftools merge --filter-logic x --info-rules ACP:max <bayestyper_batch_1.vcf.gz> <bayestyper_batch_2.vcf.gz>` to merge the batch vcf files