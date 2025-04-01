## Overview of the project
### Goals
The purpose of this study is to identify genes in Enterococci faecium that contribute to survival and growth in human serum, allowing this bacteria to be able to survive and multiply in blood, causing bloodstream infections. 
### Type of sample and data
The data generated in this study includes both genomic and transcriptomic reads, which use biological source samples from a rectal swab of a hospitalized patient, collected during routine surveillance of a vancomycin-resistant Enterococcus faecium E745 outbreak in a nephrology ward of a Dutch hospital in 2000.  The whole genome sequences were obtained through a combination of Illumina HiSeq 100 bp paired-end sequencing, long-read sequencing using the Pacific Biosciences RS II SMRT technology and the MinION system with R7 flowcell chemistry (Oxford Nanopore Technologies). The sequencing reads from the Illumina and Pacific Biosciences platform were stored in FASTQ format, whereas the Nanopore data were recorded in FASTA format.

For the transcriptome profiling, this bacteria was cultured under two different conditions. One set of bacteria was grown in rich medium (brain heart infusion broth) to use as control condition, and the other set was grown in human serum, to simulate the nutrient-limited conditions of bloodstream infections. For this, amplified RNA-seq libraries were prepared after ribosomal RNA depletion using the ScriptSeq Complete Kit (Bacteria), and these were purified which ensures strand-specific library construction. The resulting RNA libraries were purified using AMPure XP System (Beckman Coulter). The RNA-seq data was by sequencing with the Illumina HiSeq 2500 platform to obtain 100 bp paired-end reads, again stored in FASTQ format. 

The transposon insertion sequencing samples were derived from a mariner transposon mutant library, where a mariner transposon carrying a gentamicin resistance marker was randomly inserted across the genome to create a pooled collection of mutants. This library was also cultured under the two conditions, and sequenced using Illumina HiSeq 2500 platform sequencing as single-end reads, and was stored as FASTQ data.


## Pipeline of analyses and softwares
Firstly, Illumina short reads will be evaluated with FastQC v0.12.0 . We will then proceed to the trimming of the reads with Trimmomatic v0.32 , deleting those that do not meet the quality standards and deleting the adapters of the sequencing technologies. In order to evaluate the trimming process, the resulting reads are evaluated once again using FastQC.


The genome will be assembled using the Pacific Biosciences reads, additionally Illumina and Nanopore reads will also be used. In order to do this hybrid assembly, first the PacBio long reads are assembled using the software Canu v2.2, which also does long-read correction and trimming, generating a de novo whole-genome assembly. Then, the Nanopore long reads and the Illumina filtered short reads are assembled with Spades v4.1.0 in order to close possible gaps and polish the PacBio assembly. The resulting genome assembly will be evaluated by Quast v5.3.0. In order to further infer about the correctness of this assembly, closely related species’ genomes will be collected and aligned against our assembled genome with MUMmerplot v4.0.0rc1, in order to compare the synteny between them. Once the genome has been assembled and evaluated, we proceed with its structural and functional annotation with the Prokka v1.14.5 software. 


Besides that, the transcriptome analysis and comparison between both conditions will begin by checking the quality and processing of the RNA-Seq reads with the programs described before. Then, the paired-end reads for each condition will separately be mapped to the assembled final genome using the software BWA v0.7.17. This will allow to identify where in the genome are the coding regions, and also quantifying gene expression to be able to compare between both conditions in a differential expression analysis. Then the number of reads mapped to the different gene features are counted using HTSeq v0.9.1 software, which will then be compared between conditions in a differential expression analysis with DESeq2 v3.8. Lastly, in order to identify genetic variations in the assembled genome, the BCFtools v1.21 software will be used to find the SNPs and indels with the use of the transcriptomic reads.


![Flow chart](https://github.com/user-attachments/assets/3550def1-019b-462f-ae30-d281f3fcdc62)
**Figure 1.** Workflow for genomic and transcriptomic analysis. The pipeline includes: (1) de novo genome assembly, evaluation and annotation; (2) RNA-seq processing (brain heart infusion broth and human serum samples) involving quality control, read alignment, and quantification; and (3) variant analysis.


## Time frame
The final genome assembly and evaluation should be done within a week. Because although the evaluation of the reads and the assembly should not take much time, running the assembler programs takes several hours. After that, the functional and structural annotation along with the synteny comparison can be done in a short time and should not take more than two weeks.


Lastly, the transcriptional analysis with mapping of the reads, counting and differential expression analysis can take up a lot of time, as only HTSeq is estimated to last between 2 to 7 hours. Because of this, this last part should be done in around two weeks.
In order to have enough time to closely analyse the data produced, all software must have been finished at least two weeks before the final deadline.

## Data management plan
The code and the data generated will be kept in different places, while making sure all files have unique and useful names. In order to decrease the data storage that big data files take up, sequences with quality scores and the mapped sequences will be compressed in gunzip files.


The organization of the data will follow this schema:


![data](https://github.com/user-attachments/assets/139d01db-d8e7-48a7-b093-e76914110f64)
**Figure 2.** Directory structure for organizing genomic data analysis, partitioned into three subdirectories: (1) 01_Assembly (filtered Illumina reads, PacBio assembly, hybrid assembly, and evaluation); (2) 02_Annotation_and_other_analysis (genome annotation, synteny comparison, and SNP calling); and (3) 03_Differential_expression (read filtering, mapping, count generation, and gene expression analysis). Subdirectories reflect sequential computational steps for reproducibility and data management.
