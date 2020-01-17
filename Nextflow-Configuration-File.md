The argument `~/nextflow.config` refers to the 
[Nextflow configuration file](https://www.nextflow.io/docs/latest/config.html) 
which is typically created when first 
[installing and setting up Nextflow](https://www.nextflow.io/docs/latest/getstarted.html#installation). 
This is the file that you will use to set up 
[execution on AWS](https://www.nextflow.io/docs/latest/config.html#config-aws), for example.

We have provided an example configuration file in the [geneshot repository](https://github.com/jgolob/geneshot), which you can use as-is, or more likely modify to match your best configuration.

Most importantly, look to the `withLabel` sections to specify the `cpus` and `memory` which you would like to request for each of the different types of jobs.