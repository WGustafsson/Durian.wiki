# Project Plan

## Project Aim and Research Questions
The goal of the project is to analyze whole genome sequencing (WGS) and transcriptome data of the tropical fruit durian (_Durio zibethinus_), in order to gain understanding of its genomic structure and the genetic explanation of its characteristic smell. The project will mainly replicate the research workflow performed by Tean Teh _et al._ (2017), who were the first to establish a durian genome assembly which will provide a useful future resource. In their study, they also found that pathways involved with production of sulfurs, ethylene and lipids were upregulated in the durian, as well as a connection between the regulation of the enzymes _MGL_  and _ACS_ which are involved in the production of volatile sulfur compounds and ethylene. These substances can all be linked to the typical smell of the fruit.

This project will, due to limitations in time and computation power, only handle a subset of the data analyzed in the original study, the part 

### Research Questions
The following research questions will be examined during the project:

* 

## The Data
Two major sets of data will be used in this analysis: PacBio and Illumina reads of genomic DNA extracted from the stalk of the durian, and Illumina reads of transcriptome RNA extracted from fruit arils.

Both  DNA and RNA data have been trimmed prior to this project.

### Genomic Data
Long read WGS data was obtained through sequencing with the PacBio RSII on 52 SMRT cells with genomic data from a SMRTbell library. The library was generated from genomic DNA extracted from the fruit stalk of a durian fruit using Plant DNAzol reagent.

Short read data was obtained through sequencing with the Illumina HiSeq 2500 at ~202x coverage, on a prepared TruSeq Nano DNA library.

### Transcriptome Data

## Analysis Workflow and Estimated Time
Below, all steps of the workflow are listed chronologically, along with estimated analysis running times. For a detailed preliminary time plan, see the [Project Time Plan](https://github.com/WGustafsson/Durian/wiki/Project-Time-Plan).

### Genome Assembly
The long read WGS data will be assembled using Canu, a whole-genome shotgun assembler designed for long-read sequencing. **Estimated time: 17 hours.**

### Assembly Correction
When the genome assembly (which can be done overnight) is done, the Illumina short-read data will be used to correct the long-read assembly using Pilon. This program will align the short reads against the assembly to find and correct inconsistencies. **Estimated time: 30

### Assembly Quality Assessment
The quality of both the PacBio long-read assembly and the Illumina short-read data should be evaluated and compared to that of the original authors' assembly. The quality evaluation will be performed using QUAST. If the quality of the assembly is deemed too low, the original results will be used for the remaining steps.

### Transcriptome Assembly
The transcriptome will be assembled using Trinity. This will later be mapped against the genome in order to **Estimated time: 5.5 hours.**

**Assembly Quality Assessment**
The quality of the RNA assembly will be assessed and compared in the same way as for the DNA assembly.

### Structural and Functional Annotation


### Differential expression analyses

### Biological interpretation
