Here is an overview of the contents in the Metadata folder:
### Taxonomy Database Files
These files are *fasta files* in a format that is compatible with DADA2. The header for each sequence starts with a ">" and has the taxonomic levels separated with a ";".  For example:
```
>Level1;Level2;Level3;Level4;Level5;Level6;
ACCTAGAAAGTCGTAGATCGAAGTTGAAGCATCGCCCGATGATCGTCTGAAGCTGTAGCATGAGTCGATTTTCACATTCAGGGATACCATAGGATAC
>Level1;Level2;Level3;Level4;Level5;
CGCTAGAAAGTCGTAGAAGGCTCGGAGGTTTGAAGCATCGCCCGATGGGATCTCGTTGCTGTAGCATGAGTACGGACATTCAGGGATCATAGGATAC
```
More documentation on DADA2 taxonomic reference data + premade reference databases are located [here](https://benjjneb.github.io/dada2/training.html).

The MURI project has 3 reference databases:
| FASTA Name                                 | Taxa                   | Primer |
|--------------------------------------------|------------------------|--------|
| Cetacean_DL_Baker_NWFSC_NPacflt_root.fasta | cetaceans              | DLoop  |
| MURI_MFU.fasta                             | actinopteri + mammalia | Mifish |
| ceph_C16_sanger.fasta                      | cephalopods            | C16    |


### Primer Data
Many of the scripts in this pipeline pull from a file named **primer_data.csv**.  This file contains information about your primer and parameters for dada2 to infer ASV's.  If you're using primers other than Dloop, Mifish, or C16, you will need to fill out this information for your primer. 
### Sample Primer Data:
| name | locus_shorthand | seq_f                  | primer_length_f | seq_r                       | primer_length_r | F_qual | R_qual | tapestation_amplicon_length_F | tapestation_amplicon_length_R | max_amplicon_length | min_amplicon_length | max_trim | overlap | db_name                          | known_hashes_name   |
|------|-----------------|------------------------|-----------------|-----------------------------|-----------------|--------|--------|-------------------------------|-------------------------------|---------------------|---------------------|----------|---------|----------------------------------|---------------------|
| MFU  | MFU             | GCCGGTAAAACTCGTGCCAGC  | 21              | CATAGTGGGGTATCTAATCCCAGTTTG | 27              | 30     | 30     | 222                           | 222                           | 185                 | 163                 | 100      | 20      | MURI_MFU.fasta                   | MFU_prev_hashes.csv |
| DL   | DL              | TCACCCAAAGCTGRARTTCTA  | 21              | GCGGGTTGCTGGTTTCACG         | 19              | 29     | 20     | 429                           | 429                           | 475                 | 200                 | 450      | 12      | Cetacean_Dloop_Baker_NWFSC.fasta | DL_prev_hashes.csv  |
| C16  | C16             | GACGAGAAGACCCTAWTGAGCT | 22              | AAATTACGCTGTTATCCCT         | 19              | NA     | NA     | 249                           | 249                           | 320                 | NA                  | NA       | NA      | ceph_C16_sanger.fasta            | C16_prev_hashes.csv |


### Guide to Primer Data Fields:
|                               |                                                                                                                                            |
|-------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------|
| name                      | long primer name                                                                                                                           |
| locus_shorthand           | short primer name                                                                                                                          |
| seq_f                     | forward primer sequence                                                                                                                    |
| primer_length_f           | length of the forward primer                                                                                                               |
| seq_r                         | reverse primer sequence                                                                                                                    |
| primer_length_r               | length of the forward primer                                                                                                               |
| F_qual                        | quality to trim to when determining <a href="https://rdrr.io/bioc/dada2/man/filterAndTrim.html">TruncLen</a> (dada2) for forward sequences |
| R_qual                        | quality to trim to when determining <a href="https://rdrr.io/bioc/dada2/man/filterAndTrim.html">TruncLen</a> (dada2) for reverse sequences |
| tapestation_amplicon_length_F | amplicon length of forward reads before sequencing (with primers, adapters, barcodes, etc.)                                                |
| tapestation_amplicon_length_R | amplicon length of reverse reads before sequencing (with primers, adapters, barcodes, etc.)                                                |
| max_amplicon_length           | For filtering by length after merging Forward and reverse reads.  Maximum amplicon length to keep.                                         |
| min_amplicon_length           | For filtering by length after merging Forward and reverse reads.  Minimum amplicon length to keep.                                         |
| max_trim                      | maximum quality to trim to for <a href="https://rdrr.io/bioc/dada2/man/filterAndTrim.html">TruncLen</a> (dada2)                            |
| overlap                       | minimum overlap when merging forward and reverse reads (<a href="https://rdrr.io/bioc/dada2/man/mergePairs.html">minOverlap</a>)           |
| db_name                       | name of taxonomy database to use for the primer                                                                                            |
| known_hashes_name             | name of database of known hashes to use for the primer                                                                                     |


### Sample Metadata File
The sample metadata is located in the **Hake_2019_metadata.csv** file.  Its contents are as follows:
| PopID | sample | sampleID | station | Niskin | depth | drop.sample | field.negative.type | volume | Fluor   | Zymo | date     | year | month | day | transect | lat      | lon         | water.depth | bathy.bottom.depth | bottom.depth.consensus | utm.lon    | utm.lat     | transect.dist.km | control |
|-------|--------|----------|---------|--------|-------|-------------|---------------------|--------|---------|------|----------|------|-------|-----|----------|----------|-------------|-------------|--------------------|------------------------|------------|-------------|------------------|---------|
| 52193 | 1      | 52193-1  | 22-2    | 1      | 50    |             | NA                  | 2.5    | 0.10337 |      | 7/2/2019 | 2019 | 7     | 2   | 22       | 37.89499 | -123.171755 | 95.58       | 94                 | 95.58                  | 949.598947 | 819.8134471 | 28.40638222      | no      |
| 52193 | 2      | 52193-2  | 22-2    | 2      | 50    |             | NA                  | 2.5    | 0.10337 |      | 7/2/2019 | 2019 | 7     | 2   | 22       | 37.89499 | -123.171755 | 95.58       | 94                 | 95.58                  | 949.598947 | 819.8134471 | 28.40638222      | no      |
| 52193 | 3      | 52193-3  | 22-2    | 3      | 25    |             | NA                  | 2.5    | 3.08112 |      | 7/2/2019 | 2019 | 7     | 2   | 22       | 37.89499 | -123.171755 | 95.58       | 94                 | 95.58                  | 949.598947 | 819.8134471 | 28.40638222      | no      |
| 52193 | 4      | 52193-4  | 22-2    | 4      | 25    |             | NA                  | 2.5    | 3.08112 |      | 7/2/2019 | 2019 | 7     | 2   | 22       | 37.89499 | -123.171755 | 95.58       | 94                 | 95.58                  | 949.598947 | 819.8134471 | 28.40638222      | no      |

If you are working with non-MURI data, you can switch this out for any sample metadata that you have.  This information is not used in the data processing portion of the pipeline (Cutadapt and DADA2), but is used in making the preliminary analysis.  This script may need editing for your needs.