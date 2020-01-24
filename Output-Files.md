Once you've run Geneshot, you will want to look at the results. Because Geneshot runs many different types of analyses, you may have to consult this documentation in order to find the element of the results which is most important for your application.

Many of the individual aspects of the results can be found in two formats:

  - A compressed text file in the output directory specified by `--output`
  - A table in the `results.hdf5` file written to the output directory

NOTE: The file format [HDF5](https://support.hdfgroup.org/HDF5/whatishdf5.html) is used to collect all of the results because of its flexible support for combining multiple tabular datasets into a single data object. We have found that the most convenient way to read and write this data format is with the [Python/Pandas library](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.read_hdf.html#pandas.read_hdf).

### Preprocessing

If the `--savereads` flag is used, all of the preprocessed WGS FASTQ files will be written to the `qc/` folder.

### _De novo_ Assembly

All of the contigs, scaffolds, gene annotations, and logs produced during _de novo_ assembly for each specimen will be found in the `assembly/<specimen>/` folder.

A CSV with information on every protein-coding sequence assembled from every sample (operationally termed 'alleles'), including the contig, position, sequencing depth, and GC content will be written to `assembly/allele.assembly.metrics.csv.gz`. This table will also be available in `results.hdf5` under `/abund/allele/assembly`.

### Gene Catalog

All deduplicated gene sequences are written to `ref/genes.fasta.gz` in GZIP compressed FASTA format.

A table in TSV format describing which alleles were grouped together to form deduplicated genes, using the indicated percent identity threshold, will be written to `ref/genes.alleles.tsv.gz`. It will also be available in `results.hdf5` under `/annot/allele/gene`.

The DIAMOND reference database for all of the deduplicated gene sequences will be written to `ref/genes.dmnd`.

### Co-Abundant Gene Groups (CAGs)

A two column CSV describing which genes were grouped into which samples will be written to `ref/CAGs.csv.gz`. Columns are `CAG` and `gene`, with one row per gene. It will also be available in `results.hdf5` under `/annot/gene/cag`.

### Gene Abundance

Abundance of every gene in every sample in [feather format](https://blog.rstudio.com/2016/03/29/feather/) will be written to `abund/gene.abund.feather`. This table will be available in `results.hdf5` under `/abund/gene`. Abundances are calculated as the depth of sequencing for each individual gene, divided by the sum of all depths of sequencing for every gene detected in a sample.

Abundance of every CAG in every sample in [feather format](https://blog.rstudio.com/2016/03/29/feather/) will be written to `abund/CAG.abund.feather`. This table will be available in `results.hdf5` under `/abund/cag`. Abundances are calculated as the sum of the gene-level abundances (above) over all of the genes contained in a given CAG.

### Annotations

The taxonomic assignment for each gene (DIAMOND output in taxonomic assignment mode) in TSV format will be written to `annot/genes.tax.aln.gz`. It will also be available in `results.hdf5` under `/annot/gene/tax`.

The functional assignment for each gene (eggNOG output) in TSV format will be written to `annot/genes.emapper.annotations.gz`. It will also be available in `results.hdf5` under `/annot/gene/eggnog`.

### Statistical Analysis

A CSV with the Corncob results for this dataset will be written to `stats/corncob.results.csv`. It will also be available in `results.hdf5` under `/stats/cag/corncob`.
