## Genome assembly

### Illumina reads quality check and pre-processing
As the first step, the quality of raw short reads obatined from Illumina will be assesed and compared to its quality after trimming using Trimmomatic. When analyzing the resulting metrics and scores it was found that these were identical between the raw and after trimming reads, and it was shown that there was no adapter content in the raw reads as shown in figure 1. This indicates that the raw reads used have already been processed and therefore do not need the trimming process with Trimmomatic.

The initial step for assembl  ing the genome of _Enterococcus faecium_ involved assessing the quality of the raw Illumina short reads. This was achieved by comparing quality metrics from the raw weads and after trimming using Trimmomatic, which is a tool for adapter removal and quality filtering. After analyzing the results, no significant differences were observed in terms of quality scores or metrics between the raw and trimmed reads, and additionally, there was no detectable adapter contamination, as confirmed by the FastQC report shown in Figure 1. These results indicate that the Illumina raw reads had already undergone pre-processing, and therefore did not require further trimming or adapter removal for downstream analyses.

![preprocessing_images](https://github.com/user-attachments/assets/d58e5cdc-bf9a-46c5-b966-e3ba96d7b319)
**Figure 1.** Quality check results, common for all analysed reads: (1) Base statistics; (2) Per base sequence quality; (3) Adapter content

### PacBio and hybrid assembly


For the next step to reconstruct the _Enterococcus faecium_ genome, two complementary assembly strategies were employed: a long-read assembly using PacBio reads, and a hybrid assembly combining Illumina and Oxford Nanopore reads. For the long-read assembly, raw PacBio reads were corrected, trimmed, and assembled using Canu, which enabled the generation of a high-contiguity _de novo_ genome assembly. In parallel, a hybrid assembly was performed using SPAdes with Illumina short reads in combination with Nanopore long reads.
As discussed before, raw Illumina reads were already pre-processed and clean, so these ones were the ones used for the assembly.


### Assembly evaluation


Both genome assemblies were evaluated using QUAST, which provides key assembly statistics such as N50, total length, number of contigs, and alignment to a reference genome. The long-read Canu assembly produced a highly contiguous 2.76 Mbp chromosome in a single contig (N50 = 2.76 Mbp), closely matching the complete genome of the _E.faecium_ reference strain (Zhang et al., 2017). This makes it ideal for studying chromosomal features such as the serum-responsive purine biosynthesis cluster or the esp pathogenicity island, which are implicated in virulence and serum adaptation.

However, the Canu assembly failed to recover the full plasmid content, as evidenced by the assembly yielding only 9 contigs, compared to the 7 replicons (1 chromosome + 6 plasmids) reported in the reference genome. This omission could exclude critical elements such as plasmid-borne antibiotic resistance genes like vanA or dfrG.

Conversely, the SPAdes hybrid assembly resulted in a more fragmented genome (27 contigs, N50 = 279 kbp), but showed better potential for capturing plasmid sequences, due to the complementary information provided by long and short reads. Nevertheless, many plasmids remained unresolved, underscoring the limitations of short-read-based plasmid assembly.

Ultimately, the Canu assembly was favored for downstream functional analyses—particularly Tn-seq validation of genes such as pyrK_2 or manY_2—due to its superior chromosomal contiguity and structural accuracy. However, for plasmid analysis, the hybrid SPAdes assembly provided a useful foundation for further investigation. An optimal approach would involve integrating both assemblies, potentially using tools like Unicycler or hybrid-scaffolding pipelines, to achieve a complete, reference-grade genome encompassing both chromosomal and extrachromosomal elements.
