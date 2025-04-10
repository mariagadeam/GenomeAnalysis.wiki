## Genome assembly

### Illumina reads quality check and pre-processing
As the initial step, the quality of raw short reads obtined from Illumina will be assesed and compared to its quality after trimming using Trimmomatic, which is a tool for adapter removal and quality filtering.After analyzing the results, no significant differences were observed in terms of quality scores or metrics between the raw and trimmed reads, and additionally, there was no detectable adapter contamination, as confirmed by the FastQC report shown in Figure 1. The initial step for assembling the genome of _Enterococcus faecium_ involved assessing the quality of the raw Illumina short reads. This was achieved by comparing quality metrics from the raw reads and after trimming using Trimmomatic, which is a tool for adapter removal and quality filtering.  These results indicate that the Illumina raw reads had already undergone pre-processing, and therefore did not require further trimming or adapter removal for downstream analyses.

![preprocessing_images](https://github.com/user-attachments/assets/d58e5cdc-bf9a-46c5-b966-e3ba96d7b319)
**Figure 1.** Quality check results, common for all analysed reads: (1) Base statistics; (2) Per base sequence quality; (3) Adapter content

### PacBio and hybrid assembly


For the next step to reconstruct the _Enterococcus faecium_ genome, two complementary assembly strategies were employed: a long-read assembly using PacBio reads, and a hybrid assembly combining Illumina and Oxford Nanopore reads. For the long-read assembly, raw PacBio reads were corrected, trimmed, and assembled using Canu, which enabled the generation of a high-contiguity _de novo_ genome assembly. In parallel, a hybrid assembly was performed using SPAdes with Illumina short reads in combination with Nanopore long reads.
As discussed before, raw Illumina reads were already pre-processed and clean, so these ones were the ones used for the assembly.


### Assembly evaluation

Both genome assemblies were evaluated using the software QUAST, which measures assembly statistics such as N50, total length, and number of contigs. The long-read assembly with Canu produced 9 total contigs, which is similar to the number of final contigs found in the reference article (Zhang et al., 2017) ( 6 from plasmids plus 1 corresponding to the chromosomal sequence), compared to the 79 contigs produced in the hybrid assembly. This high number of contigs obtained can be associated with the inability of the assembler to close some gaps between the contigs and therefore not assembling them together, producing a fragmented assembly. Especially, the chromosomal sequence has been extremely fragmented in the hybrid assembly, as the longest contig is 550,349 long, which is visibly shorter than the actual lenght of the chromosome with 2,765,010 NT. However, the PacBio assembly resulted in a lenght of 2,763,567, meaning that the chromosome has been almost completely produced.
Therefore, the Canu assembly is the one that gives the overall best results and will be used for downstream analyses like SNP calling and functional studies.

|  | Reference | PacBio Assembly | Hybrid Assembly |
|--|-----------|-----------------|-----------------|
| Number of contigs | 7 (6 plasmids + 1 chromosome) | 9 | 79 |
| Largest contig | 2,765,010 (chromosome sequence) | 2,763,567 | 550,349 |

