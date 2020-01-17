To identify microbial genes, `geneshot` will:

 - perform *de novo* assembly of short reads with [metaSPAdes](https://www.ncbi.nlm.nih.gov/pubmed/28298430), 
 - identify protein-coding sequences with [Prokka](https://github.com/tseemann/prokka), and
 - deduplicate similar gene sequences using [MMseqs2](https://github.com/soedinglab/MMseqs2)

Various flags include:

 - `--phred_offset`: The PHRED offset used by metaSPAdes, default: 33
 - `--centre`: Descriptor required by Prokka, default: 'geneshot'
 - `--min_identity`: Amino acid identity cutoff used by MMseqs2 to combine similar genes, default: 90
 - `--min_coverage`: Length cutoff used by MMseqs2 to combine similar genes, default: 50
