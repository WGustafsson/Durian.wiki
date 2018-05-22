Here follow brief descriptions of how each analysis step was performed, along with the results (outputs) from the steps and how those results affected further analyses. After that follows a discussion, evaluation, and interpretation of the final results of the experiment as a whole.

# Results

## Preprocessing
Trimmomatic was run on the RNA reads of sample SRR6050095 since these were not preprocessed prior to this project. 

The options used:
* `PE`
    * Because I have paired-end reads
* `LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36`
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



# Discussion