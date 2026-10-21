# Auto detect text files and perform LF normalization
* text=auto
# Lab Notebook Wiki — Template

**Instructions:** Copy each the template to your own github wiki. You are welcome to break into multiple pages if that makes it easier for you, just keep all the sections.

**Every command must be copy-pasteable and complete.** Not `ran fastp on the samples`. The actual command, with the actual arguments, in a formatted code block.

**Each command needs a comment.** What are you running and why? No need to be too long, but something like "Running FastQC to check the quality of the reads."

Your Name: Jacob Padilla

Server: - jpadill4

Repository URL: - https://github.com/jpadill4-lang/EPP622-2026-SNPCalling/wiki/Home/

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
bcftools filter -e 'QUAL < 20 || INFO/DP < 5' -O v -o gentle_filtered.bcf sacCer3_multisample_variants.bcf.gz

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

bcftools stats report path and name for gentle filtering: `scp jpadill4@login.isaac.utk.edu:/lustre/isaac24/proj/UTK0505/jpadill4/test2/analyses/04_bcftools/gentle_filtered.bcf .`

bcftools stats report path and name: for stringent filtering: `scp jpadill4@login.isaac.utk.edu:/lustre/isaac24/proj/UTK0505/jpadill4/test2/analyses/04_bcftools/stringent_filtered.bcf .`


| VCF | number of SNPs |
| --- | --- |
| raw |4919|
| gentle |230218|
| stringent |230218|

## Step 6: Evaluation Against the Truth Set

### Commands

Link to the provided evaluate_snps_v4.py and truth_snps.vcf. Find the precision, recall and F1 for gently filtered and stringently filtered SNP sets.

Example of how to run evaluate_snps_v4.py:

```bash
doneref/evaluate_snps_v4.py .
ln -s /lustre/isaac24/proj/UTK0505/jpadill4/test2/check/check/truth_snps.vcf .
ln -s /lustre/isaac24/proj/UTK0505/jpadill4/test2/check/check/evaluate_snps_v4.py .

python3 evaluate_snps_v4.py \
    --truth truth_snps.vcf --calls module2_data.raw.vcf.gz \
    --all-samples --tag strict --outdir outdir

python3 evaluate_snps_v4.py \
    --truth truth_snps.vcf --calls module2_data.raw.vcf.gz \
    --all-samples --tag gentle --outdir outdir

python3 evaluate_snps_v4.py \
    --truth truth_snps.vcf --calls module2_data.raw.vcf.gz \
    --all-samples --tag raw --outdir outdir
```

```
code
```

## Directory structure

From `this folder` that holds all my analysis, here is the directory structure (paste the output of: `tree .`):

```
#output of tree command:
.
├── analyses
│   ├── 01_fastqc
│   │   ├── Sample_A_R1
│   │   │   ├── Sample_A_R1_fastqc.html
│   │   │   └── Sample_A_R1_fastqc.zip
│   │   └── Sample_A_R1_fastqc.html
│   ├── 02_fastp
│   │   ├── fastp_trimmed
│   │   ├── multiqc_data
│   │   │   ├── fastp_filtered_reads_plot.txt
│   │   │   ├── fastp-insert-size-plot.txt
│   │   │   ├── fastp-seq-content-gc-plot_Read_1_After_filtering.txt
│   │   │   ├── fastp-seq-content-gc-plot_Read_1_Before_filtering.txt
│   │   │   ├── fastp-seq-content-gc-plot_Read_2_After_filtering.txt
│   │   │   ├── fastp-seq-content-gc-plot_Read_2_Before_filtering.txt
│   │   │   ├── fastp-seq-content-n-plot_Read_1_After_filtering.txt
│   │   │   ├── fastp-seq-content-n-plot_Read_1_Before_filtering.txt
│   │   │   ├── fastp-seq-content-n-plot_Read_2_After_filtering.txt
│   │   │   ├── fastp-seq-content-n-plot_Read_2_Before_filtering.txt
│   │   │   ├── fastp-seq-quality-plot_Read_1_After_filtering.txt
│   │   │   ├── fastp-seq-quality-plot_Read_1_Before_filtering.txt
│   │   │   ├── fastp-seq-quality-plot_Read_2_After_filtering.txt
│   │   │   ├── fastp-seq-quality-plot_Read_2_Before_filtering.txt
│   │   │   ├── llms-full.txt
│   │   │   ├── multiqc_citations.txt
│   │   │   ├── multiqc_data.json
│   │   │   ├── multiqc_fastp.txt
│   │   │   ├── multiqc_general_stats.txt
│   │   │   ├── multiqc.log
│   │   │   ├── multiqc.parquet
│   │   │   ├── multiqc_software_versions.txt
│   │   │   └── multiqc_sources.txt
│   │   ├── multiqc_report.html
│   │   ├── Sample_A.fastp.html
│   │   ├── Sample_A.fastp.json
│   │   ├── Sample_A_R1.fastq.gz -> ../../reads/reads/Sample_A_R1.fastq.gz
│   │   ├── Sample_A_R1.trimmed.fastq.gz
│   │   ├── Sample_A_R2.fastq.gz -> ../../reads/reads/Sample_A_R2.fastq.gz
│   │   ├── Sample_A_R2.trimmed.fastq.gz
│   │   ├── Sample_B.fastp.html
│   │   ├── Sample_B.fastp.json
│   │   ├── Sample_B_R1.fastq.gz -> ../../reads/reads/Sample_B_R1.fastq.gz
│   │   ├── Sample_B_R1.trimmed.fastq.gz
│   │   ├── Sample_B_R2.fastq.gz -> ../../reads/reads/Sample_B_R2.fastq.gz
│   │   ├── Sample_B_R2.trimmed.fastq.gz
│   │   ├── Sample_C.fastp.html
│   │   ├── Sample_C.fastp.json
│   │   ├── Sample_C_R1.fastq.gz -> ../../reads/reads/Sample_C_R1.fastq.gz
│   │   ├── Sample_C_R1.trimmed.fastq.gz
│   │   ├── Sample_C_R2.fastq.gz -> ../../reads/reads/Sample_C_R2.fastq.gz
│   │   ├── Sample_C_R2.trimmed.fastq.gz
│   │   ├── Sample_D.fastp.html
│   │   ├── Sample_D.fastp.json
│   │   ├── Sample_D_R1.fastq.gz -> ../../reads/reads/Sample_D_R1.fastq.gz
│   │   ├── Sample_D_R1.trimmed.fastq.gz
│   │   ├── Sample_D_R2.fastq.gz -> ../../reads/reads/Sample_D_R2.fastq.gz
│   │   └── Sample_D_R2.trimmed.fastq.gz
│   ├── 03_bwamem2
│   │   ├── multiqc_data
│   │   │   ├── llms-full.txt
│   │   │   ├── multiqc_citations.txt
│   │   │   ├── multiqc_data.json
│   │   │   ├── multiqc_general_stats.txt
│   │   │   ├── multiqc.log
│   │   │   ├── multiqc.parquet
│   │   │   ├── multiqc_samtools_coverage.txt
│   │   │   ├── multiqc_samtools_flagstat.txt
│   │   │   ├── multiqc_samtools_stats.txt
│   │   │   ├── multiqc_software_versions.txt
│   │   │   ├── multiqc_sources.txt
│   │   │   ├── samtools_alignment_plot.txt
│   │   │   ├── samtools-coverage_Bases.txt
│   │   │   ├── samtools-coverage_BQ.txt
│   │   │   ├── samtools-coverage_Coverage.txt
│   │   │   ├── samtools-coverage_Mean_depth.txt
│   │   │   ├── samtools-coverage_MQ.txt
│   │   │   ├── samtools-coverage_Reads.txt
│   │   │   ├── samtools-coverage-table.txt
│   │   │   ├── samtools-flagstat-pct-table.txt
│   │   │   ├── samtools-flagstat-table.txt
│   │   │   ├── samtools_insert_size.txt
│   │   │   └── samtools-stats-dp.txt
│   │   ├── multiqc_report.html
│   │   ├── sacCer3.fa -> /lustre/isaac24/proj/UTK0505/jpadill4/test2/ref/ref/sacCer3.fa
│   │   ├── sacCer3.fa.0123
│   │   ├── sacCer3.fa.amb
│   │   ├── sacCer3.fa.ann
│   │   ├── sacCer3.fa.bwt.2bit.64
│   │   ├── sacCer3.fa.fai -> /lustre/isaac24/proj/UTK0505/jpadill4/test2/ref/ref/sacCer3.fa.fai
│   │   ├── sacCer3.fa.pac
│   │   ├── Sample_A.coverage.txt
│   │   ├── Sample_A.flagstat.txt
│   │   ├── Sample_A_R1.trimmed.fastq.gz -> /lustre/isaac24/proj/UTK0505/jpadill4/test2/analyses/02_fastp/Sample_A_R1.trimmed.fastq.gz
│   │   ├── Sample_A_R2.trimmed.fastq.gz -> /lustre/isaac24/proj/UTK0505/jpadill4/test2/analyses/02_fastp/Sample_A_R2.trimmed.fastq.gz
│   │   ├── Sample_A.sam
│   │   ├── Sample_A.sorted.bam
│   │   ├── Sample_A.sorted.bam.bai
│   │   ├── Sample_A.stats.txt
│   │   ├── Sample_B.coverage.txt
│   │   ├── Sample_B.flagstat.txt
│   │   ├── Sample_B_R1.trimmed.fastq.gz -> /lustre/isaac24/proj/UTK0505/jpadill4/test2/analyses/02_fastp/Sample_B_R1.trimmed.fastq.gz
│   │   ├── Sample_B_R2.trimmed.fastq.gz -> /lustre/isaac24/proj/UTK0505/jpadill4/test2/analyses/02_fastp/Sample_B_R2.trimmed.fastq.gz
│   │   ├── Sample_B.sam
│   │   ├── Sample_B.sorted.bam
│   │   ├── Sample_B.sorted.bam.bai
│   │   ├── Sample_B.stats.txt
│   │   ├── Sample_C.coverage.txt
│   │   ├── Sample_C.flagstat.txt
│   │   ├── Sample_C_R1.trimmed.fastq.gz -> /lustre/isaac24/proj/UTK0505/jpadill4/test2/analyses/02_fastp/Sample_C_R1.trimmed.fastq.gz
│   │   ├── Sample_C_R2.trimmed.fastq.gz -> /lustre/isaac24/proj/UTK0505/jpadill4/test2/analyses/02_fastp/Sample_C_R2.trimmed.fastq.gz
│   │   ├── Sample_C.sam
│   │   ├── Sample_C.sorted.bam
│   │   ├── Sample_C.sorted.bam.bai
│   │   ├── Sample_C.stats.txt
│   │   ├── Sample_D.coverage.txt
│   │   ├── Sample_D.flagstat.txt
│   │   ├── Sample_D_R1.trimmed.fastq.gz -> /lustre/isaac24/proj/UTK0505/jpadill4/test2/analyses/02_fastp/Sample_D_R1.trimmed.fastq.gz
│   │   ├── Sample_D_R2.trimmed.fastq.gz -> /lustre/isaac24/proj/UTK0505/jpadill4/test2/analyses/02_fastp/Sample_D_R2.trimmed.fastq.gz
│   │   ├── Sample_D.sam
│   │   ├── Sample_D.sorted.bam
│   │   ├── Sample_D.sorted.bam.bai
│   │   └── Sample_D.stats.txt
│   └── 04_bcftools
│       ├── bam_list.txt
│       ├── evaluate_snps_v4.py -> /lustre/isaac24/proj/UTK0505/jpadill4/test2/check/check/evaluate_snps_v4.py
│       ├── gentle_filtered.bcf
│       ├── module2_data.filteredMQ40DP10.stats.txt
│       ├── module2_data.filteredMQ40DP10.vcf.gz
│       ├── module2_data.raw.stats.txt
│       ├── module2_data.raw.vcf.gz
│       ├── outdir
│       │   ├── Sample_A_strict_false_negatives.tsv
│       │   ├── Sample_A_strict_false_positives.tsv
│       │   ├── Sample_A_strict_genotype_confusion.tsv
│       │   ├── Sample_B_strict_false_negatives.tsv
│       │   ├── Sample_B_strict_false_positives.tsv
│       │   ├── Sample_B_strict_genotype_confusion.tsv
│       │   ├── Sample_C_strict_false_negatives.tsv
│       │   ├── Sample_C_strict_false_positives.tsv
│       │   ├── Sample_C_strict_genotype_confusion.tsv
│       │   ├── Sample_D_strict_false_negatives.tsv
│       │   ├── Sample_D_strict_false_positives.tsv
│       │   ├── Sample_D_strict_genotype_confusion.tsv
│       │   └── summary_all_runs.tsv
│       ├── sacCer3_multisample_variants.bcf.gz
│       ├── sacCer3_multisample_variants.vcf.gz
│       ├── stringent_filtered.bcf
│       └── truth_snps.vcf -> /lustre/isaac24/proj/UTK0505/jpadill4/test2/check/check/truth_snps.vcf
├── check
│   └── check -> /lustre/isaac24/proj/UTK0505/test2/check
├── reads
│   ├── 02_fastp
│   │   └── fastp_trimmed
│   ├── fastqc_results
│   │   ├── Sample_A_R1_fastqc.html
│   │   ├── Sample_A_R1_fastqc.zip
│   │   ├── Sample_A_R2_fastqc.html
│   │   ├── Sample_A_R2_fastqc.zip
│   │   ├── Sample_B_R1_fastqc.html
│   │   ├── Sample_B_R1_fastqc.zip
│   │   ├── Sample_B_R2_fastqc.html
│   │   ├── Sample_B_R2_fastqc.zip
│   │   ├── Sample_C_R1_fastqc.html
│   │   ├── Sample_C_R1_fastqc.zip
│   │   ├── Sample_C_R2_fastqc.html
│   │   ├── Sample_C_R2_fastqc.zip
│   │   ├── Sample_D_R1_fastqc.html
│   │   ├── Sample_D_R1_fastqc.zip
│   │   ├── Sample_D_R2_fastqc.html
│   │   └── Sample_D_R2_fastqc.zip
│   ├── multiqc_data
│   │   ├── fastqc_adapter_content_plot.txt
│   │   ├── fastqc_overrepresented_sequences_plot.txt
│   │   ├── fastqc_per_base_n_content_plot.txt
│   │   ├── fastqc_per_base_sequence_quality_plot.txt
│   │   ├── fastqc_per_sequence_gc_content_plot_Counts.txt
│   │   ├── fastqc_per_sequence_gc_content_plot_Percentages.txt
│   │   ├── fastqc_per_sequence_quality_scores_plot.txt
│   │   ├── fastqc_sequence_counts_plot.txt
│   │   ├── fastqc_sequence_duplication_levels_plot.txt
│   │   ├── fastqc-status-check-heatmap.txt
│   │   ├── fastqc_top_overrepresented_sequences_table.txt
│   │   ├── llms-full.txt
│   │   ├── multiqc_citations.txt
│   │   ├── multiqc_data.json
│   │   ├── multiqc_fastqc.txt
│   │   ├── multiqc_general_stats.txt
│   │   ├── multiqc.log
│   │   ├── multiqc.parquet
│   │   ├── multiqc_software_versions.txt
│   │   └── multiqc_sources.txt
│   ├── multiqc_report.html
│   └── reads -> /lustre/isaac24/proj/UTK0505/test2/reads
└── ref
    └── ref -> /lustre/isaac24/proj/UTK0505/test2/ref
```

### Results

| Sample | Filter | TP | FP | FN | Precision | Recall | F1 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| A | raw |4,875|0|125|1.0000|0.9750|0.9873|
| A | gentle |4,875|0|125|1.000|0.9750|0.9873|
| A | strict |4,875|0|125|1.0000|0.9750|0.9873|
| B | raw |4,422|23|578|0.9948|0.8844|0.9364|
| B | gentle |4,422|23|578|0.9948|0.8844|0.9364|
| B | strict |4,422| 23|578|0.9948|0.8844| 0.9364|
| C | raw |4,871|2|129|0.9996| 0.9742|0.9867|
| C | gentle |4,871|2|129|0.9996|0.9742|0.9867|
| C | strict |4,871|2||129|0.9996|0.9867|
| D | raw |4,858|14|142|0.9971|0.9716|0.9842|
| D | gentle |4,858|14|142|0.9971|0.9716|0.9842|
| D | strict |4,858|14|142|0.9971|0.9716|0.9842|

## Assignment Analysis - Questions to answer

Minimum one paragraph each.

> How did samples differ from each other in read count versus in read quality? Why does each matter for SNP calling?

The samples differed in read count very little overall. The most obvious exception to this is B 1.3M reads less than the other three. Sample C ended up have a higher percentage of duplication than the others, being 1.2%. This can be explained by the fact that this sample also had the highest amount of the adapter. Sample D had lower quality as the sequence got longer, which is not uncommon for the last sample in a long list of samples. This context is important to understand why there might be a lower quality. This matters for SNP quality because this information is crucial to understanding which are genuine mutations that a researcher may want to write about, versus a potential common error.

> What are the relative merits and drawbacks of filtering? Interpret the above chart in terms of the original quality issues, and how those yielded different outcomes. When is filtering a good idea vs when it is it a bad idea? Think specifically about false positives vs false negatives.

The relative merits of filtering is the ability to differentiate the unintentional errors that are bound to occur when working with biological systems. While the drawbacks depend on how aggressive your filtering is, as if you are too aggressive you run the risk that of losing some of the interesting layers to your data that may be on the border of your filters. The original quality issues were not relevant after the filtering, and false negatives went down by a lot, but it gave us significantly less data to work with. Its a good idea with longer reads and when you really cannot afford having false positives, while if you already have short reads and you want to get rid of false positives.

> Pick **two false negatives** and **two false positives**, from any sample. For each, tell me the sample, tell me the chromosome and coordinate location, put in a screenshot of IGV or JBrowse, and explain the specific cause of the FN or FP call.



## AI Analysis - Pipeline Audit

This is an evaluation of the pipeline you generated at the beginning of the learning module. Provide full sentences and thoughtful rationale.

Model used: Gemini 3.6 Flash

Date generated: September 15, 2026

Exact prompt: write me a complete short-read SNP calling pipeline for a haploid fungal genome, starting from paired FASTQ and ending at a filtered VCF. 

Minimum one paragraph each.

> Three things it got right.

This AI model got many things right! The main difference is in studying haploids versus diploids which is part of the reason why the code may be a bit different, but there are a lot of more minor differences. One of the things that the AI got right was to begin with creating the directories, even though the directories were named a lot differently. The AI better than me with the SAM and BAM files, the AI used much cleaner pathways in order to create an even more approachable SAM and BAM file pathway. Another thing that the AI got correct was the the vcf filtering as it very clearly went through and used the correct commands to attain a very similar response as I did. 

> Three things you don't understand and would want to learn more about before using. Or do you understand all of it? If so be ready to answer questions about it.

There was a lot that I did not understand, mostly due to my strict adherence to the labs in class and general lack of proficiency with the subject. But to call out three specific things should not be too challenging. There seems to be a general lack of loops within the code which in turn affects the structure of the code, like in the case of the fastp code it is really challenging to for me to follow due to being so different from our lab's code. There is also the additional factor of me not understanding why the AI agent chose to index the samples when it did, as I just indexed it as soon as possible, while I presume the AI agent specifically only did it before it was crucial to the project. The other aspect of this code that I found confusing was the SAM and BAM files area, as I did personally struggle with it already, but seeing it put in this format only served to further entrench my confusion. 

> How specifically would you assess the results of this pipeline for accuracy?

I would personally use the code that I just produced in order to asses the results of this pipeline for accuracy. The code that we have here provides us with a pipeline for accuracy which we can tailor to determine if the results from this AI code is accurate. Although, if this code was not available, I would likely go line by line and make sure that there were no major errors. Then it may be useful to compare to other scholars who have already made similar approaches and then use that to look at any differences then the downstream effects of those differences. 

> What did the labs teach you that turned out to matter for evaluating the AI-generated code?

What the labs taught me that did not turn out to matter as much was the usage of vcf vs bcf files and how often we echo or do sanity checks. As for us when we are doing sanity checks it can be very useful and important to determine whether our code that we have been working on for maybe hours, actually is going the well. The AI likely doesn't find this to be as important due to the speed at which it can produce code, and the fact that it is not actively coding and just making its best guess as to what the code should look like. This distinction between AI neural network thinking and actual coding is clear in the lack of readable files and sanity checks, which aren't inherently necessary, but are useful when one is coding. Also the lack of pair matching was not as important for the haploid AI code as the diploid code we used.   

> What is the value of learning about a computational genomics task before using AI for it — or is there none?

I actually had this exact question proposed to me in the form of a statement by another anthropology student! My answer then is very similar to my answer today, and that is a general necessity for discipline literacy. A lack of an ability to understand what our code says and does, makes error checking much harder. Additionally no AI model is perfect and if a common mistake is made enough times, the AI system may accept false facts as true. This said, it becomes even more important if one want's to be able to make their own programs that can be the next big thing, without this crucial foundation any further developments one desires to make 