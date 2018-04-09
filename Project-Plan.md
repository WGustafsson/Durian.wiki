# Project Plan

## Project Aim and Research Questions
The goal of the project is to analyze whole genome sequencing (WGS) and transcriptome data of the tropical fruit durian (_Durio zibethinus_), in order to gain understanding of its genomic structure and the genetic explanation of its characteristic smell. The project will mainly replicate the research workflow performed by Tean Teh _et al._ (2017), who were the first to establish a durian genome assembly which will provide a useful future resource. In their study, they also found that pathways involved with production of sulfurs, ethylene and lipids were upregulated in the durian, as well as a connection between the regulation of the enzymes _MGL_  and _ACS_ which are involved in the production of volatile sulfur compounds and ethylene. These substances can all be linked to the typical smell of the 

### Research Questions
The following research questions will be examined during the project:

* Can it be verified that the pathways that produce the components connected to the durian's characteristic smell are upregulated in the fruit, compared to closely related species?

* [TBD]

## Delimitations
This project will, due to limitations in time and computation power, only handle a subset scaffold of the data analyzed in the original study; the part denoted as `scaffold10`.

## The Data
Two major sets of data will be used in this analysis: PacBio and Illumina reads of genomic DNA extracted from the stalk of the durian, and Illumina reads of transcriptome RNA extracted from fruit arils.

### Genomic Data
Long read WGS data were obtained through sequencing with the PacBio RSII on 52 SMRT cells with genomic data from a SMRTbell library. The library was generated from genomic DNA extracted from the fruit stalk of a durian fruit using Plant DNAzol reagent.

Short read data was obtained through sequencing with the Illumina HiSeq 2500 at ~202x coverage, on a prepared TruSeq Nano DNA library.

### Transcriptome Data


### Data Organization
The raw data will be stored in and accessed from an instance in the UPPMAX cloud computing system (which is also where the more intensive computations will be performed). Input and output (non-raw) data for each analysis step will be stored in this repository under `/data/`, labeled by date of creation and analysis step.

All scripts and code files used during the project will be stored in the repository under `/code/`. They will be labeled by date of creation and their application.

## Analysis Steps
Below, all steps of the analysis workflow are listed in roughly chronological order, along with the software that will be used, their input and output, estimated analysis running times, and on which platform the analysis will be performed (locally or cloud/UPPMAX).

### Reads Quality Control and Preprocessing
All DNA and most RNA data have already been preprocessed (trimmed) prior to this project. On the untrimmed RNA data, **Trimmomatic** will be applied.

Before assembling, a quality control of the raw data must be performed. For the long PacBio reads, this can be done inside **Canu**, the program which will be used for the genome assembly. For the Illumina data, **FASTQC** is suitable.

### Genome Assembly
The genome assembly will be performed in **Canu**, a whole-genome shotgun assembler specifically designed for long-read sequencing.\
**Input:** FASTA or FASTQ file with the raw reads data.\
**Output:** A .report file with log data, and a .contigs.fasta file with the main assembly.\
**Estimated time:** 17 hours (4 cores).\
**Platform:** UPPMAX.

### Assembly Correction
When the genome assembly is done, the Illumina short-read data will be used to correct the long-read assembly using **Pilon**. This program will align the short reads against the assembly to find and correct inconsistencies.\
**Estimated time:** 30 minutes

### Assembly Quality Assessment
The quality of both the PacBio long-read assembly and the Illumina short-read data should be evaluated and compared to that of the original authors' assembly. The quality evaluation will be performed using **QUAST**. If the quality of the assembly is deemed too low, the results of the original study will be used for the remaining steps.

### Transcriptome Assembly
The transcriptome will be assembled using **Trinity**. This will later be mapped against the genome in order to \
**Estimated time: 5.5 hours.**

#### Assembly Quality Assessment
The quality of the RNA assembly will be assessed and compared in the same way as for the DNA assembly.

### Structural and Functional Annotation

### Differential Expression Analyses

### Biological Interpretation

## Workflow and Preliminary Time Plan

