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

### Metadata

Presumably, you have some additional information about each of the biological samples for which you have performed metagenomic sequencing. We tend to refer to these sample descriptors ('treatment' vs. 'control', etc.) as metadata. You can fill in this additional metadata as additional columns in the manifest described above (instead of 'etc.'.

### Analysis Options

