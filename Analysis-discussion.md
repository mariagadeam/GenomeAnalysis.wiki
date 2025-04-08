## Genome assembly

### Illumina reads quality check and pre-processing
As the initial step, the quality of raw short reads obtined from Illumina will be assesed and compared to its quality after trimming using Trimmomatic, which is a tool for adapter removal and quality filtering.After analyzing the results, no significant differences were observed in terms of quality scores or metrics between the raw and trimmed reads, and additionally, there was no detectable adapter contamination, as confirmed by the FastQC report shown in Figure 1. The initial step for assembling the genome of _Enterococcus faecium_ involved assessing the quality of the raw Illumina short reads. This was achieved by comparing quality metrics from the raw reads and after trimming using Trimmomatic, which is a tool for adapter removal and quality filtering.  These results indicate that the Illumina raw reads had already undergone pre-processing, and therefore did not require further trimming or adapter removal for downstream analyses.

![preprocessing_images](https://github.com/user-attachments/assets/d58e5cdc-bf9a-46c5-b966-e3ba96d7b319)
**Figure 1.** Quality check results, common for all analysed reads: (1) Base statistics; (2) Per base sequence quality; (3) Adapter content

### PacBio and hybrid assembly


For the next step to reconstruct the _Enterococcus faecium_ genome, two complementary assembly strategies were employed: a long-read assembly using PacBio reads, and a hybrid assembly combining Illumina and Oxford Nanopore reads. For the long-read assembly, raw PacBio reads were corrected, trimmed, and assembled using Canu, which enabled the generation of a high-contiguity _de novo_ genome assembly. In parallel, a hybrid assembly was performed using SPAdes with Illumina short reads in combination with Nanopore long reads.
As discussed before, raw Illumina reads were already pre-processed and clean, so these ones were the ones used for the assembly.


### Assembly evaluation

Both genome assemblies were evaluated using the software QUAST, which measures assembly statistics such as N50, total length, and number of contigs. The long-read assembly with Canu produced a highly contiguous 2.76 Mbp chromosome in a single contig (N50 = 2.76 Mbp) that is highly similar to the complete genome of the _E.faecium_ reference strain (Zhang et al., 2017). However, this assembly failed to recover the entire plasmid content, as the number of produced contigs was 9, when there are 7 replicons (1 chromosome + 6 plasmids) in the reference genome. This could possibly omit significant features like the antibiotic resistance genes like vanA or dfrG found in plasmids.
In comparison, SPAdes hybrid assembly generated a more fragmented genome (27 contigs, N50 = 279 kbp), but with more potential for the recovery of plasmid sequences due to the complementary information of long and short reads. Nevertheless, many plasmids remained unresolved which reveals the short-read-based plasmid assembly limitations.
Therefore, the Canu assembly is the one that gives the overall best results and will be used for downstream analyses like SNP calling and functional studies.



