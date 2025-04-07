# Genome assembly

## Illumina reads quality check and pre-processing
As the first step, the quality of raw short reads obatined from Illumina will be assesed and compared to its quality after trimming using Trimmomatic. When analyzing the resulting metrics and scores it was found that these were identical between the raw and after trimming reads, and it was shown that there was no adapter content in the raw reads as shown in figure 1. This indicates that the raw reads used have already been processed and therefore do not need the trimming process with Trimmomatic.

<img src="https://github.com/user-attachments/assets/af0a8e95-7207-49a7-9814-ce167a958c11" alt="base statistics" width="400"/>
<img src="https://github.com/user-attachments/assets/9b51bc9a-5fea-49df-9fd6-4bdba2106042" alt="per_base_sequence quality" width="400"/>
<img src="https://github.com/user-attachments/assets/a7d5ff7e-f693-46d6-9768-886500038d26" alt="adapter_content" width="400"/>

**Figure 1.** Quality check results, common for all analysed reads: (1) Base statistics; (2) Per base sequence quality; (3) Adapter content

## PacBio and hybrid assembly
The assembly of the long reads obtained through PacBio were corrected, trimmed and assembled using the software Canu v2.2, generating a _de novo_ whole-genome assembly. For the hybrid assembly, as discussed before, raw Illumina reads were already pre-processed and clean, so these ones were the ones used for the assembly. These reads were combined with the Nanopore long reads and assembled using the software Spades v4.1.0. 

## Assembly evaluation




---------------------------------------
---------------------------------------
---------------------------------------
---------------------------------------
The resulting genomes assemblies will be evaluated by Quast v5.3.0, and compared to each other in other to decide which one yields the best results and will be used for downstream analyses.
The choice between the Canu (PacBio) and SPAdes (hybrid) assemblies depends on the specific goals of the analysis. The Canu assembly excels in chromosomal completeness and contiguity, with a near-perfect reconstruction of the 2.76 Mbp chromosome (N50 = 2.76 Mbp), closely matching the reference genome described in Zhang et al. (2017). This makes it ideal for studying chromosomal features such as the serum-induced purine biosynthesis cluster or the esp pathogenicity island critical for virulence. However, Canu likely misses plasmid sequences, as its 9 contigs fall short of the reference’s 7 replicons (1 chromosome + 6 plasmids), potentially omitting plasmid-borne antibiotic resistance genes like vanA or dfrG. In contrast, the SPAdes hybrid assembly, while more fragmented (27 contigs, N50 = 279 kbp), may better capture plasmid content due to its higher contig count, though plasmids remain unresolved. For functional studies of chromosomal genes (e.g., Tn-seq validation of pyrK_2 or manY_2), Canu’s chromosome is superior. However, for plasmid characterization, SPAdes provides a starting point despite fragmentation. To achieve a reference-grade genome, combining long-read data (Canu) with hybrid scaffolding (SPAdes) or using tools like Unicycler would bridge gaps, ensuring both chromosomal accuracy and plasmid recovery, as demonstrated in the original study’s closed genome.