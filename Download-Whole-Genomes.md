One useful aspect of `geneshot` is the ability to align microbial genes against a collection of whole microbial genomes. This alignment provides some measure of insight into which CAGs can be found in which microbial genomes. By default, `geneshot` will perform analysis using a set of reference genomes compiled from the [NCBI Genome Portal](https://www.ncbi.nlm.nih.gov/genome/browse#!/overview/), but the user also has the option to provide their own set of genomes.

The only two files needed to perform this whole genome alignment are:

  - `--ref_genome_fasta`: A GZIP compressed FASTA with all of the genomes of interest (please, no whitespaces in the header lines)
  - `--ref_genome_csv`: A GZIP compressed CSV (with no header) in which the header of every entry in the FASTA is associated with the name of the genome it came from. The first column is the contig header, and the second column is the genome name.

We have also provided a script to make it easier to download a large number of genomes from NCBI and format them in this way. All you need to do is download a summary table from the [NCBI Genome Portal](https://www.ncbi.nlm.nih.gov/genome/browse#!/overview/) and save it to your computer (e.g. `downloaded_genome.csv`). Then you can use that file as input for the `make_reference_genomes.nf` script.
```

    Usage:

    nextflow run jgolob/geneshot/make_reference_genomes <ARGUMENTS>

    Input File:   
    
    The input --manifest file expected by this tool is in the format provided
    by the Genomes portal from NCBI. Specifically, the table is comma-delimited
    and contains a column for GenBank FTP folder as well as "#Organism Name"
    and Assembly.
    
    Required Arguments:
      --manifest            Manifest TSV from the NCBI Genomes portal
      --output              Folder to write output files
      --dbname              Prefix for the output files (default: reference_genomes)

    Output Files:

    All output files will be written to the --output folder. This includes:

      - reference_genomes.fasta.gz: The complete set of references in FASTA format
      - reference_genomes.headers.csv.gz: Table linking contig headers with genome names

    Reference:

      - https://www.ncbi.nlm.nih.gov/genome/browse#!/prokaryotes/
```

You can run the script in this way:

```
nextflow run jgolob/geneshot/make_reference_genomes \
    --manifest downloaded_genome.csv \
    --output reference_genomes/ \
    --dbname DBNAME
```

**NOTE**: We have noticed that sometimes the CSV downloaded from the [NCBI Genome Portal](https://www.ncbi.nlm.nih.gov/genome/browse#!/overview/) is formatted in a difficult way, namely that commas are included inside some of the fields, which makes parsing a bit difficult. If you notice that you are getting odd errors, try opening the CSV with something like Python/Pandas which intelligently handles this formatting, and then remove any of those internal commas. This is a bit of a tricky edge-case, and we apologize in advance if this causes any trouble.