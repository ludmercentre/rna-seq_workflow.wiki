The pre-processing steps starts with raw sequencing data (usually in fastq.gz format)

# 1. Pre-Alignment Quality Control:

* Run the [FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/) program on the raw read files. For this one can use a bash command similar to the following:
`fastqc -t 12 raw_data/* -o fastqc_output/raw_data/`