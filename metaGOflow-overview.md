Welcome to the metaGOflow wiki!

metaGOflow supports:
* the fast inference of taxonomic profiles from shotgun metagenomics data based on rRNA genes and their mOTUs
* the functional annotation of the raw reads
* theis assembly using the MEGAHIT algorithm

![metagoworkflow_svg](https://raw.githubusercontent.com/emo-bon/pipeline-v5/develop/workflows/gos_wf.svg)


## Input 

metaGOflow's main input files are: 
* forward and reverse `.fastq` files of shotgun metagenomics data, that can be either local or retrieved through an ENA run accession number, and 
* the `config.yml` file, where the user provides all the necessary parameter values for the workflow to run. 


### metaGOflow arguments

| argument  | description |
|-----------|:------:|
| -n | (Optional) Defines the prefix of the output file (e.g. a sample ID) |
| -s | (Optional) Running `metaGOflow` using Singularity rather than Docker (default) |
| -d | (Required) Defines the output folder name |
| -f | (Required) The path of the `.gz` file containing the forward reads |
| -r | (Required) The path of the `.gz` file containing the reverse reads |     |


### The `config.yml` file

### Raw data `.fastq`



## Output

The output files of a metaGOflow run depend on which steps are to be performed. 


## Provenance


