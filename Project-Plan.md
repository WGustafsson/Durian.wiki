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
The raw data will be stored in and accessed from an instance in the UPPMAX cloud computing system (which is also where the more intensive computations will be performed). Soft links to these data will be stored (and accessible when loading the repo in the UPPMAX system) in the folder `/data/`. All metadata about the raw data files will be stored under `/data/metadata/`.

Input and output (non-raw) data for each analysis step will be stored in this repository under `/analyses/`, sorted by analysis step.

All scripts and code files used during the project will be stored in the repository under `/code/`. They too will be sorted by analysis step.



## Analysis Steps
Below, all main steps of the analysis workflow are listed in roughly chronological order, along with the software that will be used, their input and output, estimated analysis running times, and on which platform the analysis will be performed (locally or via the cloud (UPPMAX)).

### Reads Quality Control and Preprocessing
All DNA and most RNA data have already been preprocessed (trimmed) prior to this project. On the untrimmed RNA data, **Trimmomatic** will be applied.\
**Input:** FASTQ file with raw data.
**Output:** FASTQ file with trimmed data.
**Estimated time:** ~50 min per file.
**Platform:** UPPMAX.

Before assembling, a quality control of the raw data must be performed. For the long PacBio reads, this can be done inside **Canu**, the program which will be used for the genome assembly. For the Illumina data, **FASTQC** is suitable.\
**Input:** Raw reads data in FASTA format.\
**Output:** A quality assessment.\
**Estimated time:** ~1 hour.\
**Platform:** Local.

### Genome Assembly
The genome assembly will be performed in **Canu**, a whole-genome shotgun assembler specifically designed for long-read sequencing.\
**Input:** FASTA or FASTQ file with the raw reads data.\
**Output:** A .report file with log data, and a .contigs.fasta file with the main assembly.\
**Estimated time:** 17 hours (4 cores).\
**Platform:** UPPMAX.

### Assembly Correction
When the genome assembly is done, the Illumina short-read data will be aligned to the long-read assembly using **BWA**.\
**Input:** FASTA/FASTQ.\
**Output:** .sam alignment file.\
**Estimated time:** ~5 hours (2 cores).\
**Platform:** UPPMAX.

The alignment will then be used to correct the long-read assembly using **Pilon**. This program will align the short reads against the assembly to find and correct inconsistencies.\
**Estimated time:** 30 minutes.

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
Here follows a list of all the necessary steps in the order they will be performed (started), along with a rough timeframe for major milestones. The time plan is weekly, with week 1 starting Monday, April 9th.

### Weeks 1-2 (genome assembly and quality assessment)
1. **Genome assembly with Canu**
    * This can be started Tuesday week 1 and run overnight until Wednesday (or possibly Thursday).
2. **Illumina read quality control with FASTQC**
    * Can be be done locally Tuesday week 1.
3. **Preprocessing of RNA data with Trimmomatic**
   * Can also be started Tuesday week 1.
4. **Quality assessment of genome assembly with QUAST**
   * Can be started as soon as Canu is finished (Thursday week 1 or possibly week 2).
   * Input data from genome assembly must first be converted to FASTA.
5. **Compare assembly to the original study**
   * Use MUMmerplot with input from MUMmer to align the two assemblies and generate an aligmnent dotplot.
   * Visualize with Gnuplot.
   * Can be done locally as soon as QUAST is finished.
6. **Align short reads to assembly with BWA**
   * Start Tuesday week 2 at the latest.
7. **Correct assembly using short read alignment with Pilon**
   * Can be started as soon as BWA is done (probably during the next work session).
   * Must convert BWA output from .bam to .sam first.
8. **Assembly comparison corrected-uncorrected-article**
   * Same tools as previous comparison.
   * Sometime during week 2.

During these initial weeks, the main bottleneck is the assembly in Canu. It is important to start this as early as possible (Tuesday morning week 2) so that more progress can be made in the first week.

With the goal to finish at least these steps in the first two weeks, there is still some room to deal with potential errors or other hinders that will increase the time spent. The flexibility is also good early due to inexperience with the tools (which increases error risk).

### Weeks 3-4 (Transcriptome assembly, annotation)
1. **Align RNA data to assembled genome using Tophat**
   * Could potentially be started in week 2 if there is time left.
2. **Transcriptome assembly in Trinity**
   * Can be run parallel with the alignment as a separate job
3. Structural annotation with Maker2
   * Time-consuming, should run overnight and start as soon as assembly is done.
4. **Functional annotation with eggNOGmapper**
   * Start when the structural annotation is finished (next work session).

Here, the most time-demanding step is the structural annotation. It should therefore be started with a good time margin.

All in all, this section takes less effective time than the previous block, and there should therefore be plenty of time for potential problems, preparation for future steps and evalutation of results.

### Week 5 (Differential expression analysis)
1. **Read counting with HTSeq**
   * Most time-consuming step.
2. **Differential expression analysis with DESeq2**
   * Run as soon as HTSeq is done (next session).

This week will be fairly light in terms of number of jobs, which should leave time for documentation, evalutation, potential error handling etc.

### Week 6
This week has a large amount of allocated work time, and I leave it as "flex-time" in case something needs redoing. Here is also where I will perform potential extra analyses to expand on the original workflow of the study.