1. [What Is NanoTRF?](#nanoTRF)
1. [What Is NanoTRF for?](#nanoTRF_for)



## <a name="nanoTRF"></a>What is nanoTRF?

NanoTRF: a pipeline for de novo identification and sequence assembly of high-copy tandem repeats in raw Oxford Nanopore plant DNA sequencing data, to calculate TRs copy number variation and assembly consensus sequences for further analyses (e.g. FISH).

NanoTRF-based TRs search and reconstruction of the consensus sequences has 9 main steps:

preparation read for the following analysis - converting FASTQ format into FASTA (if input file in FASTQ format) - module read_preparation
tandem repeat detection - module run_TideHunter
searching for the similarity in previously identifying on the 1st step tandem repeats - module run_BLAST
clustering repeat sequences - module Louv_clustering
selection of the high-copy TRs - module FiltRep
producing consensus sequences (5) - module Consensus_Assembly
searching for the location and display TRs in sequences - module Run_TRF
re-clustering obtained TRs pattern - module Reclustering
removing unnecessary large files and directories from working directory - module Delete_dir