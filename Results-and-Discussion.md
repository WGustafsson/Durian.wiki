Here follow brief descriptions of how each analysis step was performed, along with the results (outputs) from the steps and how those results affected further analyses. After that follows a discussion, evaluation, and interpretation of the final results of the experiment as a whole.

# Results

## Preprocessing
Trimmomatic was run on the RNA reads of sample SRR6050095 since these were not preprocessed prior to this project. 

The options used:
* `PE`
    * Because I have paired-end reads
* `LEADING:3 TRAILING:3 SLIDING WINDOW:4:15 MINLEN:36`
    * The standard options as suggested in the manual

### Output
A FASTQ file per direction (forward and reversed) with trimmed reads.

## Reads Quality Control
A quality control was made on the RNA reads as well as the short DNA reads (so, all Illumina reads) from all samples. On the ones that were manually trimmed, one was made before and after trimming respectively, to review the result of Trimmomatic.

For the quality control, FastQC was used.

### Output
An HTML file with a quality report for each read (see `analyses/assembly/transcriptome_assembly/quality_assessment`).

All the preprocessed reads passed the QC with high per base, per tile and per sequence quality scores. The untrimmed reads were not far behind, though they did have slightly lower per tile quality. Trimming the reads did not seem to improve the quality by a noticeable amount.

After this step was done and the report files were evaluated, I decided to used all the RNA reads in further analysis steps due to making the judgement that the quality was high enough.

## Genome Assembly

The raw long DNA reads from scaffold 10 were input into the Canu assembler, using the following options:
* `genomeSize=25m`
    * Estimation of the size of the genome based on quick research on the average plant genome size
* `pacbio-raw`
    * Because the sequencing data are long reads from PacBio, and have not been corrected prior to the assembly

### Output
Primarily a FASTA file containing all the assembled contigs. To evaluate this file, I put it through a quality assessment program.

## Assembly Correction
The short Illumina DNA were first aligned to the fresh assembly using BWA. First, an index of the FASTA file was created using `bwa sort`, and then the alignment was done with `bwa mem` and the following options:
* `-t 2`
    * So the program know to use (max) two threads
* `> /*path-to-file*/align.sam`
   * To tell the program where to save the output alignment

The resulting SAM file was converted to BAM format (mainly for the purpose of saving space), sorted by read position and indexed using SAMtools. The resulting sorted indexed alignment was then corrected using Pilon, which was run with the following options:
* `--genome /*path-to-assembly*/*assembly*.fasta`
    * The genome assembly I want to correct
* `--bam /*path-to-alignment*/*alignment*.bam`
    * The alignment I want to use for correcting
* `--diploid`
    * Because the data is from a diploid organism

### Output
A FASTA file with the corrected assembly. This file was also put through assembly evalutation.

## Assembly Evaluation
An assembly evaluation using QUAST was done on the assembly, both before and after correction with the short reads. This evaluation was done with the original scaffold 10 assembly from the article as reference, which was downloaded from NCBI. QUAST was run with the option:
* `-R /*path-to-reference*/reference.fasta`
    * Because I want to use a reference

### Output
Among a lot of statistics files, a useful HTML format report with the summarized quality evaluation of the assembly.

Comparing the stats before and after correction, most paramaters (# misassemblies, misassembled contig length, genome fraction etc) got slightly better, but were still alarmingly bad. This was confirmed by looking at the alignment of the corrected assembly to the reference: most of the alignment was misassembled, and the pieces that were correct were few and far in between. After seeing this, I made the decision to use the reference assembly for the rest of the project, rather than the one I made myself.

## RNA Mapping
Next, it was time to map the RNA reads to the genome assembly. This was done once for each pair (forward and revers) of reads for each sample, and once with all reads at once, using TopHat.

### Output
Primarily an alignment file per run with the name `accepted_hits.bam".

## Transcriptome Assembly
The alignment of all reads to the genome was used to make a transcriptome assembly in Trinity. The options:
* `--genome_guided_bam /*path-to-alignment*/accepted_hits.bam`
    * Because I did the assembly using a genome alignment rather than raw RNA reads
* `--max_memory 24G`
    * To prevent the job from running out of memory
* `--genome_guided_max_intron`
    * A somewhat arbitrary max intron length (set at the standard suggested by the manual as I couldn't find a more reasonable level)
* `--CPU 4`
    * To tell the job how many threads to use

### Output
A `Trinity-GG.fasta` file with the assembled transcriptome.

## Functional Annotation
I performed a functional annotation pipeline using Maker. I first trained the program using the RNA alignment as transcriptome evidence as well as protein evidence in the form of a FASTA file containing all publicly available _Arabidopsis thaliana_ proteins on NCBI. After this step, I tried to train the built-in gene predictor SNAP to learn from this evidence and find novel genes. This step sadly did not work and I had to proceed with the initial results from Maker.

### Output
A `<genome>.maker.proteins.fasta` and a `<genome>.maker.transcript.fasta` file containing the annotated proteins and transcripts, respectively.

## Functional Annotation
I took the FASTA files generated from the structural annotation and fed them into eggNOG-mapper for functional annotation of the predicted genes.

### Output
The functional annotation from the transcript evidence file generated a tab-separated text file where each annotated gene had information about its most likely match in the eggNOG database.

## Reads counting
To prepare for differential expression analysis, I performed a reads counting of each sample-separate RNA map output from Tophat. These alignment files were first sorted by name in SAMtools. For the reads counting, I used HTSeq-count with the options:
* `-f bam`
    * Because the alignments were in the BAM format
* `-r name`
    * To tell the program that the alignment is sorted by name (sorting by position resulted in out of memory errors)
* `-i ID`
    * To tell HTSeq the name of the gene ID column (default was "gene_id" which was incorrect in my case)
* `-s no`
    * Because my data was not strand-specific

### Output
A textfile for each sample where each row represented a gene and its (absolute) reads count in the alignment.

## Differential Expression Analysis
The HTSeq count data was imported into RStudio, and DESeq2 was run to perform a differential expression analysis on the RNA samples coming from the Musang King cultivar, comparing the aril tissue samples against the others.

### Output
A comma-separated file where each row represented a gene along with its fold change, p-value and other statistics.

## Combining Annotation and Diff.Exp. Results
To better see which genes that were found to be up- or downregulated, I made a python script to cjoin the output from eggNOG-mapper to that of DESeq2. The DESeq2 output contained more data than the functional annotation (~6000 rows vs ~1500), so this is what I did:

1. Remove all columns from the tables except gene id, adjusted p-value and fold change from the DESeq2 results, and most likely gene/protein and its stats (ID, e-value, score) from the functional annotation
1. Remove all rows in the DESeq2 output which had a p-value of "NA"
2. Remove all non-significant rows (p-value > 0.05)
3. Join the remaining rows with the functional annotation output, keeping the data of rows with the same gene ID
4. Save the result in a CSV file

### Output
292 genes remained after these filtering steps (see `code/diff_exp/ann_deseq_genes.csv`).

# Discussion
Out of the 292 signifcant genes, only 14 were upregulated (positive fold change). Out of these, none could specifically be tied to odor-related pathways, which led me to conclude that the answer to my research question,

> Can it be verified that the pathways that produce the components connected to the durian's characteristic smell are upregulated in the fruit, compared to other parts of the plant?

was "no". This may be due to the fact that I only used a subset of the genomic data, and the part I worked with might not contain any genes relevant to those pathways. It may also simply be due to errors and/or low quality in the RNA reads, transcriptome assembly or annotation.

I did, however, find an interesting theme among eight of the 14 upregulated genes: they all coded for proteins that were somehow related to the processes of the central dogma. Some are ribosomal proteins, other are related to the transcriptions, and some are sorting proteins. This might indicate that the fruit has a general higher expression than other parts of the Durian plant, requiring generally higher levels of proteins related to the expression processes. This could probably be verified, but as it stands I am out of time and can only speculate.

If there was more time, I would dedicate that to optimizing the RNA mapping, transcriptome assembly and annotation, since there were quite a few problems with that workflow. First of all I would take greater care to ensure that the RNA reads I use have sufficient quality, rather than just using all of them. Then I would find a way to properly assess the quality of the transcriptome assembly, with or without reference. I would also make sure that the structural annotatin pipeline in Maker works properly, so that a better result could be obtained from there.