If you're using primers other than Mifish, DLoop, or C16, you will need to prepare the pipeline to recieve your data.  Below is a checklist of steps for if you're using new primers:

1. Fill out a new row in [primer_data.csv](https://github.com/MMARINeDNA/metabarcoding_QAQC_pipeline/wiki/Preliminary-Analysis)
2. Make sure your .fastq files are named using the correct [naming conventions](https://github.com/MMARINeDNA/metabarcoding_QAQC_pipeline/wiki/Preparing-Your-Data#sample-naming-conventions)
3. Put your primer's [taxonomy reference database](https://github.com/MMARINeDNA/metabarcoding_QAQC_pipeline/wiki/Metadata#taxonomy-database-files) in the metadata folder
4. Add primer's sequences to the [primer_trimming.sh ](https://github.com/MMARINeDNA/metabarcoding_QAQC_pipeline/wiki/Primer-Trimming)script