## Genome assembly

### Illumina reads quality check and pre-processing

Before producing a genome assembly of the genome of _Enterococcus faecium_ with the Illumina reads, an assesment of the quality of the raw reads and a comparison with the quality of the processed reads is carried out.
In order to pre-process the reads of interest, the software Trimmomatic v0.32 was used,  which is a tool that through a series of steps removes sequencing adapters, performs a sliding window trimming, cuts bases off the starts and ends of the reads if they do not match the minimum quality, crop the lenght to a specified number of bases, and delete them if their lenght is below the minimum. This tool is able to convert the quality scores to both Phred-33 and Phred-64. Then, quality metrics from the raw reads and the pre-processed reads were extracted through the software FastQC v0.12.0, which returns a report that contains various result sections for each FastQC module:

* **Basic Statistics**: Showcases simple information about the sample like the name, type of quality score encoding, total number of reads, read length and GC content.

* **Per base sequence quality**: Produces a box-and-whisker plot, which shows the aggregated quality score statistics at each position along all reads in the file. The expected output show show a line that stays above Q28, within the green zone.

* **Per Tile Sequence Quality**: Plots the deviation from the average quality scores from each tile, in order to analyze if there was a loss in quality associated with only one part of the flowcell. This section is only shown if the Illumina library retains its original sequence identifiers.

* **Per sequence quality scores**: Returns a plot of the total number of reads against the average quality score over full length of that read. The expected distribution of the average read quality if the quality is good should be tight in the upper range of the plot.

* **Per base sequence content**: Reports a plot with the percent of bases called for each nucleotides at each position across all reads in the file, which should keep a similar proportion between the percentage of adenine and thymine, and between the percentage of cytosine and guanine.

* **Per sequence GC content**: Displays a plot of the number of reads against the GC percentage per read.  For whole-genome sequencing, this should resemble a normal distribution centered around the organism’s average GC content. RNA-Seq data, however, may show deviations due to varying transcript GC content, and slight warnings can be considered acceptable.

* **Per base N content**: Returns the percent of bases at each position or bin with no base call, should not show any part of the curve above zero if there is no problem.

* **Sequence Duplication Levels**:  Indicates the proportion of reads that are present a given number of times across the dataset. High duplication levels may result from PCR amplification or naturally high expression levels in RNA-Seq, while high levels of duplication is concerning in DNA-Seq.

* **Overrepresented Sequences**: Lists sequences appearing more frequently than expected (≥ 0.1% of reads). DNA-Seq should ideally show no such sequences, RNA-Seq often includes highly abundant transcripts or residual adapter content.

* **Adapter Content**:  Plots the fraction of adapter sequences within reads. Ideally, adapters should be absent, but read-through into adapters can occur with short inserts, which is more likely in RNA-Seq libraries.

* **Kmer Content**: Measures overrepresented short nucleotide sequences (kmers) at specific positions within reads. An even distribution is what is expected, but RNA-Seq data may naturally contain biased kmers due to highly expressed transcripts. 

The FastQC reports were obtained for the raw reads and for the processed reads from Trimmomatic. All the reads showed a great consistency in all metrics, so a single explanation for all samples will be given. The per base sequence quality for the forward and the reverse reads, which indicates that the aggregated quality score statistics for all reads are good. All plots from the per tile sequence quality section showed only cold colours, indicating that quality is above the average for that base in the run. The per sequence quality score analysis shows that the average quality of the reads is above Q30, which indicates that the data has a good quality. The per base sequence content plots show that the proportions of all bases remain stable accross the read, with T and A having similar percentages, and C and G having similar percentages too. The GC content distribution show that the obtained GC count per read matches the theoretical distribution, with a peak at around 38%, meaning that there are no bias and that the reads are similar to what would be ideally expected. The per base N content plot shows zero percentage of bases without base call, which means that there is no ambiguity in the read sequences. The sequence lenght plot shows a very tight distribution of sequence lengths centered around 90 bp, indicating uniform read length across the dataset. The sequence duplication levels plots show that the majority of sequences appear only once and almost no duplications have been discovered, with around 80-85% of sequences possibly remaining after deduplication. No overrepresented sequences were detected and also no adapter content.

FIGURE 1 RAW READS

FIGURE 2 TRIMMED READS

After analyzing the results, no significant differences were observed in terms of quality scores or metrics between the raw and trimmed reads, and additionally, there was no detectable adapter contamination, as confirmed by the FastQC report shown in Figure 1 and Figure 2. These results indicate that the Illumina raw reads had already undergone pre-processing, and therefore did not require further trimming or adapter removal for downstream analyses. 

### PacBio and hybrid assembly

To reconstruct the _Enterococcus faecium_ genome, two complementary assembly strategies were employed: a long-read assembly using PacBio data, and a hybrid assembly combining Illumina and Oxford Nanopore reads. For the long-read assembly, the software Canu v2.2 was used, which is specifically designed for handling noisy long-read data such as that produced by PacBio, and it operates through three main stages: error correction of the raw reads, trimming of low-quality regions, and finally, genome assembly. 

In parallel, a hybrid assembly was conducted using SPAdes v4.1.0, which supports the integration of high-accuracy short reads from Illumina with the long reads from Nanopore to overcome the limitations of each data type when used alone. SPAdes builds the assembly through an iterative k-mer approach and includes modules that are able to resolve repeats and correct errors by taking into account the complementary strengths of both read types. In this analysis, the Illumina reads had already been pre-processed and filtered for quality, so the raw reads were directly used in the SPAdes pipeline without the need for further trimming or adapter removal. 

### Assembly evaluation

Both genome assemblies were evaluated using the software QUAST (Quality Assessment Tool for Genome Assemblies) v5.3.0, a tool that measures assembly statistics such as N50, total length, and number of contigs. The long-read assembly generated with Canu resulted in a total of nine contigs, which is similarly close to that reported in the reference study by Zhang et al. (2017), which identified seven contigs (six plasmids and one chromosomal sequence). 
In contrast, the hybrid assembly produced 79 contigs which can be associated with an inability of the assembler to close gaps between contigs and therefore, producing a more fragmented genome. Furthermore, this fragmentation is also reflected in the largest contig obtained, which represents the chromosomal sequence, which is only 550,349 nucleotides long and also is significantly shorter than the full chromosomal length of 2,765,010 nucleotides. However, the PacBio assembly resulted in a total length of 2,763,567 nucleotides, suggesting that the chromosome was nearly completely reconstructed. 
The N50 value, a metric used to assess assembly contiguity, was much longer for the PacBio assembly (2,763,567) than for the hybrid (279,757), and the L50 was higher (4) in the hybrid than in the PacBio (1), confirming the better contiguity of the latter. Both assemblies had similar GC content (around 37.7%) and contained 0 N's per 100 kbp, indicating no ambiguous bases. Therefore, the Canu assembly demonstrates the overall best results in contiguity and completeness, and will be used for downstream analyses like SNP calling and differential expression analysis.

**Table 1.** Statistics about reference assembly and obtained assemblies
|  | Reference | PacBio Assembly | Hybrid Assembly |
|--|-----------|-----------------|-----------------|
| Number of contigs | 7 (6 plasmids + 1 chromosome) | 9 | 79 |
| Largest contig | 2,765,010 (chromosome sequence) | 2,763,567 | 550,349 |
| Total lenght | - | 3,135,573 | 3110784 |
| GC (%) | - | 37.79 | 37.65 |
| N50 | - | 2763567 | 279757 |
| L50 | - | 1 |  4 |
| # N's per 100 kbp | - | 0.00 | 0.00 |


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

Across the quality reports of different reads both from serum and brain heart infusion broth, there is little difference between the pre- and post-trimming quality metrics, including the per-base sequence quality and adapter content. While there is a small decrease in the total number of sequences, likely due to the removal of a few low-quality or short reads, the overall consistency in quality profiles indicates that additional trimming may not be necessary for these datasets, as they likely were already preprocessed.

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
