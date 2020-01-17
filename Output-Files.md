All output files will be written to the folder specified by `--output`.

 - `qc/`: If the `--savereads` flag is used, all of the preprocessed WGS FASTQ files will be written to this folder.
 - `assembly/<specimen>/`: Folder for each specimen containing the contigs, scaffolds, gene annotations, and logs produced during _de novo_ assembly.
 - `assembly/gene.assembly.metrics.csv.gz`: CSV with information on every gene assembled from every sample, including the contig, position, sequencing depth, and GC content.
 - `ref/genes.fasta.gz`: All deduplicated gene sequences, in GZIP compressed FASTA format.
 - `ref/genes.alleles.tsv.gz`: TSV describing which alleles were grouped together to form deduplicated genes, using the indicated percent identity threshold.
 - `ref/genes.dmnd`: DIAMOND reference database for all of the deduplicated gene sequences.
 - `ref/CAGs.csv.gz`: Two column CSV describing which genes were grouped into which samples. Columns are `CAG` and `gene`, with one row per gene. 
 - `abund/gene.abund.feather`: Abundance of every gene in every sample in [feather format](https://blog.rstudio.com/2016/03/29/feather/). Abundances are calculated as the depth of sequencing for each individual gene, divided by the sum of all depths of sequencing for every gene detected in a sample.
 - `abund/CAG.abund.feather`: Abundance of every CAG in every sample in [feather format](https://blog.rstudio.com/2016/03/29/feather/). Abundances are calculated as the sum of the gene-level abundances (above) over all of the genes contained in a given CAG.
 - `annot/genes.tax.aln.gz`: Compressed TSV with the taxonomic assignment for each gene (DIAMOND output in taxonomic assignment mode).
 - `annot/genes.emapper.annotations.gz`: Compressed TSV with the functional assignment for each gene (eggNOG output).
 - `stats/corncob.results.csv`: CSV with the Corncob results for this dataset.