This pipeline requires certain file naming conventions and information from the primer_data.csv file.

## primer_data.csv
Many of the scripts in this pipeline pull from a file named **primer_data.csv**.  This file contains information about your primer and parameters for dada2 to infer ASV's.  If you're using primers other than Dloop, Mifish, or C16, you will need to fill out this information for your primer. 
| name | locus_shorthand | seq_f                  | primer_length_f | seq_r                       | primer_length_r | F_qual | R_qual | tapestation_amplicon_length_F | tapestation_amplicon_length_R | max_amplicon_length | min_amplicon_length | max_trim | overlap | db_name                          | known_hashes_name   |
|------|-----------------|------------------------|-----------------|-----------------------------|-----------------|--------|--------|-------------------------------|-------------------------------|---------------------|---------------------|----------|---------|----------------------------------|---------------------|
| MFU  | MFU             | GCCGGTAAAACTCGTGCCAGC  | 21              | CATAGTGGGGTATCTAATCCCAGTTTG | 27              | 30     | 30     | 222                           | 222                           | 185                 | 163                 | 100      | 20      | MURI_MFU.fasta                   | MFU_prev_hashes.csv |
| DL   | DL              | TCACCCAAAGCTGRARTTCTA  | 21              | GCGGGTTGCTGGTTTCACG         | 19              | 29     | 20     | 429                           | 429                           | 475                 | 200                 | 450      | 12      | Cetacean_Dloop_Baker_NWFSC.fasta | DL_prev_hashes.csv  |
| C16  | C16             | GACGAGAAGACCCTAWTGAGCT | 22              | AAATTACGCTGTTATCCCT         | 19              | NA     | NA     | 249                           | 249                           | 320                 | NA                  | NA       | NA      | ceph_C16_sanger.fasta            | C16_prev_hashes.csv |

**explanation for each column here!**


## Sample Naming Conventions
The cutadapt portion of the metabarcoding pipeline (primer_trimming.sh) is dependant on 

<p style="text-align:center;"><img src="https://github.com/MMARINeDNA/metabarcoding_QAQC_pipeline/blob/main/metadata/pictures/file_structure.png" alt="photo of filesystem" width="500" class="center"/></p>

