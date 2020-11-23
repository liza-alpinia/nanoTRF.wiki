Welcome to the nanoTRF wiki!

**What is nanoTRF?**

NanoTRF: a pipeline for *de novo* identification and sequence assembly of high-copy tandem repeats in raw Oxford Nanopore plant DNA sequencing data, to calculate TRs copy number variation and assembly consensus sequences for further analyses (e.g. FISH). 

NanoTRF-based TRs search and reconstruction of the consensus sequences has 9 main steps: 
1. preparation read for the following analysis - converting FASTQ format into FASTA (if input file in FASTQ format) - module read_preparation
2. tandem repeat detection - module run_TideHunter
3. searching for the similarity in previously identifying on the 1st step tandem repeats  - module run_BLAST
4. clustering repeat sequences - module Louv_clustering
5. selection of the high-copy TRs  - module FiltRep
6. producing consensus sequences (5) - module Consensus_Assembly
7. searching for the location and display TRs in sequences  - module Run_TRF
8. re-clustering obtained TRs pattern - module Reclustering
9. removing unnecessary large files and directories from working directory - module Delete_dir

