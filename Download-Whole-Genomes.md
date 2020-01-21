One useful aspect of `geneshot` is the ability to align microbial genes against a collection of whole microbial genomes. This alignment provides some measure of insight into which CAGs can be found in which microbial genomes. By default, `geneshot` will perform analysis using a set of reference genomes compiled from the [NCBI Genome Portal](https://www.ncbi.nlm.nih.gov/genome/browse#!/overview/), but the user also has the option to provide their own set of genomes.

The only two files needed to perform this whole genome alignment are:

  - `--ref_genome_fasta`: A GZIP compressed FASTA with all of the genomes of interest (please, no whitespaces in the header lines)
  - `--ref_genome_csv`: A GZIP compressed CSV (with no header) in which the header of every entry in the FASTA is associated with the name of the genome it came from. The first column is the contig header, and the second column is the genome name.

We have also provided a script to make it easier to download a large number of genomes from NCBI and format them in this way. All you need to do is download a summary table from the [NCBI Genome Portal](https://www.ncbi.nlm.nih.gov/genome/browse#!/overview/) and save it to your computer. Then you can use that file as input for the `make_reference_genomes.nf` script, which you can run in this way:
