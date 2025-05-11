## Genome assembly

### Illumina reads quality check and pre-processing
As the initial step, the quality of raw short reads obtined from Illumina will be assesed and compared to its quality after trimming using Trimmomatic, which is a tool for adapter removal and quality filtering. After analyzing the results, no significant differences were observed in terms of quality scores or metrics between the raw and trimmed reads, and additionally, there was no detectable adapter contamination, as confirmed by the FastQC report shown in Figure 1. The initial step for assembling the genome of _Enterococcus faecium_ involved assessing the quality of the raw Illumina short reads. This was achieved by comparing quality metrics from the raw reads and after trimming using Trimmomatic, which is a tool for adapter removal and quality filtering.  These results indicate that the Illumina raw reads had already undergone pre-processing, and therefore did not require further trimming or adapter removal for downstream analyses.

![preprocessing_images](https://github.com/user-attachments/assets/d58e5cdc-bf9a-46c5-b966-e3ba96d7b319)
**Figure 1.** Quality check results, common for all analysed reads: (1) Base statistics; (2) Per base sequence quality; (3) Adapter content

### PacBio and hybrid assembly


For the next step to reconstruct the _Enterococcus faecium_ genome, two complementary assembly strategies were employed: a long-read assembly using PacBio reads, and a hybrid assembly combining Illumina and Oxford Nanopore reads. For the long-read assembly, raw PacBio reads were corrected, trimmed, and assembled using Canu, which enabled the generation of a high-contiguity _de novo_ genome assembly. In parallel, a hybrid assembly was performed using SPAdes with Illumina short reads in combination with Nanopore long reads.
As discussed before, raw Illumina reads were already pre-processed and clean, so these ones were the ones used for the assembly.


### Assembly evaluation

Both genome assemblies were evaluated using the software QUAST, a tool that measures assembly statistics such as N50, total length, and number of contigs. The long-read assembly generated with Canu resulted in a total of nine contigs, which is similarly close to that reported in the reference study by Zhang et al. (2017), which identified seven contigs (six plasmids and one chromosomal sequence). In contrast, the hybrid assembly produced 79 contigs which can be associated with an inability of the assembler for closing gaps between contigs and therefore, producing a fragmented genome.
Notably, the chromosomal sequence within the hybrid assembly appears highly fragmented, with the longest contig measuring only 550,349 nucleotides, which issignificantly shorter than the full chromosomal length of 2,765,010 nucleotides. However, the PacBio assembly resulted in a total length of 2,763,567 nucleotides, suggesting that the chromosome was nearly completely reconstructed. Therefore, the Canu assembly demonstrates the overall best results in contiguity and completeness, and will be used for downstream analyses like SNP calling and functional studies.


**Table 1.** Statistics about reference assembly and obatined assemblies
|  | Reference | PacBio Assembly | Hybrid Assembly |
|--|-----------|-----------------|-----------------|
| Number of contigs | 7 (6 plasmids + 1 chromosome) | 9 | 79 |
| Largest contig | 2,765,010 (chromosome sequence) | 2,763,567 | 550,349 |


## Annotation

![annotation_artemis](https://github.com/user-attachments/assets/58402b23-1386-4488-a61e-89de8f41caf7)

**Figure 2.** Artemis view of the Prokka‐annotated Canu assembly of _Enterococcus faecium_ E745.

The Canu assembly (9 contigs, 3.14 Mbp total) was annotated using Prokka v1.45-5b58020 and visualized in Artemis, allowing visual inspection of predicted features and sequence context. Prokka identified 3118 coding sequences (CDS), 18 rRNAs, 70 tRNAs, and a single tmRNA across the nine contigs. In Artemis, these CDS annotations appear along the genome with interspersed rRNA operons, numerous tRNA loci, and the lone tmRNA gene required for trans‐translation, reflecting the typical gene density for an _E. faecium_. The distribution and number of RNAs are consistent with those observed in *E. faecium* genomes, confirming that our assembly captures both the protein‐coding regions and essential noncoding RNA elements with high accuracy and structural integrity.

![mummer](https://github.com/user-attachments/assets/0e34beb5-7040-4af7-a02e-3261c6d61808)

**Figure 3.** Whole‐genome alignment of _E. faecium_ strain E745 (Canu-assembled PacBio contigs) againstthe strain SRR24 (GCF_009734005.1), visualized by MUMmerplot. Forward matches are shown in blue and inverted matches in red. 

The synteny between our PacBio‐derived long‐read assembly of _E. faecium_ and the published genome of strain SRR24 (NCBI accession) was analysed using MUMmerplot v4.0.0rc1. The resulting plot displays two diagonal blue lines and two diagonal red lines. The direct alignments with the same orientation between both genomes are represented through the forward diagonal blue lines, and correspond to highly conserved regions between both strains. The fact that the line is broken and dispersed instead of a single continuous diagonal line probably accounts for the fact that the contigs produced during the assembly were not circularized and instead the genome shows as multiple linear pieces.
However, an inverted red line can also be seen, which would indicate inversions between the sequences because of biological differences between both strains or could also be caused by an incomplete or incorrect assembly. Meanwhile, the scattered red and blue dots  throughout the whole plot suggest small variations, such as insertions or deletions, between strains or a fragmented assembly.

### Variant calling

| Total variants | 263 |
| -------------- | --- |
| SNPs | 37 |
| Indels | 226 |

## Transcriptome analysis
### RNA reads quality check and pre-processing

The methodology and softwares used for the quality check and processing of the reads, for both the brain heart infusion broth and the serum samples, is identical to the one used for the genomic reads. Trimmomatic was used to trim Illumina sequencing adapters and deleting low quality and short reads, while FastQC was used to analyse the quality of those reads before and after the filtering. 

![RNA_processing_stats](https://github.com/user-attachments/assets/09ac76f7-9e95-4947-843e-8956dfb6a68e)

**Figure 4.** Quality check results

Across the quality reports of different reads both from serum and brain heart infusionbroth, there is little difference between the pre- and post-trimming quality metrics, including per-base sequence quality and adapter content. While there is a small decrease in the total number of sequences, likely due to the removal of a few low-quality or short reads, the overall consistency in quality profiles indicates that additional trimming may not be necessary for these datasets, as they likely were already preprocessed.

### Mapping, sorting and indexing of reads

To infer about how _E. faecium_ expresses different transcripts between a rich medium (BHI) to human serum, a differential expression analysis was performed using DESeq2. In order to achieve this, RNA-seq reads from both these mediums were mapped against the indexed annotated reference genome using the BWA software, which then were sorted and indexed using SAMtools. Raw gene‐level counts were obtained with HTSeq‐count against the Prokka‐annotated Canu assembly, which tabulated the number of sequencing reads mapping to each annotated feature. 

Mapping statistics for the three serum RNA-Seq replicates showed high alignment rates, with 98.25–98.35% of total reads successfully mapping back to the assembled E. faecium genome. Additionally, over 96% of reads were properly paired, indicating high-quality library preparation and a well-assembled reference genome. The low number of singleton and discordant mappings further supports the assembly's structural accuracy. Minimal variation between replicates suggests consistent sequencing quality and reproducibility, providing a solid foundation for downstream differential expression analysis and genome-wide interpretation of transcriptional responses in serum.

The BH samples exhibited highly consistent and elevated mapping rates, with 98.59–98.65% of reads aligning back to the assembled E. faecium genome, and over 96.7% properly paired in all replicates. These values are marginally higher than those observed for the Serum condition, which ranged from 98.25% to 98.35% mapped and 96.07–96.39% properly paired. While both conditions reflect a high degree of read recovery and minimal technical noise, the slight increase in BH mapping may reflect differences in transcriptional activity, complexity, or rRNA content between rich medium and serum-grown cells. Additionally, the reduced variance across the BH samples suggests that growth in rich medium results in more stable and uniform expression profiles, whereas serum exposure may introduce more transcriptional diversity or stress-related responses that slightly affect mapping behavior. Nonetheless, both conditions yield high-quality data, reinforcing the robustness of the genome assembly and read alignment strategy.

**Table 2.** Smth

| Sample | Condition | Total reads | Mapped reads | Percentage mapped |
| ------ | --------- | ----------- | ------------ | ----------------- |
| ERR1797969 | Serum | 26,141,126 | 25,715,169 | 98.25% |
| ERR1797970 | Serum | 29,422,980 | 28,938,864 | 98.35% |
| ERR1797971 | Serum | 28,111,999 | 27,633,008 | 98.30% |
| ERR1797972 | BH | 27,538,352 | 27,149,180 | 98.59% |
| ERR1797973 | BH | 27,418,670 | 27,048,916 | 98.65% |
| ERR1797974 | BH | 24,849,674 | 24,510,716 | 98.64% |

The coverage results across all BH and Serum samples show consistently high genome coverage, especially for the main chromosomal contig (tig00000001), which maintains ~96–97% coverage and average depths ranging from ~708x to ~938x. Most plasmid-like contigs (e.g., tig00000002, tig00000005) also show strong and consistent coverage across replicates, with high mean depths and >95% base coverage. However, smaller contigs such as tig00000004, tig00000006, and tig00000009 show lower coverage, both in percentage and depth, and tend to fluctuate more between samples.

**Table 3.** 

| Sample        | Mapped Reads  | Chr Coverage (%) | Chr Mean Depth | Plasmid5 Coverage (%) | Plasmid5 Mean Depth |
|---------------|----------------|------------------|----------------|------------------------|----------------------|
| ERR1797969    | 25,715,169     | 95.91            | 708.5          | 98.09                 | 1118.1               |
| ERR1797970    | 28,938,864     | 96.73            | 808.2          | 98.87                 | 1389.5               |
| ERR1797971    | 27,633,008     | 96.35            | 757.6          | 98.42                 | 1250.1               |
| ERR1797972    | 27,149,180     | 97.29            | 936.1          | 98.76                 | 350.2                |
| ERR1797973    | 27,048,916     | 97.34            | 938.0          | 98.96                 | 339.9                |
| ERR1797974    | 24,510,716     | 97.21            | 847.7          | 98.82                 | 301.9                |


### Differential Expression Analysis

The resulting matrices were imported into a DESeq2 object with experimental condition (“BH” vs. “Serum”) as the design factor, and were normalized for differences in library size, estimate dispersion, for finally testing to identify genes with statistically significant changes in expression between conditions.  The end result is a list of genes ranked by their fold‐change and adjusted p‐value, representing the transcriptional response of _E. faecium_ to growth in human serum; which was visualized using a volcano plot (Figure 5).

![Diff_expression](https://github.com/user-attachments/assets/5611bfa6-12b8-4a6b-8d35-45b8812229f3)
**Figure 5.** Volcano plot 

The identified upregulated genes in serum, which show a large magnitude changes (|Log₂FC| ≥ 1) and strong statistical support (adjusted p-value < 0.05), match with those mentioned in the reference article, and which are involved in nucleotide biosynthesis and carbohydrate uptake like purS, purQ, purC, purL, purF and purM. Therefore, we can assume that these genes upregulated in serum are metabolic pathways essential for bloodstream survival and potential targets for anti-infective development.

**Table 2.** Genes differentialy expressed

| ID | Gene Name | log2FoldChange | lfcSE | stat | pvalue | padj |
| --- | -------- | -------------- | ----- | ---- | ------ | ---- |
| PACBIO_00588 | purS | 3588.63 | -9.39486 | 0.255370 | -36.7892 |2.75093e-296 | 4.77993e-295 |
| PACBIO_00587 | purQ | 15399.58 | -9.14062 | 0.502147 | -18.2031 | 4.87933e-74 | 2.45272e-73 |
| PACBIO_00589 | purC | 18405.36 | -9.01151 | 0.389743 | -23.1216 | 2.80499e-118 | 1.97929e-117 |
| PACBIO_00586 | purL | 54683.63 | -8.91346 | 0.442432 | -20.1465 | 2.88865e-90 | 1.63527e-89 |
| PACBIO_00585 | purF | 24681.93 | -8.77739 | 0.330169 | -26.5846 | 1.02365e-155 | 8.81692e-155 |
| PACBIO_00584 | purM | 22610.64 | -8.40928 | 0.244810 | -34.3503 | 1.39434e-258 | 2.06472e-257 |
