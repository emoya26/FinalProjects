## Human Variant Calling Pipeline Overview
# Objective
This project aligns human genome sequence reads to a reference genome, calls variants, and utilizes quality scores to differentiate what ones are more likely to be real versus the result of an error (i.e. because of a mistake in sequencing or technological issues)

# Requirements
- Need to have access to Google Colab
- Download these: bwa, samtools, bcftools, gdown, pandas, numpy, and matplotlib
- Download this data: HumanWGS.SUBSET.R1.fastq, HumanWGS.SUBSET.R2.fastq, and Human38.tar.gz; this will be though Google Drive

# Pipeline
FASTQ -> BWA-MEM -> SAMtools -> BCFtools -> pandas -> CSVs -> plot

1. Install required tools using !apt install
2. Download the data referenced in the requirements using !gdown
3. Unpack the reference sequenceusing !tar
4. Align using !bwa mem which outputs Human.sam
5. Filter, sort and index to keep alignments with mapping quality of at least 12, then sort, index and run !flagstat after having used samtools
6. Call variants with bcftools mpileup and bcftools call with the output of Human.Variants.vcf.gz
7. Make a table by exporting position, alleles, quality (QUAL), depth (DP) and genotype into pandas
8. Quality filter by keeping variants with QUAL above the 80th percentile.
9. Chromosome subset (chromosomes 1–9) which is taken from all variants, not the quantile filtered set
10. Create a histogram of QUAL scores using numpy
11. Export the CSVs and the histogram!

# Run my results
Open Project_Final_Notebook.ipynb in Google Colab in this repository -> 'run all'
