To read up on snakemake modules please visit [snakemake.readthedocs.io](https://snakemake.readthedocs.io/en/stable/snakefiles/modularization.html#modules).

Start by either creating a new pipeline using [hydra-genetics create-module](https://github.com/hydra-genetics/.github/wiki/Create-a-hydra-genetics-pipeline-module-or-rule#create-project) or enter a existing pipeline/module. 

# Combined modules to create a simple pipeline

## Import modules
To for example use the [prealignment](https://github.com/hydra-genetics/prealignment) and the [alignment](https://github.com/hydra-genetics/alignment) module 

```python
__author__ = "Patrik Smeds"
__copyright__ = "Copyright 2021, Patrik Smeds"
__email__ = "patrik.smeds@scilifelab.uu.se"
__license__ = "GPL-3"


include: "rules/common.smk"

report: "report/workflow.rst"

rule all:
    input:
        unpack(compile_output_list),

# Include module
module prealignment:
   # Path/location of snakefile
   snakefile: github("hydra-genetics/prealignment", path="workflow/Snakefile", tag="develop")
   # Forward import config file to module
   config: config

# Specify which rules that will be imported, in this case all rules
use rule * from prealignment as module_*

# Specify which rules that will be imported, in this case all rules
module alignment:
   # Path/location of snakefile
   snakefile: github("hydra-genetics/alignment", path="workflow/Snakefile", tag="develop")
   # Forward import config file to module
   config: config

# Specify which rules that will be imported, in this case all rules
use rule * from alignment as module_*

```
## Set expected output

Update workflow/rule/common.smk to what is expected as output
```python
def compile_output_list(wildcards: snakemake.io.Wildcards):
    return [
        "alignment/merge_bam/%s_%s.bam" % (sample, type)
        for sample in get_samples(samples)
        for type in get_unit_types(units, sample)
    ]

```

## Create config file
Since you now have combine two modules you need to make sure that your config.yaml contains at least the required fields defined in the schemas.

```yaml
---
  
 resources: "resources.yaml"
 samples: "samples.tsv"
 units: "units.tsv"

 trimmer_software: "fastp"
 
 # Required by both
 default_container: "docker://hydragenetics/common:0.0.1"

 # Required by bwa_mem
 reference:
   fasta: "/data/ref_genomes/hg19/bwa/BWA_0.7.10_refseq/hg19.with.mt.fasta"
   dict: "/data/ref_genomes/hg19/bwa/BWA_0.7.10_refseq/hg19.with.mt.fasta.dict"
   fna: "/data/ref_genomes/hg19/bwa/BWA_0.7.10_refseq/hg19.with.mt.fasta.fna"
   amb: "/data/ref_genomes/hg19/bwa/BWA_0.7.10_refseq/hg19.with.mt.fasta.amb"
   ann: "/data/ref_genomes/hg19/bwa/BWA_0.7.10_refseq/hg19.with.mt.fasta.ann"
   bwt: "/data/ref_genomes/hg19/bwa/BWA_0.7.10_refseq/hg19.with.mt.fasta.bwt"
   fai: "/data/ref_genomes/hg19/bwa/BWA_0.7.10_refseq/hg19.with.mt.fasta.fai"
   pac: "/data/ref_genomes/hg19/bwa/BWA_0.7.10_refseq/hg19.with.mt.fasta.pac"
   sa: "/data/ref_genomes/hg19/bwa/BWA_0.7.10_refseq/hg19.with.mt.fasta.sa"

 bwa_mem:
    container: "docker://hydragenetics/bwa_mem:0.7.17"

 fastp_pe:
   container: "docker://hydragenetics/fastp:0.20.1"
```

If any required settings are missing you will notified. If you remove the fasta entry from the config.yaml that we just created you will be meet by the following error when you try to run my pipeline.
```bash
WorkflowError:
Error validating config file.
ValidationError: 'fasta' is a required property
```

## Run the pipeline
Running the pipeline
```bash
# Run our new pipeline locally
# with conda
snakemake -c 2 --use-conda -s workflow/Snakefile
# with singularity
snakemake -c 2 --use-singularirty -s workflow/Snakefile
```

## Modify output for rule
Modifying input or output of rules in a module is possible and could be usefully when 
- you want to combine different modules 
- you want to combine your own rules with imported modules.
- you are just not happy with output folder of a module.

here's an example where we change output, log and message for merge_bam
```python
# vim: syntax=python tabstop=4 expandtab
# coding: utf-8

__author__ = "Patrik Smeds"
__copyright__ = "Copyright 2021, Patrik Smeds"
__email__ = "patrik.smeds@scilifelab.uu.se"
__license__ = "GPL-3"


include: "rules/common.smk"

report: "report/workflow.rst"

module prealignment:
    snakefile: github("hydra-genetics/prealignment", path="workflow/Snakefile", tag="resources-settings")
    config: config

use rule * from prealignment as module_*

module alignment:
    snakefile: github("hydra-genetics/alignment", path="workflow/Snakefile", tag="develop")
    config: config

use rule * from alignment as module_*

use rule merge_bam from alignment as module_updated_merge_bam with:
    output:
        bam="map/{sample}_{type}.bam",
    log:
        "map/{sample}_{type}.log",
    message:
        "merge_bam: Merge bam into map/{wildcards.sample}_{wildcards.type}.bam"

```
Running the pipeline
```bash
# Run our new pipeline locally
# with conda
snakemake --profile -c 2 --use-conda -s workflow/Snakefile  map/VAL-09_T.bam
# with singularity
snakemake --profile  -c 2 --use-singularirty -s workflow/Snakefile  map/VAL-09_T.bam
```


## Modify input
Let us skip the prealignment step and start alignment without modifying our fastq-files (we use units.tsv as input). This will require us to modify input for the alignment rule since default is to look for data in prealignment/merged.


```python
# vim: syntax=python tabstop=4 expandtab
# coding: utf-8

__author__ = "Patrik Smeds"
__copyright__ = "Copyright 2021, Patrik Smeds"
__email__ = "patrik.smeds@scilifelab.uu.se"
__license__ = "GPL-3"


include: "rules/common.smk"

report: "report/workflow.rst"



module alignment:
    snakefile: github("hydra-genetics/alignment", path="workflow/Snakefile", tag="develop")
    config: config

use rule * from alignment as module_*

def fastq_files(wildcards):
    u = get_units(units,wildcards)[0]
    return [u.fastq1, u.fastq2]

use rule bwa_mem from alignment as module_update_bwa_mem with:
    input:
        reads=lambda wildcards: fastq_files(wildcards)

use rule merge_bam from alignment as module_updated_merge_bam with:
    output:
        bam="map/{sample}_{type}.bam",
    log:
        "map/{sample}_{type}.log",
    message:
        "merge_bam: Merge bam into map/{wildcards.sample}_{wildcards.type}.bam"

```
Running the pipeline
```bash
# Run our new pipeline locally
# with conda
snakemake --profile -c 2 --use-conda -s workflow/Snakefile  map/VAL-09_T.bam
# with singularity
snakemake --profile  -c 2 --use-singularirty -s workflow/Snakefile  map/VAL-09_T.bam
```



