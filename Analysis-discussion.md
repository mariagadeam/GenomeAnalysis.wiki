## Genome assembly

### Illumina reads quality check and pre-processing
As the initial step, the quality of raw short reads obtined from Illumina will be assesed and compared to its quality after trimming using Trimmomatic, which is a tool for adapter removal and quality filtering.After analyzing the results, no significant differences were observed in terms of quality scores or metrics between the raw and trimmed reads, and additionally, there was no detectable adapter contamination, as confirmed by the FastQC report shown in Figure 1. The initial step for assembling the genome of _Enterococcus faecium_ involved assessing the quality of the raw Illumina short reads. This was achieved by comparing quality metrics from the raw reads and after trimming using Trimmomatic, which is a tool for adapter removal and quality filtering.  These results indicate that the Illumina raw reads had already undergone pre-processing, and therefore did not require further trimming or adapter removal for downstream analyses.

![preprocessing_images](https://github.com/user-attachments/assets/d58e5cdc-bf9a-46c5-b966-e3ba96d7b319)
**Figure 1.** Quality check results, common for all analysed reads: (1) Base statistics; (2) Per base sequence quality; (3) Adapter content

### PacBio and hybrid assembly


For the next step to reconstruct the _Enterococcus faecium_ genome, two complementary assembly strategies were employed: a long-read assembly using PacBio reads, and a hybrid assembly combining Illumina and Oxford Nanopore reads. For the long-read assembly, raw PacBio reads were corrected, trimmed, and assembled using Canu, which enabled the generation of a high-contiguity _de novo_ genome assembly. In parallel, a hybrid assembly was performed using SPAdes with Illumina short reads in combination with Nanopore long reads.
As discussed before, raw Illumina reads were already pre-processed and clean, so these ones were the ones used for the assembly.


### Assembly evaluation

Both genome assemblies were evaluated using the software QUAST, a tool that measures assembly statistics such as N50, total length, and number of contigs. The long-read assembly generated with Canu resulted in a total of nine contigs, which is similarly close to that reported in the reference study by Zhang et al. (2017), which identified seven contigs (six plasmids and one chromosomal sequence). In contrast, the hybrid assembly produced 79 contigs which can be associated with an inability of the assembler for closing gaps between contigs and therefore, producing a fragmented genome.
Notably, the chromosomal sequence within the hybrid assembly appears highly fragmented, with the longest contig measuring only 550,349 nucleotides, which issignificantly shorter than the full chromosomal length of 2,765,010 nucleotides. However, the PacBio assembly resulted in a total length of 2,763,567 nucleotides, suggesting that the chromosome was nearly completely reconstructed. Therefore, the Canu assembly demonstrates the overall best results in contiguity and completeness, and will be used for downstream analyses like SNP calling and functional studies.



|  | Reference | PacBio Assembly | Hybrid Assembly |
|--|-----------|-----------------|-----------------|
| Number of contigs | 7 (6 plasmids + 1 chromosome) | 9 | 79 |
| Largest contig | 2,765,010 (chromosome sequence) | 2,763,567 | 550,349 |


## Annotation

![annotation_artemis](https://github.com/user-attachments/assets/58402b23-1386-4488-a61e-89de8f41caf7)

**Figure 2.**

![mummer](https://github.com/user-attachments/assets/0e34beb5-7040-4af7-a02e-3261c6d61808)

**Figure 3.**
