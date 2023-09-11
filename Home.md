
*Welcome to the metabarcoding_QAQC_pipeline wiki!*

This pipeline was created for the <a href="https://www.ednacollab.org/mmarinedna-about">MURI project</a> to process and do preliminary analysis on eDNA metabarcoding data that was produced using an Illumina MiSeq.  This pipeline can be used to process metabarcoding data not affiliated with the project, but will need some tweaking.  Check out the <a href="https://github.com/MMARINeDNA/metabarcoding_QAQC_pipeline/wiki/I'm-Using-New-Primers:-A-Guide">guide</a> to using this pipeline on primers other an Mifish, Dloop, and C16/C18.

For test data, visit the Zenodo: https://zenodo.org/record/8303276

### Table of Contents:
<a href="https://github.com/MMARINeDNA/metabarcoding_QAQC_pipeline/wiki/Dependencies">Dependencies</a> <br>
<a href="https://github.com/MMARINeDNA/metabarcoding_QAQC_pipeline/wiki/Preparing-Your-Data">Preparing Your Data</a><br>
<a href="https://github.com/MMARINeDNA/metabarcoding_QAQC_pipeline/wiki/Docker-&-Singularity-Image">Docker/Singularity Image</a><br>
<a href="https://github.com/MMARINeDNA/metabarcoding_QAQC_pipeline/wiki/I'm-Using-New-Primers:-A-Guide">I'm Using New Primers: A Guide</a> (under construction)<br>
<a href="https://github.com/MMARINeDNA/metabarcoding_QAQC_pipeline/wiki/Metadata">Metadata</a><br>
<a href="https://github.com/MMARINeDNA/metabarcoding_QAQC_pipeline/wiki/Dada2-Documentation">DADA2 Script Documentation</a><br>
[Preliminary Analysis](https://github.com/MMARINeDNA/metabarcoding_QAQC_pipeline/wiki/Preliminary-Analysis)<br>
<a href="https://github.com/MMARINeDNA/metabarcoding_QAQC_pipeline/wiki/Output-Data">Outputs</a><br>
<a href="https://github.com/MMARINeDNA/metabarcoding_QAQC_pipeline/wiki/Running-The-Pipeline">Running the Pipeline</a><br>

## Overview of Metabarcoding Pipeline:

<p align="center">
<img src="https://github.com/MMARINeDNA/metabarcoding_QAQC_pipeline/blob/main/metadata/pictures/flowchart.png" alt="photo of metadata pipeline" width="400" class="center"/>
</p>

### **Step 1: Input Files** 
Take fastq files from Illumina sequencer and prepare data for pipeline 
### **Step 2: Primer Trimming** 
Use Cutadapt to trim primer sequences off of paired end sequences
### **Step 3: QC, Filtering, and Taxonomic Assignment**
Use DADA2 to perform quality trimming, filtering, paired-read merging, and more data manipulation.  Assign taxonomy using DADA2's naive bayes classifier.
### **Step 4: Preliminary Analysis**
Perform preliminary analysis with pyloseq and quarto.
### **Step 5: Output Files**
Review ouput files.
