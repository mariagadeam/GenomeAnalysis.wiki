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

The FastQC reports were obtained for the raw reads and for the processed reads from Trimmomatic. All the reads showed a great consistency in all metrics, so a single explanation for all samples will be given. The per base sequence quality for the forward and the reverse reads, which indicates that the aggregated quality score statistics for all reads are good. All plots from the per tile sequence quality section showed only cold colours, indicating that quality is above the average for that base in the run. The per sequence quality score analysis shows that the average quality of the reads is above Q30, which indicates that the data has a good quality. The per base sequence content plots show that the proportions of all bases remain stable accross the read, with T and A having similar percentages, and C and G having similar percentages too. The GC content distribution show that the obtained GC count per read matches the theoretical distribution, with a peak at around 38%, meaning that there are no bias and that the reads are similar to what would be ideally expected. The per base N content plot shows zero percentage of bases without base call, which means that there is no ambiguity in the read sequences. The sequence lenght plot shows a very tight distribution of sequence lengths centered around 90 bp, indicating uniform read length across the dataset. The sequence duplication levels plots show that the majority of sequences appear only once and almost no duplications have been discovered, with around 80-85% of sequences possibly remaining after deduplication. No overrepresented sequences were detected and also no adapter content. Overall, all report sections show satisfactory results that do not raise any problem or worry.

The resulting reports are included in these links:

[Raw forward](https://html-preview.github.io/?url=https://github.com/mariagadeam/GenomeAnalysis/blob/main/images/genomics_data/raw_reads/E745-1.L500_SZAXPI015146-56_1_clean_fastqc.html.gz) |
[Raw reverse](https://html-preview.github.io/?url=https://github.com/mariagadeam/GenomeAnalysis/blob/main/images/genomics_data/raw_reads/E745-1.L500_SZAXPI015146-56_2_clean_fastqc.html) |
[Trimmed forward](https://html-preview.github.io/?url=https://github.com/mariagadeam/GenomeAnalysis/blob/main/images/genomics_data/trimmed_reads/forward_paired_fastqc.html) |
[Trimmed reverse](https://html-preview.github.io/?url=https://github.com/mariagadeam/GenomeAnalysis/blob/main/images/genomics_data/trimmed_reads/reverse_paired_fastqc.html)


After analyzing the results, no significant differences were observed in terms of quality scores or metrics between the raw and trimmed reads, and additionally, there was no detectable adapter contamination, as confirmed by the FastQC report shown above. These results indicate that the Illumina raw reads had already undergone pre-processing, and therefore did not require further trimming or adapter removal for downstream analyses. 

### PacBio and hybrid assembly

To reconstruct the _Enterococcus faecium_ genome, two complementary assembly strategies were employed: a long-read assembly using PacBio data, and a hybrid assembly combining Illumina and Oxford Nanopore reads. For the long-read assembly, the software Canu v2.2 was used, which is specifically designed for handling noisy long-read data such as that produced by PacBio, and it operates through three main stages: error correction of the raw reads, trimming of low-quality regions, and finally, genome assembly. 

In parallel, a hybrid assembly was conducted using SPAdes v4.1.0, which supports the integration of high-accuracy short reads from Illumina with the long reads from Nanopore to overcome the limitations of each data type when used alone. SPAdes builds the assembly through an iterative k-mer approach and includes modules that are able to resolve repeats and correct errors by taking into account the complementary strengths of both read types. In this analysis, the Illumina reads had already been pre-processed and filtered for quality, so the raw reads were directly used in the SPAdes pipeline without the need for further trimming or adapter removal. 

### Assembly evaluation

Both genome assemblies were evaluated using the software QUAST (Quality Assessment Tool for Genome Assemblies) v5.3.0, a tool that measures assembly statistics such as N50, total length, and number of contigs. The long-read assembly generated with Canu resulted in a total of nine contigs, which is similarly close to that reported in the reference study by Zhang _et al_. (2017), which identified seven contigs (six plasmids and one chromosomal sequence). 
In contrast, the hybrid assembly produced 79 contigs which can be associated with an inability of the assembler to close gaps between contigs and therefore, producing a more fragmented genome. Furthermore, this fragmentation is also reflected in the largest contig obtained, which represents the chromosomal sequence, which is only 550,349 nucleotides long and also is significantly shorter than the full chromosomal length of 2,765,010 nucleotides. However, the PacBio assembly resulted in a total length of 2,763,567 nucleotides, suggesting that the chromosome was nearly completely reconstructed. 
The N50 value, a metric used to assess assembly contiguity, was much longer for the PacBio assembly (2,763,567) than for the hybrid (279,757), and the L50 was higher (4) in the hybrid than in the PacBio (1), confirming the better contiguity of the latter. Both assemblies had similar GC content (around 37.7%) and contained 0 N's per 100 kbp, indicating no ambiguous bases. Therefore, the Canu assembly demonstrates the overall best results in contiguity and completeness, and will be used for downstream analyses like SNP calling and differential expression analysis.

**Table 1.** Statistics about reference assembly and obtained assemblies.
|  | Reference | PacBio Assembly | Hybrid Assembly |
|--|-----------|-----------------|-----------------|
| Number of contigs | 7 (6 plasmids + 1 chromosome) | 9 | 79 |
| Largest contig | 2,765,010 (chromosome sequence) | 2,763,567 | 550,349 |
| Total length | - | 3,135,573 | 3110784 |
| GC (%) | - | 37.79 | 37.65 |
| N50 | - | 2763567 | 279757 |
| L50 | - | 1 |  4 |
| # N's per 100 kbp | - | 0.00 | 0.00 |


## Annotation

![annotation_artemis](https://github.com/user-attachments/assets/58402b23-1386-4488-a61e-89de8f41caf7)

**Figure 1.** Artemis view of the Prokka‐annotated Canu assembly of _Enterococcus faecium_ E745.

The Canu assembly, which consisted of 9 contigs and a total of 3.14 Mbp, was annotated using Prokka v1.45-5b58020, a prokaryotic genome annotation tool that integrates several programs such as Prodigal, RNAmmer, and Aragorn; to predict and annotate features like coding sequences (CDSs), ribosomal RNAs (rRNAs), transfer RNAs (tRNAs), and other genomic elements. This analysis with Prokka resulted in 3118 coding sequences, 18 rRNAs, 70 tRNAs, and a single tmRNA annotated across the nine contigs, which match well with those expected from the genome of _Enterococcus faecium_.

Furthermore, the annotated genome was visualized using Artemis, which is a tool that allows the examination of genome features in the given sequence, helping to identify potential structural anomalies, gene duplications, or misannotations. The Prokka annotated features appeared well distributed along the genome, with CDSs densely packed along with interspersed rRNA operons, numerous tRNA loci, and the lone tmRNA gene, which are critical for proper gene expression and translation. The number and distribution of both, coding and regulatory features, reflects the expected gene density for an _E. faecium_ and indicates that the annotation was succesfully performed, producing a high quality functionally complete genome.

![mummer](https://github.com/user-attachments/assets/0e34beb5-7040-4af7-a02e-3261c6d61808)

**Figure 2.** Whole‐genome alignment of _E. faecium_ strain E745 (Canu-assembled PacBio contigs) against the strain SRR24 (GCF_009734005.1), visualized by MUMmerplot. Forward matches are shown in blue and inverted matches in red. 

The synteny between our PacBio long‐read assembly of _E. faecium_ and the publicly available genome of strain SRR24 (NCBI accession) was analysed using MUMmerplot v4.0.0rc1, which is a visualization tool part of the MUMmer alignment tool. This softwares identifies maximal unique matches or MUMs between sequences and extends them to identify longer alignment blocks, which are then used by MUMmerplot to generate a dot plot that helps to visualize conserved syntenic regions, sequence rearrangements, and structural variations between genomes.

The resulting plot displays two diagonal blue lines and two diagonal red lines, in which the direct alignments with the same orientation between both genomes are represented through the forward diagonal blue lines, and correspond to highly conserved regions between both strains. The fact that the line is broken and dispersed instead of a single continuous diagonal line probably accounts for the fact that the contigs produced during the assembly were not circularized and instead the genome shows as multiple linear pieces, as well as the assembly of the plasmids being fragmented in more contigs than what was expected.
However, an inverted red line can also be seen, which would indicate inversions between the sequences because of biological differences between both strains or could also be caused by an incomplete or incorrect assembly. Meanwhile, the scattered red and blue dots throughout the whole plot suggest small variations, such as insertions or deletions, between strains or a fragmented assembly; which can either reflect the genetic diversity between the strains or the gaps in alignment due to poorly resolved regions.


### Variant calling

In order to identify sequence variation within _Enterococcus faecium_, a variant calling and SNP analysis step was carried out by comparing the Illumina short reads against a reference genome. The detection of these variants allow to further study functional changes, evolutionary differences, and strain-specific adaptations. Firstly, the Burrows-Wheeler Aligner (BWA) v0.7.18 helped indexing the assembled genome sequence compressing it and making it faster to search by using the Burrows-Wheeler Transform (BWT), and then was used to align the short sequencing reads against it. Then, the resulting alignments were sorted by genomic coordinates and indexed for quick access using Samtools v1.20. The variants were then identified using Bcftools v1.20, beginning with a pileup step to summarize base calls across the genome and annotate fields such as allele and read depth, and followed by a variant calling step with haploid settings appropriate for bacterial genomes. 
This analysis revealed 263 total variants, with 37 SNPs (single nucleotide polymorphisms) and 226 indels (insertions/deletions). These results showcase that most variants are indels (86% of the all variants), which aligns with what was expected, as they can play key roles in adaptation of bacterial species to environmental stresses like antibiotic exposure due to the more dramatic effect on gene function compared to SNPs. Furthermore, the transition-to-transversion (Ts/Tv) ratio was calculated and revealed a value close to 1.06, which falls within the expected range for bacterial genomes and suggests reliable SNP detection.


**Table 2.** Summary of detected genetic variants in _Enterococcus faecium_.

| Total variants | 263 |
| -------------- | --- |
| SNPs | 37 |
| Indels | 226 |


In order to further infer about the nature and location of these SNPs through the genome, extra analyses were carried out including extra Illumina data from a similar study by [McGann _et al_.(2016)](https://www.sciencedirect.com/science/article/pii/S0732889316300992?via%3Dihub) to strengthen the significance of the obtained results. For this, all new reads were aligned to the indexed assembled genome and the snp calling steps were carried out the same way it was described above, while also using the Picard v3.1.1 tool to generate a dictionary of the genome assembly which lists each contig name and its length, along with a unique MD5 checksum for reference validation. Then, the information about the variants was collected and produced a table with it using the Genome Analysis Toolkit (GATK) v4.3.0.0, which extracts key information such as chromosome location, position, reference and alternate alleles.
The produced table was then used to characterize SNPs by type and distribution, with bar plots to identify the most frequent nucleotide substitutions and dot plots to assess their spatial distribution along the genome to try to find possible hotspots of variation or regions under selective pressure.

![Rplot](https://github.com/user-attachments/assets/98227f9b-c080-4987-8a59-9c081481c9d0)
**Figure 3.** Distribution of SNP types by transition/transversion classification.

The extra SNP analysis revealed that the type of variation that appeared more frequently were transitions compared to transversions, which is the most common case due to the biochemical properties of DNA replication and repair, since the latter type are are more deleterious to secondary structures than transitions. Therefore, this results aligns with what was expected and showcases the high quality of the obtained SNP results.

![snp_position_distrubution](https://github.com/user-attachments/assets/d592150a-83c0-4611-8bca-65f81cbff47f)
**Figure 4.** Genomic distribution of SNPs across the _Enterococcus faecium_ chromosome.

The absence of clear clustering in the plot shows that mutations are distributed relatively uniformly accross the genome, rather than being concentrated in specific genomic regions which can suggest selective sweeps or horizontally acquired regions. However, a more detailed analysis correlating the variant positions with annotated genomic features would be necessary to determine whether certain functional elements such as virulence or antibiotic resistance genes have higher mutation rates.

## Transcriptome analysis
### RNA reads quality check and pre-processing

The methodology and softwares used for the quality check and processing of the reads, for both the brain heart infusion broth and the serum samples, is identical to the one used for the genomic reads. Trimmomatic was used to trim Illumina sequencing adapters and deleting low quality and short reads, while FastQC was used to analyse the quality of those reads before and after the filtering. 
The produced reports are included in these links:

| [BH raw ERR1797972 forward](https://html-preview.github.io/?url=https://github.com/mariagadeam/GenomeAnalysis/blob/main/images/transcriptomic_data/BH/raw/trim_paired_ERR1797972_pass_1_fastqc.html) |
[BH raw  ERR1797972 reverse](https://html-preview.github.io/?url=https://github.com/mariagadeam/GenomeAnalysis/blob/main/images/transcriptomic_data/BH/raw/trim_paired_ERR1797972_pass_2_fastqc.html) |
[BH raw  ERR1797973 forward](https://html-preview.github.io/?url=https://github.com/mariagadeam/GenomeAnalysis/blob/main/images/transcriptomic_data/BH/raw/trim_paired_ERR1797973_pass_1_fastqc.html) |
[BH raw  ERR1797973 reverse](https://html-preview.github.io/?url=https://github.com/mariagadeam/GenomeAnalysis/blob/main/images/transcriptomic_data/BH/raw/trim_paired_ERR1797973_pass_2_fastqc.html) |
[BH raw ERR1797974 forward](https://html-preview.github.io/?url=https://github.com/mariagadeam/GenomeAnalysis/blob/main/images/transcriptomic_data/BH/raw/trim_paired_ERR1797974_pass_1_fastqc.html) |
[BH raw  ERR1797974 reverse](https://html-preview.github.io/?url=https://github.com/mariagadeam/GenomeAnalysis/blob/main/images/transcriptomic_data/BH/raw/trim_paired_ERR1797974_pass_2_fastqc.html) |

| [BH trimmed ERR1797972 forward](https://html-preview.github.io/?url=https://github.com/mariagadeam/GenomeAnalysis/blob/main/images/transcriptomic_data/BH/trimmed/ERR1797972_forward_paired_fastqc.html) |
[BH trimmed ERR1797972 reverse](https://html-preview.github.io/?url=https://github.com/mariagadeam/GenomeAnalysis/blob/main/images/transcriptomic_data/BH/trimmed/ERR1797972_reverse_paired_fastqc.html) |
[BH trimmed ERR1797973 forward](https://html-preview.github.io/?url=https://github.com/mariagadeam/GenomeAnalysis/blob/main/images/transcriptomic_data/BH/trimmed/ERR1797973_forward_paired_fastqc.html) |
[BH trimmed ERR1797973 reverse](https://html-preview.github.io/?url=https://github.com/mariagadeam/GenomeAnalysis/blob/main/images/transcriptomic_data/BH/trimmed/ERR1797973_reverse_paired_fastqc.html) |
[BH trimmed ERR1797974 forward](https://html-preview.github.io/?url=https://github.com/mariagadeam/GenomeAnalysis/blob/main/images/transcriptomic_data/BH/trimmed/ERR1797974_forward_paired_fastqc.html) |
[BH trimmed ERR1797974 reverse](https://html-preview.github.io/?url=https://github.com/mariagadeam/GenomeAnalysis/blob/main/images/transcriptomic_data/BH/trimmed/ERR1797974_reverse_paired_fastqc.html) |

| [Serum raw ERR1797969 forward](https://html-preview.github.io/?url=https://github.com/mariagadeam/GenomeAnalysis/blob/main/images/transcriptomic_data/Serum/raw/trim_paired_ERR1797969_pass_1_fastqc.html) |
[Serum raw ERR1797969 reverse](https://html-preview.github.io/?url=https://github.com/mariagadeam/GenomeAnalysis/blob/main/images/transcriptomic_data/Serum/raw/trim_paired_ERR1797969_pass_2_fastqc.html) |
[Serum raw ERR1797970 forward](https://html-preview.github.io/?url=https://github.com/mariagadeam/GenomeAnalysis/blob/main/images/transcriptomic_data/Serum/raw/trim_paired_ERR1797970_pass_1_fastqc.html) |
[Serum raw ERR1797970 reverse](https://html-preview.github.io/?url=https://github.com/mariagadeam/GenomeAnalysis/blob/main/images/transcriptomic_data/Serum/raw/trim_paired_ERR1797970_pass_2_fastqc.html) |
[Serum raw ERR1797971 forward](https://html-preview.github.io/?url=https://github.com/mariagadeam/GenomeAnalysis/blob/main/images/transcriptomic_data/Serum/raw/trim_paired_ERR1797971_pass_1_fastqc.html) |
[Serum raw ERR1797971 reverse](https://html-preview.github.io/?url=https://github.com/mariagadeam/GenomeAnalysis/blob/main/images/transcriptomic_data/Serum/raw/trim_paired_ERR1797971_pass_2_fastqc.html) |

| [Serum trimmed ERR1797969 forward](https://html-preview.github.io/?url=https://github.com/mariagadeam/GenomeAnalysis/blob/main/images/transcriptomic_data/Serum/trimmed/ERR1797969_forward_paired_fastqc.html) |
[Serum trimmed ERR1797969 reverse](https://html-preview.github.io/?url=https://github.com/mariagadeam/GenomeAnalysis/blob/main/images/transcriptomic_data/Serum/trimmed/ERR1797969_reverse_paired_fastqc.html) |
[Serum trimmed ERR1797970 forward](https://html-preview.github.io/?url=https://github.com/mariagadeam/GenomeAnalysis/blob/main/images/transcriptomic_data/Serum/trimmed/ERR1797970_forward_paired_fastqc.html) |
[Serum trimmed ERR1797970 reverse](https://html-preview.github.io/?url=https://github.com/mariagadeam/GenomeAnalysis/blob/main/images/transcriptomic_data/Serum/trimmed/ERR1797970_reverse_paired_fastqc.html) |
[Serum trimmed ERR1797971 forward](https://html-preview.github.io/?url=https://github.com/mariagadeam/GenomeAnalysis/blob/main/images/transcriptomic_data/Serum/trimmed/ERR1797971_forward_paired_fastqc.html) |
[Serum trimmed ERR1797971 reverse](https://html-preview.github.io/?url=https://github.com/mariagadeam/GenomeAnalysis/blob/main/images/transcriptomic_data/Serum/trimmed/ERR1797971_reverse_paired_fastqc.html) |


This data showed slightly worrying results in per tile sequence quality, per base sequence content, per sequence GC content, sequence lenght distribution, sequence duplication levels and overrepresented sequences, but these statistics did not improve even after processing with Trimmomatic.
Some of these quality checks returned fails, particularly in sequence duplication levels and overrepresented sequences. The sequence duplication issues likely resulted from PCR amplification bias or highly expressed genes generating more reads than others, which could lead to skewed representation in variant calling analyses and affect expression level comparisons, requiring normalization for accurate differential expression analysis. The overrepresented sequences may indicate contamination or, again, highly abundant transcripts. Both of these issues could cause problems in expression and abundance estimates, and also in the alignments due to the overrepresentation of some sequences. However, other quality metrics like adapter content and per-base sequence quality showed no problems, and no sequences were flagged as poor quality.
Furthermore, across the quality reports of different reads both from serum and brain heart infusion broth, there is little difference between the pre- and post-trimming quality metrics, so while there is a small decrease in the total number of sequences, likely due to the removal of a few low-quality or short reads, the overall consistency in quality profiles indicates that additional trimming may not be necessary for these datasets, as they likely were already preprocessed.

### Mapping, sorting and indexing of reads

Differential expression analysis is used to identify genes that show statistically significant differences in transcripts levels between experimental conditions, like in this project, where it was employed to understand how _Enterococcus faecium_ alters its transcriptional profile when grown in a nutrient-rich brain heart infusion broth medium (BHI) compared to human serum, which is a more physiologically relevant environment. This type of analysis could potentially reveal genes that can be involved in adaptation, virulence, or stress response, and help to characterise genetic pathways essential for survival or pathogenicity in specific host conditions.
Firstly, the RNA-seq reads from both conditions were mapped against the annotated Canu genome using BWA, followed by sorting and indexing with SAMtools to prepare the files for read counting. For quantifying gene expression, the software HTSeq-count v2.0.2 was used to generate raw gene-level count, tabulating the number of sequencing reads mapping to each annotated feature.

Mapping statistics for the three serum RNA-Seq replicates showed high alignment rates and low level of variation, with 98.25–98.35% of total reads successfully mapping back to the assembled _E. faecium_ genome, while over 96% of reads were properly paired. The BH samples also exhibited highly consistent and elevated mapping rates, with 98.59–98.65% of reads aligning back to the assembled _E. faecium_ genome, and over 96.7% properly paired in all replicates. Therefore, both conditions produced high-quality data and the read alignment and counting was succesful. 

**Table 3.** Read mapping statistics across two different conditions (Serum and BH).

| Sample | Condition | Total reads | Mapped reads | Percentage mapped |
| ------ | --------- | ----------- | ------------ | ----------------- |
| ERR1797969 | Serum | 26,141,126 | 25,715,169 | 98.25% |
| ERR1797970 | Serum | 29,422,980 | 28,938,864 | 98.35% | 
| ERR1797971 | Serum | 28,111,999 | 27,633,008 | 98.30% |
| ERR1797972 | BH | 27,538,352 | 27,149,180 | 98.59% | 
| ERR1797973 | BH | 27,418,670 | 27,048,916 | 98.65% |
| ERR1797974 | BH | 24,849,674 | 24,510,716 | 98.64% | 

Moreover, while the chromosomal contig (contig 1) shows a consistent high read coverage (~96–97%) and mean depth (700–900×), the rest of the contigs, that represent the bacterial plasmids, show much variability between both replicates and genomic elements.  For instance, contig 5 displays some of the highest mean depths, ranging from 301.9× to 1389.5×, and contig 4 has lower coverage percentages and mean depths.These results show that although the reads seem to have mapped well to chromosome sequence, they did not map well to the plasmid sequences, which could be explained by the fact that the plasmids are likely fragmented and only partially assembled, since these are represented in 8 total contigs instead of the 6 found in the reference article by Zhang _et al_. (2017).

**Table 4.** Coverage statistics of all contigs across samples.

| Sample      | Contig 1 Cov (%) | Contig 1 Depth | Contig 2 Cov (%) | Contig 2 Depth | Contig 3 Cov (%) | Contig 3 Depth | Contig 4 Cov (%) | Contig 4 Depth | Contig 5 Cov (%) | Contig 5 Depth | Contig 6 Cov (%) | Contig 6 Depth | Contig 7 Cov (%) | Contig 7 Depth | Contig 8 Cov (%) | Contig 8 Depth | Contig 9 Cov (%) | Contig 9 Depth |
|-------------|-------------|-----------|------------|----------|------------|----------|------------|----------|------------|----------|------------|----------|------------|----------|------------|----------|------------|----------|
| ERR1797969  | 95.91       | 708.5     | 97.60      | 168.0    | 96.25      | 216.7    | 86.05      | 30.5     | 98.09      | 1118.1   | 95.95      | 54.7     | 96.04      | 310.8    | 96.18      | 38.1     | 93.95      | 121.8    |
| ERR1797970  | 96.73       | 808.2     | 98.58      | 195.8    | 98.80      | 273.9    | 86.77      | 35.9     | 98.87      | 1389.5   | 96.62      | 61.7     | 96.63      | 352.2    | 96.90      | 46.6     | 96.28      | 141.2    |
| ERR1797971  | 96.35       | 757.6     | 97.95      | 178.9    | 95.96      | 255.1    | 86.07      | 31.9     | 98.42      | 1250.1   | 96.00      | 60.7     | 97.66      | 322.6    | 94.79      | 42.7     | 94.96      | 127.7    |
| ERR1797972  | 97.29       | 936.1     | 98.21      | 105.5    | 98.19      | 155.0    | 88.15      | 29.1     | 98.76      | 350.2    | 95.63      | 45.3     | 96.37      | 117.9    | 95.69      | 25.8     | 93.87      | 101.8    |
| ERR1797973  | 97.34       | 938.0     | 98.12      | 108.7    | 97.35      | 175.0    | 86.59      | 27.3     | 98.96      | 339.9    | 96.04      | 42.3     | 95.50      | 123.1    | 95.87      | 25.0     | 95.76      | 109.8    |
| ERR1797974  | 97.21       | 847.7     | 98.03      | 98.7     | 98.30      | 151.6    | 86.30      | 26.5     | 98.82      | 301.9    | 95.03      | 37.6     | 95.34      | 110.4    | 95.47      | 23.4     | 96.27      | 99.8     |


### Differential Expression Analysis

The resulting read count matrices were imported into a DESeq2, which is tool designed for differential gene expression analysis, used in this study to compare the transcriptomic profiles of the bacteria between the two conditions. The process inlcuded setting the experimental condition (“BH” vs. “Serum”) as the design condition, and normalizing for differences in library size and sequencing depth, estimating the dispersion across replicates, and then testing each gene to identify if they have statistically significant changes in expression between both conditions. The result shows a list of genes ranked by their fold‐change and an adjusted p‐value for multiple testing, where the genes that are significantly upregulated or downregulated in response to serum exposure can be found; which was visualized using a volcano plot (Figure 5).

![True_volcano_plot](https://github.com/user-attachments/assets/c203a2de-73d2-46b3-949a-0033492b50bb)

**Figure 5.** Volcano plot showing log₂ fold changes versus statistical significance (-log₁₀ p-values) for all detected transcripts. Dashed lines indicate significance thresholds (p<0.05, |log₂FC|>1).

The five identified upregulated genes that show a large magnitude changes (Log₂FC ≥ 1) and strong statistical support (adjusted p-value < 0.05) belong to the pur protein family, which are associated with purine biosynthesis pathways: purS, purQ, purC, purL, purF and purM. These results match some of the ones found in the reference article by Zhang _et al_ (2017) that also found genes involved in purine and pyrimidine biosynthesis, with  purH and purL being among the most induced transcripts in serum. However, the rest of the upregulated genes identified in the published article involved in carbohydrate uptake like  manZ_3, manY_2, ptsL and in regulation of transcription like algB, were not identified in the analysis.
Meanwhile, the set of downregulated genes in the obtained table does not overlap with the nine genes found in the article and which are involved in cell wall and cytoplasmic membrane biosynthesis; but rather the genes found are associated with lactose uptake (lacS and lacC) and other unrelated functions (acpA, fabD, fruA and fabG). These differences could have arisen from the usage of different softwares and pipelines in the processing and analysis of the data.
However, despite these differences both analaysis result in a main biological adaptation of _Enterococcus faecium_ in serum, which is _de novo_ purine synthesis by upregulation of the corresponding genes, and that therefore, this is an essential metabolic pathways for bloodstream survival and a potential target for anti-infective development.


**Table 5.** Top differentially expressed genes between BH and Serum conditions, where all genes meet significance thresholds (padj < 0.05) with low adjusted p-values.

| Gene ID       | Gene Name | Regulation     | baseMean | log2FoldChange | lfcSE    | stat     | pvalue        | padj         |
|---------------|-----------|----------------|----------|----------------|----------|----------|---------------|--------------|
| PACBIO_01857  | lacS   | Downregulated  | 829.40   | -6.07380       | 0.1970   | -30.8385 | 7.99e-209     | 9.42e-208    |
| PACBIO_00193  | lacC_1 | Downregulated  | 8795.21  | -6.04678       | 0.1050   | -57.6011 | 0.00e+00      | 0.00e+00     |
| PACBIO_00839  | acpA   | Downregulated  | 11823.18 | -5.71913       | 0.0883   | -64.7997 | 0.00e+00      | 0.00e+00     |
| PACBIO_00838  | fabD   | Downregulated  | 16593.02 | -5.65517       | 0.0771   | -73.3711 | 0.00e+00      | 0.00e+00     |
| PACBIO_00194  | fruA_1 | Downregulated  | 8165.79  | -5.51612       | 0.0715   | -77.1734 | 0.00e+00      | 0.00e+00     |
| PACBIO_00837  | fabG_2 | Downregulated  | 17882.44 | -5.50954       | 0.0699   | -78.7861 | 0.00e+00      | 0.00e+00     |
| PACBIO_00588  |  purS  | Upregulated    | 3588.63  | 9.39486        | 0.2554   | 36.7892  | 2.75e-296     | 4.78e-295    |
| PACBIO_00587  |  purQ  | Upregulated    | 15399.58 | 9.14062        | 0.5021   | 18.2031  | 4.88e-74      | 2.45e-73     |
| PACBIO_00589  |  purC  | Upregulated    | 18405.36 | 9.01151        | 0.3897   | 23.1216  | 2.80e-118     | 1.98e-117    |
| PACBIO_00586  |  purL  | Upregulated    | 54683.63 | 8.91346        | 0.4424   | 20.1465  | 2.89e-90      | 1.64e-89     |
| PACBIO_00585  |  purF  | Upregulated    | 24681.93 | 8.77739        | 0.3302   | 26.5846  | 1.02e-155     | 8.82e-155    |
| PACBIO_00584  |  purM  | Upregulated    | 22610.64 | 8.40928        | 0.2448   | 34.3503  | 1.39e-258     | 2.06e-257    |
