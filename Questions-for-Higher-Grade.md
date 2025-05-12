# To get a 4:

## Reads quality control
1. What is the structure of a FASTQ file? How is the quality of the data stored in the FASTQ files and how are paired reads identified?

A FASTQ file is composed of four lines per read, where the first line is a header and always starts with an '@' symbol, followed by the identifier of the read. The second line contains the sequence of the reads, and the third one a '+' symbol. Then, the fourth line contains the quality scores for each base in the sequence, represented as ASCII characters which encode the Phred scores.

2. What is read preprocessing?

It is the process of filtering low quality or short reads, and deleting the sequencing adapters introduced during the preparation of the libraries. This is done in order to improve the quality of the genome assembly and downstream analyses.

3. What parameters are of interest when looking into read quality?

When evaluating the quality of a read there are several metrics to analyze, like the GC content, per-base quality scores, sequence duplication levels, and adapter content.

## Genome and Metagenome Assembly
4. What does it mean to assemble genomic reads and what should the output be?

The assembling genomic reads refers to the process of aligning and merging overlapping reads into longer sequences, in order to reconstruct the genome of an organism. The final output should be a set of contigs and scaffolds, which ideally represent the entire genome. 

5. What information can you get from the plots and reports given by the assembler (if you get any)?

Assembler reports and plots can give information such as the number of contigs, the N50 value, total assembly length, coverage depth, and GC content; which help evaluating the continuity, completeness, and accuracy of the assembly.

6. What intermediate steps generate informative output about the assembly?

Some steps during genome assembly that can generate logs and give information about the assembly are error correction which can identify and fix sequencing errors; k-mer counting which covers the k-mers distributions, genome complexity and potential contaminations; and graph construction or scaffolding steps. 


7. How many contigs do you expect? How many do you obtain?

The article used as a reference for this study obtained a total of seven contigs: one complete chromosomal contig and six complete plasmid contigs. Meanwhile, the expected number of contigs is seven, in practice due to possible unclosed gaps and the assembly algorithm the number of obtained contigs is 9 and the largest one matches the lenght of the chromosomal genome. Therefore, one obtained contig corresponds to the chromome and the other 8 correspond to the different plasmids.

8. What are “contigs”, “unitigs” and “scaffolds”?

Contigs are overlapping reads merged into contiguous sequences. Unitigs are unique and small assembled portions of the genome without ambiguity. Scaffolds are ordered and oriented contigs linked with gaps using paired end reads.

9. Do you expect the same result between different assemblers, for the same data?

No, because each assembler uses distinct algorithms and parameters, so while one assembler might produce fewer and longer contigs, another might generate a larger number of shorter ones.

10. What does it mean that coverage of a genome is 98% at depth of 40X?

A genome coverage of 98% at a depth of 40X means that 98 percent of the genome is covered by reads and sequenced on average 40 times

11. Would you expect to see other letters than A, T, G, C in the DNA sequence of an assembly? If so, what would they mean?

Although mainly we expect the letters representing the four nucleotides, other letters such as N for an unknown bases or R for purine bases (either adenine or guanine) can also be seen, representing some type of uncertainty or ambiguity.

## Assembly evaluation
12. What are the measures that we can use to summarize the quality of an assembly? Name and explain at least three.

N50, defined as the statistic such that half of the entire assembly is contained in contigs equal to or larger than this value.
L50, which is the number of contigs at N50.
Number of contigs, that shows the degree of fragmentation in the genome, as a higher number of contigs than what is expected would mean that gaps have not been closed and the genome is fragmented.

13. How does your assembly compare with the reference assembly? What could have caused the differences?

The long-read assembly generated with Canu resulted in a total of nine contigs, which is similarly close to that reported in the reference study by Zhang et al. (2017), which identified seven contigs (six plasmids and one chromosomal sequence). This PacBio assembly also resulted in a total length of 2,763,567 nucleotides, suggesting that the chromosome was nearly completely reconstructed, as it is extremly close to the 2,765,010 nucleotide long chromosomal contig obtained in the reference study. However, the difference between the number of plasmid contigs could be explained by possible unclosed gaps by assembly algorithm used, as it is different from the algorithms used in the reference article.

14. Do you think your assembly is better/worse than the public one?

Based on the QUAST results and comparative analysis, the obtained PacBio assembly is quite close in quality to the public reference genome, but not necessarily better. As previously explained, the reference assembly consists of seven contigs representing a fully resolved chromosome and six plasmids, which reflects a complete genome. In comparison, the Canu assembly resulted in nine contigs, suggesting that while the chromosomal sequence is nearly complete—with a contig length of 2,763,567 nt very close to the expected 2,765,010 nt—it may still be missing or fragmenting one or more plasmids. This indicates that my assembly is slightly more fragmented than the reference, but still highly contiguous and suitable for most downstream analyses. In contrast, the hybrid assembly with 79 contigs is clearly much more fragmented and less accurate for full-genome resolution. So overall, my PacBio assembly performs well and comes close to the reference standard, though it doesn’t quite reach the same level of completeness.

## Annotation
18. What is the difference between structural and functional annotation?

The structural annotation focuses on identifying gene features such as introns, exons, UTRs, CDS or promoters; while the functional annotation analyses the biological function of the discovered genes, usually categorising them using gene ontology terms.

19. What types of features are detected by the software? Would you trust the prediction of some features over others and why?

The annotating software Prokka is able to detect features like coding sequences (CDS), different types of RNAs (rRNAs, tRNAs,tmRNAs, ...). The prediction of these RNAs would be highly reliable as these types of features are highly conserved and have a very charcterized structure that makes them easily recognizable, while protein-coding genes (CDS) may not be as trustworthy if they do not have homolog proteins or if their homologs are not well characterized. 

20. Why is it more difficult to do the functional annotation in eukaryotic genomes?

Eukaryotic genomes showcase complex structures such as introns-exons, alternative splicing, non-coding regions; and also the increase in genome size increase collectively the difficulty for the functional annotation.

21. How can you evaluate the quality of the obtained functional annotation?

The quality of functional annotation can be evaluated by checking how many genes have known functions, checking conserved domains, comparing the consistency across different annotating tools, or comparing with databases.

## Homology search
22. What available variants of Blast+ are out there and what type of query/database do they use?

There are several variants of Blast, depending on the query and database used. BLASTn compares nucleotide queries to nucleotide databases, BLASTp compares proteins, BLASTx translates nucleotide queries to proteins, and tBLASTn translates databases.

23. How relevant is the output format that you choose?

The output format of BLAST results affects readability and downstream analysis. While a human readable output is easier to read and understand, it might get more difficult to parse programmatically, a tabular format is designed to be used in other analyses like filtering or annotation, and are easier to archive in a standarized way for reproducibility.

## Mapping
25. What are SAM files and what information can we find in them? How are BAM files different from SAM files and why do we always want to have BAM instead of SAM files?

The SAM file format is text based and therefore easily read by humans. These files store the alignment of reads mapped against a reference genome, along with the mapping position, quality, and flags of these alignments. Meanwhile, BAM files are the binary version of SAM files, which are smaller, and faster to process by computers and are more efficient in storage, therefore they are more suitable for large-scale analyses.

26. What percentage of your reads map back to your contigs? Why do you think that is?

Across all BH and Serum samples, approximately 98.3–98.6% of reads map back to the assembled E. faecium contigs. This high mapping rate indicates that the genome assembly is highly complete and representative of the sequenced transcriptomes. It suggests good library quality, minimal contamination, and strong consistency between the experimental conditions and the reference used.

27. What do you interpret from your read coverage differences across the genome?

The observed differences in read coverage suggest that some regions of the genome, especially certain small contigs, are either less transcribed under the conditions studied or represent lower-copy plasmid elements. The high and consistent coverage of the chromosome and major plasmids indicates stable expression and reliable assembly, while the lower coverage on minor contigs may reflect condition-specific gene expression or technical limits in sequencing depth or alignment.

28. Do you see big differences between replicates?

No, there are no big differences between replicates. Both the number of mapped reads and the overall genome coverage are highly consistent across samples within each condition. All replicates show mapping rates between 98.25% and 98.65%, and genome coverage values are above 95% for nearly all contigs, especially for the chromosome. Small variations in coverage depth on minor contigs are expected due to their size or copy number, but overall, the replicates show strong technical reproducibility.

## Read counting
29. In the metagenomics project, the data doesn’t offer enough statistical power for a differential expression analysis. Why not? What can you still tell from the data only from the read counts?

??????????????????????????????????????????????????????????????????????????????????????? 

30. What is the distribution of the counts per gene (plot a histogram of read counts per gene)? Are most genes expressed? How many counts would indicate that a gene is expressed?

![count_reads](https://github.com/user-attachments/assets/32c7ab77-4f66-4d42-9b28-d8974e08370a)

The histogram of total normalized read counts per gene (log₁₀-transformed) shows a roughly right-skewed distribution, with most genes falling between 10³ and 10⁴ total counts. A small peak is observed near log₁₀(counts) ≈ 1, corresponding to genes with low expression. Using a threshold of 10 total normalized counts to consider a gene as “expressed,” 2,907 out of 3,118 genes (~93%) were identified as expressed in at least one condition. This suggests that the vast majority of the genome is transcriptionally active under the tested conditions. Genes with fewer than 10 counts are likely very weakly expressed or transcriptionally silent, potentially reflecting condition-specific regulation or technical noise.

## Expression analyses

31. If your expression results differ from those in the published article, why could it be?

??????????????????????????????????????????????????????????????????????????????????????? 

32. How do the different samples and replicates cluster together?

![Heatmap](https://github.com/user-attachments/assets/22eef565-f8cb-452d-abfe-e57db3450fdb)

The sample-to-sample distance heatmap reveals strong clustering by condition: the BH samples (ERR1797972, ERR1797973, ERR1797974) cluster closely together, as do the Serum samples (ERR1797971, ERR1797969, ERR1797970). This indicates that biological replicates within each condition are highly similar in terms of gene expression profiles, which supports the quality and consistency of the data. The clear separation between conditions further suggests a robust transcriptomic response to the different environments, validating the downstream differential expression analysis.

33. How did you sort your differential expression results? Why?

The differential expression results were sorted by adjusted p-value (padj) and log₂ fold change. Sorting by adjusted p-value allows prioritization of genes with statistically significant changes in expression after correcting for multiple testing, ensuring the most confident hits are reviewed first. Within the significant genes, sorting by log₂ fold change helps identify those with the strongest biological effect, distinguishing highly up- or downregulated genes that are likely to play key roles in the response to serum conditions. 

34. Do you need a normalization step? What would you normalize against? Does DESeq do it?

Yes, normalization is essential in RNA-Seq analysis to account for differences in sequencing depth and RNA composition between samples. DESeq2 performs this automatically using a method based on the median ratio of gene counts, which normalizes counts across samples without relying on external controls. This step ensures that observed differences in gene expression reflect true biological variation rather than technical bias. Therefore, it is not needed to manually normalize the data before using DESeq2.

# To get a 5:

## Reads quality control
1. How is the quality of your data?
2. How important is read preprocessing for downstream analyses and why?
3. What can generate the “fails” in FastQC that you observe in your data? Can these cause any problems during subsequent analyses?

## Reads preprocessing
4. How many reads have been discarded after trimming?

As for the Illumina RNA, no reads were dscarded after trimming, as these were already pre-processed.

5. How can this affect your future analyses and results?
6. How is the quality of your data after trimming?
7. What quality threshold did you choose for the leading/trailing/slidingwindow parameters, and why?

## Genome and Metagenome Assembly
8. What are the k-mers? What are the problems and benefits of choosing a small or a large k-mer?

K-mers are short sequences or substrings of length k and they are used to assemble DNA sequences. Small k-mers can be more sensitive and are useful for low-coverage regions, but can create mistakes in repeated sequences; while larger k-mers can resolve that repeat content  but miss the low-coverage regions as they require a high coverage.

9. Some assemblers can include a read-correction step before doing the assembly. What is this step doing?

The read correction step helps in identifying and correcting the errors in the reads before assembling them together, which improves the quality of the input data and therefore also the accuracy of the result.


## Annotation
10. How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ?

The used software Prokka was able to identify 3118 coding sequences (CDS), 18 rRNAs, 70 tRNAs, and a single tmRNA across the nine contigs. Compared to the reference study by Zhang et al. (2017), as they reported the number of 3095 predicted coding sequences in the chromosome and six plasmids, which is closely similar to the number found in this analysis. Minor differences could be due to the draft status of the assembly (non-circular contigs), differences in annotation tools or databases, or updates to gene models since the original study.

11. How many genes are annotated as ‘hypothetical protein’? Why is that so? How would you tackle that problem?

## Homology search
14. What is the e-value and the bitscore? How do they relate to your database’s size? Do we expect low or high values of e-values and bitscores for the best blast matches?



## Mapping
15. What can cause mRNA reads not to map properly to genes in the chromosome? Do you expect this to differ between prokaryotic and eukaryotic projects?

The mRNA reads might not be mapped properly because of various possibilities such as sequencing errors or incomplete annotation. However, this will be even more common in eukaryotes due to the presence of introns and alternative splicing.


16. Why can there be reads that don’t align to genes? How does that relate to the type of sequencing data you are mapping?

Some of the reads may actually derive from non coding regions of the sequence, like UTRs, non-coding RNAs or intergenic regions.


## Expression analyses
17. What effect and implications does the p-value selection have on the expression results?
18. What is the q-value and how does it differ from the p-value? Which one should you use to determine if the result is statistically significant?
19. What would you do to increase the statistical power of your expression analysis?
