To run `geneshot`, you must be able to [describe your input data](#Input-Data), provide additional [metadata](#Metadata), and select your desired [analysis options](#Analysis-Options).

### Input Data

The raw data consumed by `geneshot` is paired-end whole-genome shotgun metagenomic sequencing datasets. To unpack that rather verbose description, the data:

  - Originates from a mixture of microbes
  - DNA has been extracted from that biological specimen
  - Extracted DNA has been randomly fragmented in some way
  - DNA fragments have been sequenced on an Illumina sequencer (or the like)
  - Paired-end reads are available in GZIP-compressed FASTQ format, with one file for the 'forward' reads and another for the 'reverse' reads
  - Optionally, the 'index' barcode reads may be available in a second pair of compressed FASTQ files

In order to process these datasets using `geneshot`, you must make a manifest file which describes the location of every pair of FASTQ files for each biological specimen. This manifest file must be formatted as a CSV (comma-separated values) table, similar to the example below.

|specimen | R1 | R2 | I1 | I2 | etc. |
| ------- | -- | -- | -- | -- | ---  |
| sample1 | <> | <> | <> | <> | <>   |
| sample2 | <> | <> | <> | <> | <>   |
| sample3 | <> | <> | <> | <> | <>   |
| sample4 | <> | <> | <> | <> | <>   |

Each of the values in the `R1` and `R2` columns must be filled in with the [PATH](https://en.wikipedia.org/wiki/Path_(computing)) to the appropriate file. The `I1`, `I2`, and additional columns are optional and not required for `geneshot` to run.

**Note on CSV Files**: When saving tables in CSV format using Microsoft Excel, it is very common for an invisible character called a [carriage return](https://en.wikipedia.org/wiki/Carriage_return) to be silently inserted at the end of every line, which can break some of the downstream processing. To easily fix this, you can use the `dos2unix` function available on most computers. Just run the command `dos2unix MANIFEST.csv` (if your manifest is named 'MANIFEST.csv') and all of the potentially dangerous carriage returns will be removed.

### Metadata

Presumably, you have some additional information about each of the biological samples for which you have performed metagenomic sequencing. We tend to refer to these sample descriptors ('treatment' vs. 'control', etc.) as metadata. You can fill in this additional metadata as additional columns in the manifest described above (instead of 'etc.').

### Running `geneshot` with additional options

Every piece of information that you want to provide to `geneshot` will be in the form of 'flags' which are added to the `nextflow run jgolob/geneshot` command. For example, to add a manifest file using the `--manifest` flag, we would use the command `nextflow run jgolob/geneshot --manifest PATH_TO_MANIFEST.csv`. 

In practice, you will likely end up specifying a large handful of flags with running `geneshot`. For good record keeping, we recommend that you make a small BASH script (typically named `run.sh`) in the folder used for your analysis which contains the command you use to run `geneshot`. That way you don't have to remember all of the flags you used to re-run an analysis, you can just re-run `run.sh`.

A small example run script might look like:

```
nextflow \
    run \
    jgolob/geneshot \
        --manifest microbiome_expt_1.csv \
        --output output/ \
        -w work/ \
        -resume
```

You would then run that script from the command line with the command:
```
bash run.sh
```

#### BASH Script Gottchas

You will notice that the `nextflow run jgolob/nextflow ...` command is written across multiple lines in the BASH script above. This is enabled by the escape character (`\`), which instructs the BASH interpreter to ignore whatever character comes next. In this case, the escape character is escaping a newline, and so BASH treats the entire block of code as a single line. Note that if there were a space *after* the escape, this would fail. So if you are emulating the multi-line format seen above, make sure that you don't include any spaces after the `\`.

### Analysis Options

