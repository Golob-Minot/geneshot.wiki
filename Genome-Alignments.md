One of the ways to gain understanding from the results of a metagenomic
analysis is to compare the assembled sequence information against a
reference database of microbial genomes. With that external database
of genomic sequences which are each thought to correspond to a single
organism, longer contiguous sequences can be used to visualize the
spatial organization of genetic elements which may have only assembled
_de novo_ into smaller fragments. In order to quickly process those
alignments for `geneshot` results, a user may run the 
[**Annotation of Microbial Genomes by Microbiome Association (AMGMA)**](https://github.com/fredhutch/amgma)
pipeline.

The output of AMGMA consists of three files:

- `*.hdf5`: Alignment information in HDF5 format (easily accessed with Python)
- `*.rdb`: Alignment information in RDB format (used for visualization)
- `*.annotations.hdf5`: Additional annotations for each genome (optional)