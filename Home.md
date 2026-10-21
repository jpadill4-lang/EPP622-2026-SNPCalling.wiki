# Auto detect text files and perform LF normalization
* text=auto
# Lab Notebook Wiki — Template

**Instructions:** Copy each the template to your own github wiki. You are welcome to break into multiple pages if that makes it easier for you, just keep all the sections.

**Every command must be copy-pasteable and complete.** Not `ran fastp on the samples`. The actual command, with the actual arguments, in a formatted code block.

**Each command needs a comment.** What are you running and why? No need to be too long, but something like "Running FastQC to check the quality of the reads."

Your Name: Jacob Padilla

Server: -

Repository URL: - 

## Setup

Create directory and symbolically link provided files.


```bash
   #first check if the files are there
    for file in /lustre/isaac24/proj/UTK0505/jpadill4/test2/reads/reads/*fastq.gz
    do
        echo $file
    done

mkdir /lustre/isaac24/proj/UTK0505/jpadill4/test2/analyses
mkdir /lustre/isaac24/proj/UTK0505/jpadill4/test2/check
mkdir /lustre/isaac24/proj/UTK0505/jpadill4/test2/reads
mkdir /lustre/isaac24/proj/UTK0505/jpadill4/test2/ref
#symlink the provided information into your diretories!
ln -s /lustre/isaac24/proj/UTK0505/test2/ref
ln -s /lustre/isaac24/proj/UTK0505/test2/check
ln -s /lustre/isaac24/proj/UTK0505/test2/reads
```

## Step 1: Quality Control (FastQC + MultiQC)

### Commands

Comments 

```
#now make your directory for your fastqc and cd into it
cd /lustre/isaac24/proj/UTK0505/jpadill4/test2/analyses
mkdir 01_fastqc
cd 01_fastqc

#make sure to activate your conda environment, or these next steps won't work!
conda activate snps

which fastqc
mkdir Sample_A_R1.
fastqc ../../reads/reads/Sample_A_R1.fastq.gz -o Sample_A_R1/

#we can start off with one
scp jpadill4@login.isaac.utk.edu:/lustre/isaac24/proj/UTK0505/jpadill4/test2/analyses/01_fastqc/Sample_A_R1/\*html .

#then our loop to run all of them through fastqc, and then multiqc to summarize the results
for file in *fastq.gz
do
    fastqc -t 2 $file
done

 mkdir fastqc_results

for file in /lustre/isaac24/proj/UTK0505/jpadill4/test2/reads/reads/*fastq.gz
do
    fastqc -t 2 -o /lustre/isaac24/proj/UTK0505/jpadill4/test2/reads/fastqc_results $file
done


for file in /lustre/isaac24/proj/UTK0505/jpadill4/test2/reads/reads/*html
do
    fastqc -t 2 -o /lustre/isaac24/proj/UTK0505/jpadill4/test2/reads/fastqc_results $file
done

multiqc .
#make sure to do this in your terminal to access it from your local machine!
scp jpadill4@login.isaac.utk.edu:/lustre/isaac24/proj/UTK0505/jpadill4/test2/reads/multiqc_report.html .
```

MultiQC gives a rounded number for total reads and does not report total bases per sample. To find out those numbers use this:

```
for f in *.fastq.gz; do
  echo -ne "$f\t"
  zcat "$f" | awk 'NR%4==2{r++; b+=length($0)} END{printf "%d\t%d\t%.1f\n", r, b, b/r}'
done | column -t
```

This gives the total reads, then the total bases, then the average read length for each file.

### Results

MultiQC report path and name: `scp jpadill4@login.isaac.utk.edu:/lustre/isaac24/proj/UTK0505/jpadill4/test2/analyses/02_fastp/multiqc_report.html .`

One sample has adapter and polyG issues, one sample has low quality, one sample has low coverage, and one is problem free. Label each sample below with its quality issues.
For each sample, report R1 + R2.

| Sample | Total reads | Total bases | Quality issues? |
| --- | --- | --- | --- |
| A | ~800k| 12.1Mb| good |
| B | ~150k| 11.8Mb| \mean coverage is lower than others 4.0x |
| C | ~800k| 12.1Mb|  good|
| D | ~800k | 12.1Mb| mean quality is lower than others 21.3 |

## Step 2: Read Trimming and Filtering (fastp)

WARNING: Because these reads are simulated, fastp fails to identify that they need poly-G tail trimming. Turn that on with a flag.

ADVICE: Its easier to compare the reads pre and post trimming if you run multiqc on the results of fastqc of the trimmed files (and do not use the .json files from fastp).

### Commands

Comments 

```
cd /lustre/isaac24/proj/UTK0505/jpadill4/test2/analyses
mkdir 02_fastp
cd /lustre/isaac24/proj/UTK0505/jpadill4/test2/analyses/02_fastp/
ln -s ../../reads/reads/*gz .
mkdir fastp_trimmed

zcat Sample_A_R2.fastq.gz | head -n 16

## Run all files through fastp
for R1 in *_R1.fastq.gz
do
    basename=$(echo "$R1" | sed 's/_R1.fastq.gz//')
    echo $R1
    echo $basename
done

## Run all files through fastp
for R1 in *_R1.fastq.gz
do
    basename=$(echo "$R1" | xargs basename | sed 's/_R1.fastq.gz//')
    echo $R1
    echo $basename


    echo "fastp   --in1 ${basename}_R1.fastq.gz \
        --out1 ${basename}_R1.trimmed.fastq.gz \
        --in2 ${basename}_R2.fastq.gz \
        --out2 ${basename}_R2.trimmed.fastq.gz \
        --detect_adapter_for_pe \
        --thread 2 \
        --json ${basename}.fastp.json \
        --html ${basename}.fastp.html
    "
done

# now you can run all files through fastp
for R1 in *_R1.fastq.gz
 do
    basename=$(echo "$R1" | sed 's/_R1.fastq.gz//')
    echo $R1
    echo $basename


    fastp   --in1 ${basename}_R1.fastq.gz \
        --out1 ${basename}_R1.trimmed.fastq.gz \
        --in2 ${basename}_R2.fastq.gz \
        --out2 ${basename}_R2.trimmed.fastq.gz \
        --detect_adapter_for_pe \
        --thread 2 \
        --json ${basename}.fastp.json \
        --html ${basename}.fastp.html
    
done

```

MultiQC gives a rounded number for total reads and does not report total bases per sample. To find out those numbers use this:

```
for f in *.fastq.gz; do
  echo -ne "$f\t"
  zcat "$f" | awk 'NR%4==2{r++; b+=length($0)} END{printf "%d\t%d\t%.1f\n", r, b, b/r}'
done | column -t
```

This gives the total reads, then the total bases, then the average read length for each file.

### Results

MultiQC report path and name: `scp jpadill4@login.isaac.utk.edu:/lustre/isaac24/proj/UTK0505/jpadill4/test2/analyses/02_fastp/multiqc_report.html .`

For each sample, report R1 + R2. Use the reference genome size above to calculate coverage.

| Sample | Reads before | Reads after | Mean length before | Mean length after |
| --- | --- | --- | --- | --- |
| A | 0.8M | 1.6M | 150bp| 150bp |
| B | 0.15M | 0.3M | 150bp | 150bp |
| C |0.8| 1.6M | 150bp| 150bp|
| D | 0.8 | 1.6M | 150bp | 150bp |

## Step 3: Alignment (bwa-mem2 + samtools)

### Commands
Comments 

```
#now time for bwamem2! lets make some directories and cd into them, like last time!
mkdir 03_bwamem2
cd 03_bwamem2

#don't forget to symlink the reference genome and index it!
ln -s /lustre/isaac24/proj/UTK0505/jpadill4/test2/ref/ref/sacCer3.fa* .
bwa-mem2 index sacCer3.fa

#if you don't have to index, you can just symlink the trimmed fastq files into this directory and run bwa-mem2 on them.
ln -s /lustre/isaac24/proj/UTK0505/jpadill4/test2/analyses/02_fastp/*trimmed.fastq.gz .

#back to the fun part! We could run bwa-mem2 on each sample individually, like this, but a loop is much more efficient for larger datasets.
bwa-mem2 mem \
sacCer3.fa \
 Sample_A_R1.trimmed.fastq.gz \
 Sample_A_R2.trimmed.fastq.gz \
 > Sample_A.sam

bwa-mem2 mem \
sacCer3.fa \
 Sample_B_R1.trimmed.fastq.gz \
 Sample_B_R2.trimmed.fastq.gz \
 > Sample_B.sam

 bwa-mem2 mem \
sacCer3.fa \
 Sample_C_R1.trimmed.fastq.gz \
 Sample_C_R2.trimmed.fastq.gz \
 > Sample_C.sam

 bwa-mem2 mem \
sacCer3.fa \
 Sample_D_R1.trimmed.fastq.gz \
 Sample_D_R2.trimmed.fastq.gz \
 > Sample_D.sam

 bwa-mem2 mem \
-t 2 \
sacCer3.fa \
Sample_A_R1.trimmed.fastq.gz \
Sample_A_R2.trimmed.fastq.gz \
| \
samtools sort \
-@ 2 \
-o Sample_A.sorted.bam \

#Now we can Loop over every trimmed R1 file.
for R1 in /lustre/isaac24/proj/UTK0505/jpadill4/test2/analyses/03_bwamem2/*_R1.trimmed.fastq.gz
do
    # Get R2 name by switching R1 with R2, retaining the full path
    R2="${R1/_R1/_R2}"

    # Find the short sample name - no path
    # first, extract the filename from a full file path.
    # The ## tells Bash to find the longest possible match from
    # the beginning of the string and delete it.
    # The */ matches any text ending with a forward slash.
    Sample_="${R1##*/}"
    # second, remove _R1.trimmed.fastq.gz from the file name
   Sample_="${Sample_%_R1.trimmed.fastq.gz}"

    echo "$R1"
    echo "$R2"
    echo "$Sample_"

    bwa-mem2 mem \
        sacCer3.fa \
        -t 2 \
        $R1 \
        $R2 \
      | samtools sort \
        -@ 2 \
        -o $Sample_.sorted.bam \
        -

    ## Build an index
    samtools index "$Sample_.sorted.bam"

done

for r1 in *_R1.trimmed.fastq.gz; do
    # Extract the unique sample base name (e.g., 21_FP_OH_FSB_F_10)
    sample=$(basename "$r1" _R1.trimmed.fastq.gz)
    
    echo "Processing sample: $sample"
    
    # Run the alignment and pipe directly to sorted BAM
    bwa-mem2 mem \
        -t 2 \
        Sample_A_* \
        "${sample}_R1.trimmed.fastq.gz" \
        "${sample}_R2.trimmed.fastq.gz" \
    | samtools sort \
        -@ 2 \
        -o "${sample}.sorted.bam" \
        -
done

for bamfile in *bam
do
	# The ${VAR%pattern} syntax removes "pattern" from the END of the value.
	SAMPLE=${bamfile%.sorted.bam}
	echo $SAMPLE

	samtools stats -@ 2 $bamfile > $SAMPLE.stats.txt
	samtools flagstat -@ 2 $bamfile > $SAMPLE.flagstat.txt
	samtools coverage $bamfile > $SAMPLE.coverage.txt

done
```


### Results

MultiQC report path and name: `scp jpadill4@login.isaac.utk.edu:/lustre/isaac24/proj/UTK0505/jpadill4/test2/analyses/03_bwamem2/multiqc_report.html .`

| Sample | % mapped | % properly paired | Mean depth |
| --- | --- | --- | --- |
| A | 100% | 100% | 20.0x |
| B | 100%| 100% | 4.0x |
| C | 100% | 100%| 16.5x |
| D | 100% | 100% | 19.1x |

## Step 4: Variant Calling (bcftools mpileup + call)

### Commands

Comments 

```
#make sure to instal and activate bcftools in your conda environment before running the next steps!
conda install bioconda::bcftools

cd /lustre/isaac24/proj/UTK0505/jpadill4/test2/analyses/ 
mkdir 04_bcftools
cd 04_bcftools

bcftools mpileup \
  -f /lustre/isaac24/proj/UTK0505/jpadill4/test2/analyses/03_bwamem2/sacCer3.fa \
  -a AD,ADF,ADR,DP,SP \     
  -q 5 \
  -d 250 \
  -Ou \
  ../03_bwamem2/*.sorted.bam \
| bcftools call \
  -mv \
  -Oz \
  -o sacCer3_multisample_variants.bcf.gz
```

### Results

bcftools stats report path and name: `/lustre/isaac24/proj/UTK0505/jpadill4/test2/analyses/03_bwamem2/acCer3_multisample_variants.bcf.gz`

## Step 5: Filtering (bcftools filter)

### Commands

I am going to try a gentle filtering and more stingent filtering. (WARNING: These are different filters than what we have seen in class.)

Gentle: exclude variants with a QUAL less than 20 or less than 5 total read depth across all samples.

Stringent: exclude variants with a QUAL less than 30 or less than 10 total read depth across all samples or a site level mapping quality (root mean square) of less than 40

```bash
#gentle filtering
bcftools filter -e 'QUAL < 20 || INFO/DP < 5' -O b -o gentle_filtered.bcf sacCer3_multisample_variants.bcf.gz

#stringent filtering
bcftools filter -e 'QUAL < 30 || INFO/DP < 10 || INFO/MQ < 40' -O v -o stringent_filtered.bcf sacCer3_multisample_variants.bcf.gz

```

```bash
bcftools view gentle_filtered.bcf | less -S
bcftools view stringent_filtered.bcf | less -S

ls ../03_bwamem2/*bam > bam_list.txt

bcftools mpileup \
  -Ou \
  -q 5 \
  -b bam_list.txt \
  -f /lustre/isaac24/proj/UTK0505/jpadill4/test2/ref/ref/sacCer3.fa \
  -a AD,ADF,ADR,DP,SP | \
bcftools call \
  -m \
  -v \
  -Oz \
  -o module2_data.raw.vcf.gz 

bcftools stats  module2_data.raw.vcf.gz > module2_data.raw.stats.txt
bcftools filter -i 'TYPE="snp" & INFO/MQ>=40 & FORMAT/DP>=10' -o module2_data.filteredMQ40DP10.vcf.gz module2_data.raw.vcf.gz
bcftools stats module2_data.filteredMQ40DP10.vcf.gz > module2_data.filteredMQ40DP10.stats.txt
```

### Results

bcftools stats report path and name for gentle filtering: `_______`

bcftools stats report path and name: for stringent filtering: `_______`

| VCF | number of SNPs |
| --- | --- |
| raw | \- |
| gentle | \- |
| stringent | \- |

## Step 6: Evaluation Against the Truth Set

### Commands

Link to the provided evaluate_snps_v4.py and truth_snps.vcf. Find the precision, recall and F1 for gently filtered and stringently filtered SNP sets.

Example of how to run evaluate_snps_v4.py:

```bash
python3 evaluate_snps_v4.py \
    --truth truth_snps.vcf --calls <yourvcffile> \
    --all-samples --tag strict --outdir outdir
```

```
code
```

## Directory structure

From `this folder` that holds all my analysis, here is the directory structure (paste the output of: `tree .`):

```
#output of tree command:
```

### Results

| Sample | Filter | TP | FP | FN | Precision | Recall | F1 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| A | raw | \- | \- | \- | \- | \- | \- |
| A | gentle | \- | \- | \- | \- | \- | \- |
| A | strict | \- | \- | \- | \- | \- | \- |
| B | raw | \- | \- | \- | \- | \- | \- |
| B | gentle | \- | \- | \- | \- | \- | \- |
| B | strict | \- | \- | \- | \- | \- | \- |
| C | raw | \- | \- | \- | \- | \- | \- |
| C | gentle | \- | \- | \- | \- | \- | \- |
| C | strict | \- | \- | \- | \- | \- | \- |
| D | raw | \- | \- | \- | \- | \- | \- |
| D | gentle | \- | \- | \- | \- | \- | \- |
| D | strict | \- | \- | \- | \- | \- | \- |

## Assignment Analysis - Questions to answer

Minimum one paragraph each.

> How did samples differ from each other in read count versus in read quality? Why does each matter for SNP calling?

> What are the relative merits and drawbacks of filtering? Interpret the above chart in terms of the original quality issues, and how those yielded different outcomes. When is filtering a good idea vs when it is it a bad idea? Think specifically about false positives vs false negatives.

> Pick **two false negatives** and **two false positives**, from any sample. For each, tell me the sample, tell me the chromosome and coordinate location, put in a screenshot of IGV or JBrowse, and explain the specific cause of the FN or FP call.

## AI Analysis - Pipeline Audit

This is an evaluation of the pipeline you generated at the beginning of the learning module. Provide full sentences and thoughtful rationale.

Model used:

Date generated:

Exact prompt:

Minimum one paragraph each.

> Three things it got right.

> Three things you don't understand and would want to learn more about before using. Or do you understand all of it? If so be ready to answer questions about it.

> How specifically would you assess the results of this pipeline for accuracy?

> What did the labs teach you that turned out to matter for evaluating the AI-generated code?

> What is the value of learning about a computational genomics task before using AI for it — or is there none?
