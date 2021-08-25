This standard operating procedure (SOP) is based on the [QIIME 2 tutorials][1] and is meant for users who want to quickly run their amplicon data through the Microbiome Helper virtual box image and for internal use. **There are more detailed descriptions and tutorials on the QIIME 2 website, which we recommend you check out!**

If you use this workflow make sure to keep track of the commands you use locally as this page will be updated over time (see "revisions" above for earlier versions).

* [Requirements](#requirements)
* [1. First steps](#1-first-steps)
    * [1.1 Format metadata file](#11-format-metadata-file)
    * [1.2 Set number of cores](#12-set-number-of-cores)
    * [1.3 Inspect read quality](#13-inspect-read-quality)
    * [1.4 Activate QIIME 2 conda environment](#14-activate-qiime-2-conda-environment)
    * [1.5 Import FASTQs as QIIME 2 artifact](#15-import-fastqs-as-qiime-2-artifact)
    * [1.6 Trim primers with cutadapt](#16-trim-primers-with-cutadapt)
    * [1.7 Summarize trimmed FASTQs](#17-summarize-trimmed-fastqs)
* [2. Denoising the reads into amplicon sequence variants](#2-denoising-the-reads-into-amplicon-sequence-variants)
    * [2.1 Join paired-end reads](#21-join-paired-end-reads)
    * [2.2 Filter out low-quality reads](#22-filter-out-low-quality-reads)
    * [2.3 Running deblur](#23-running-deblur)
    * [2.4 Summarizing deblur output](#24-summarizing-deblur-output)
* [3. Assign taxonomy to ASVs](#3-assign-taxonomy-to-asvs)
    * [3.1 Build or acquire taxonomic classifier](https://github.com/LangilleLab/microbiome_helper/wiki/Amplicon-SOP-v2-(qiime2-2020.2)#31-build-or-acquire-taxonomic-classifier)
    * [3.2 Run taxonomic classification](https://github.com/LangilleLab/microbiome_helper/wiki/Amplicon-SOP-v2-(qiime2-2020.2)#32-run-taxonomic-classification)
    * [3.3 Assess subset of taxonomic assignments with BLAST](https://github.com/LangilleLab/microbiome_helper/wiki/Amplicon-SOP-v2-(qiime2-2020.2)#33-assess-subset-of-taxonomic-assignments-with-blast
)
* [4. Filtering resultant table](#4-filtering-resultant-table)
    * [4.1 Filter out rare ASVs](#41-filter-out-rare-asvs)
    * [4.2 Filter out contaminant and unclassified ASVs](#42-filter-out-contaminant-and-unclassified-asvs)
    * [4.3 Exclude low-depth samples](#43-exclude-low-depth-samples)
    * [4.4 Subset and summarize filtered table](#44-subset-and-summarize-filtered-table)
* [5. Build tree with SEPP QIIME 2 plugin](#5-build-tree-with-sepp-qiime-2-plugin)
* [6. Generate rarefaction curves](#6-generate-rarefaction-curves)
* [7. Generate stacked barchart of taxa relative abundances](#7-generate-stacked-barchart-of-taxa-relative-abundances)
* [8. Calculating diversity metrics and generating ordination plots](#8-calculating-diversity-metrics-and-generating-ordination-plots)
* [9. Identifying differentially abundant features with ANCOM](#9-identifying-differentially-abundant-features-with-ancom)
* [10. Exporting the final abundance, profile and sequence files](#10-exporting-the-final-abundance-profile-and-sequence-files)
* [Other resources](#other-resources)

## Requirements

This workflow assumes that you have QIIME 2 (version 2020.2) installed in a conda environment and that you also have [FASTQC][15] and [MultiQC][16] installed in this environment.

This workflow also assumes that the input is raw paired-end MiSeq data in demultiplexed FASTQ format located within a folder called `raw_data`. The filenames are expected to look like this: `105CHE6WT_S325_L001_R1_001.fastq.gz`, where each field separated by an `_` character corresponds to:
1. The sample name (_105CHE6WT_)
2. The sample number on the run (_S325_)
3. The lane number (_L001_)
4. The read number (_R1_ for forward and _R2_ for reverse)
5. The set number (_001_)

Often you will need to re-name your files to match this syntax. However, QIIME 2 accepts many different formats so if your files are not already in this format (e.g. not demultiplexed) you would just need to use slightly different commands for importing your data.

## 1. First steps

### 1.1 Format metadata file
You can format the metadata file (which is in a compatible format to the QIIME 1 mapping files) in a spreadsheet and validate the format using a google spreadsheet plugin as described [on the QIIME 2 website][2]. The only required column is the sample id column, which should be first. All other columns should correspond to sample metadata. Below, we assume that your metadata filename has been assigned to a bash variable called "$METADATA".

This can be done like so (for example if your file is called `metadata.txt` and is found in the folder `/home/user`):

```
METADATA="/home/user/metadata.txt"
```

### 1.2 Set number of cores

Several commands throughout this workflow can run on multiple cores in parallel. How many cores to use in these cases will be saved to the `NCORES` variable defined below. We set this variable to 1 below, but you can change this to be however many cores you would like to use.

```
NCORES=1
```

### 1.3 Inspect read quality
Visualize sequence quality across raw reads. This is important as a sanity check that your reads are of reasonable quality and to determine how your reads should be trimmed in downstream steps. QIIME 2 comes with a plugin for visualizing read quality, which we will use at a later step. However, when dealing with raw reads the easiest method to use is a combination of [FASTQC][15] and [MultiQC][16]. Note that these tools are not packaged with QIIME 2 so you will need to install them separately.

This is an important step for identifying outlier samples with especially low quality, read sizes, read depth, and other metrics.

You can run FASTQC with this command (after creating the output directory).
```
mkdir fastqc_out
fastqc -t $NCORES raw_data/*.fastq.gz -o fastqc_out
```

If you receive the error `Value "FASTQ" invalid for option threads (number expected)` (where "FASTQ" is an input filename) then make sure you have defined the `NCORES` variable correctly and re-run the command.

FASTQC generates a report for each individual file. To aggregate the summary files into a single report we can run MultiQC with these commands (including entering and leaving the FASTQC output directory):
```
cd fastqc_out
multiqc .
cd ..
```

The full report is found within `multiqc_report.html` in the FASTQC output directory. You can view this report in a web-browser on your local computer. The most important reason to visualize this report is to ensure that your samples are of high-quality (based largely on whether the per-base quality is >30 across most of the reads) and that there are no outlier samples.

### 1.4 Activate QIIME 2 conda environment

You should run the rest of the workflow in a conda environment, which makes sure the correct version of the Python packages required by QIIME 2 are being used. You can activate this conda environment with this command (you may need to swap in `source` for `conda` if you get an error):
  
```
conda activate qiime2-2020.2
```

### 1.5 Import FASTQs as QIIME 2 artifact

To standardize QIIME 2 analyses and to keep track of provenance (i.e. a list of what commands were previously run to produce a file) a special format is used for all QIIME 2 input and output files called an "artifact" (with the extension QZA). The first step is to import the raw reads as a QZA file.

```
mkdir reads_qza
    
qiime tools import \
   --type SampleData[PairedEndSequencesWithQuality] \
   --input-path raw_data/ \
   --output-path reads_qza/reads.qza \
   --input-format CasavaOneEightSingleLanePerSampleDirFmt
```

All of the FASTQs are now in the single artifact file `reads_qza/reads.qza`. This file format can be a little confusing at first, but it is actually just a zipped folder. You can manipulate and explore these files better with the `qiime tools` utilities (e.g. `peek` and `view`).

### 1.6 Trim primers with cutadapt
Screen out reads that do not begin with primer sequence and remove primer sequence from reads using the [cutadapt][4] QIIME 2 plugin. The below primers correspond to the 16S V6-V8 region (Bacteria-specific primer set).

```
qiime cutadapt trim-paired \
   --i-demultiplexed-sequences reads_qza/reads.qza \
   --p-cores $NCORES \
   --p-front-f ACGCGHNRAACCTTACC \
   --p-front-r ACGGGCRGTGWGTRCAA \
   --p-discard-untrimmed \
   --p-no-indels \
   --o-trimmed-sequences reads_qza/reads_trimmed.qza
```

If you received the error `--p-cores option requires an argument` make sure that you set the `NCORES` bash variable as described above.


If using 16S V4/V5 primers, use these options in the above command: 
```
   --p-front-f GTGYCAGCMGCCGCGGTAA \
   --p-front-r CCGYCAATTYMTTTRAGTTT \
```

If using 16S V6/V8 Archaeal primers, use these options in the above command: 
```
   --p-front-f TYAATYGGANTCAACRCC \
   --p-front-r CRGTGWGTRCAAGGRGCA \
```

If using 18S V4 primers, use these options in the above command: 
```
   --p-front-f CYGCGGTAATTCCAGCTC \
   --p-front-r AYGGTATCTRATCRTCTTYG \
```

If using Fungal ITS2 primers, use these options in the above command: 
```
   --p-front-f GTGAATCATCGAATCTTTGAA \
   --p-front-r TCCTCCGCTTATTGATATGC \
```

### 1.7 Summarize trimmed FASTQs

You can run the `demux summarize` command after trimming the reads to get a report of the number of reads per sample and quality distribution across the reads. This generates a more basic output compared to FASTQC/MultiQC, but is sufficient for this step.

```
qiime demux summarize \
   --i-data reads_qza/reads_trimmed.qza \
   --o-visualization reads_qza/reads_trimmed_summary.qzv
```

Note that we gave the output file above the extension `.qzv` since this a special type of artifact file - a **visualization**. You can look at the visualization by uploading the file to the [QIIME2 view website][3] and clicking on the `Interactive Quality Plot` tab at the top of the page

## 2. Denoising the reads into amplicon sequence variants

At this stage the main 2 pipelines you can use are based on either [deblur][5] or [DADA2][6]. Below we will describe the commands for running deblur. See [here][17] if you are interested in running DADA2. 

### 2.1 Join paired-end reads
Currently deblur doesn't support unjoined paired-end reads. Forward and reverse reads can be joined with [VSEARCH][7] as shown below. Note that this command is more stringent than other approaches like [PEAR][28] when joining reads. If a low proportion of reads are joined at this step then one solution would be to export the data from QIIME2, run PEAR (see the `run_pear.pl` script that is part of this repository), and then re-import your data. In order to avoid those extra export/import manipulations, another solution is to restart from the raw reads, replacing the initial steps here until the Deblur/DADA2 step below - see our instructions for [Alternative Processing of Reads with PEAR][30].

```
qiime vsearch join-pairs \
   --i-demultiplexed-seqs reads_qza/reads_trimmed.qza \
   --o-joined-sequences reads_qza/reads_trimmed_joined.qza
```

### 2.2 Filter out low-quality reads

This command will filter out low-quality reads based on the default options.

```
qiime quality-filter q-score-joined \
   --i-demux reads_qza/reads_trimmed_joined.qza \
   --o-filter-stats filt_stats.qza \
   --o-filtered-sequences reads_qza/reads_trimmed_joined_filt.qza
```

It is a good idea at this point just to verify that there haven't been any substantial losses of reads, before going through the whole ASV process, at either the joining or quality-filtering steps above:

```
qiime demux summarize \
   --i-data reads_qza/reads_trimmed_joined_filt.qza \
   --o-visualization reads_qza/reads_trimmed_joined_filt_summary.qzv
```

### 2.3 Running deblur

Run the [deblur][5] workflow to correct reads and get amplicon sequence variants (ASVs). Note that the below command will retain singletons, which would have been filtered out unless we set ```--p-min-reads 1```, and is for 16S sequences only. For other amplicon regions, you can either use the ```denoise-other``` option in the command and specify a reference database of sequences to use for positive filtering (as in the below versions for 18S and ITS) or use DADA2 as described below (the former still being preferred due to speed considerations).

Note that you will need to trim all sequences to the same length with the ```--p-trim-length``` option if you get an error. In order to determine the correct length to trim down to, take a look at the summary visualization generated above in order to select a length to trim back to that maintains the largest/acceptable quantity of reads. Finally, input that length in the deblur option ```--p-trim-length``` below and rerun the command.

```
qiime deblur denoise-16S \
   --i-demultiplexed-seqs reads_qza/reads_trimmed_joined_filt.qza \
   --p-trim-length -1 \
   --p-sample-stats \
   --p-jobs-to-start $NCORES \
   --p-min-reads 1 \
   --output-dir deblur_output
```

When running 18S and ITS data with deblur you will need to specify custom reference files, which can be downloaded [here][21].

For the **18S version** (note the first command imports the deblur database and only needs to be run once on your system):

```
qiime tools import \
   --input-path /home/shared/rRNA_db/gb203_pr2_all_10_28_99p_clean_prob-rm.fasta \
   --output-path /home/shared/rRNA_db/gb203_pr2_all_10_28_99p_clean_prob-rm.qza \
   --type 'FeatureData[Sequence]'

qiime deblur denoise-other \
   --i-demultiplexed-seqs reads_qza/reads_trimmed_joined_filt.qza \
   --i-reference-seqs /home/shared/rRNA_db/gb203_pr2_all_10_28_99p_clean_prob-rm.qza \
   --p-trim-length -1 \
   --p-sample-stats \
   --p-jobs-to-start $NCORES \
   --p-min-reads 1 \
   --output-dir deblur_output
```

For the **ITS version** (note the first command imports the deblur database and only needs to be run once on your system):

```
qiime tools import \
   --input-path /home/shared/rRNA_db/UNITE_sh_refs_qiime_ver8_99_s_all_02.02.2019.fasta \
   --output-path /home/shared/rRNA_db/UNITE_sh_refs_qiime_ver8_99_s_all_02.02.2019.qza \
   --type 'FeatureData[Sequence]'

qiime deblur denoise-other \
   --i-demultiplexed-seqs reads_qza/reads_trimmed_joined_filt.qza \
   --i-reference-seqs /home/shared/rRNA_db/UNITE_sh_refs_qiime_ver8_99_s_all_02.02.2019.qza \
   --p-trim-length -1 \
   --p-sample-stats \
   --p-jobs-to-start $NCORES \
   --p-min-reads 1 \
   --output-dir deblur_output
```

### 2.4 Summarizing deblur output

Once a denoising pipeline has been run you can summarize the output table with the below command, which will create a visualization artifact for you to view.

```
qiime feature-table summarize \
   --i-table deblur_output/table.qza \
   --o-visualization deblur_output/deblur_table_summary.qzv
```

We will use this visualization later to determine the the cut-offs for filtering the table below, but for now you should mainly take a look at the visualization to **ensure that sufficient reads have been retained after running deblur**. This denoising tool filters out reads that either do match to known noise or that do not match with low similarity to the expected amplicon region. If your samples have very low depth after running deblur (compared to the input read depth) this could be a red flag that either you ran the tool incorrectly, you have a lot of noise in your data, or that deblur is inappropriate for your dataset.

## 3. Assign taxonomy to ASVs

You can assign taxonomy to your ASVs using a Naive-Bayes approach implemented in the [scikit learn][10] Python library and the [SILVA][11] database.

### 3.1 Build or acquire taxonomic classifier

This approach requires that a classifier be trained in advance on a reference database. The QIIME 2 team recommends that classifiers be built specifically for primer sets analyzed. Note that in a previous iteration we **encountered issues with classifiers built on specific variable regions such as V6-V8**. The main issue is that the classifier would assign the vast majority of ASVs as the genus _Alteromonas_ for certain datasets, indicating a likely overfitting problem. This problem appears to be resolved in the latest taxa classifiers, but it's a good idea to run a few sanity checks on the output to make sure it worked correctly for your data (see below).

If you would like to try our custom 16S classifiers or require a non-16S classifier you can see the below list of classifiers. Below we will describe these classifiers, but if your primer set is not there you should check what classifiers are available on the [QIIME 2 website][27]. In addition, **it is especially important to manually check the taxonomic assignment of ASVs when using these custom classifiers to double-check that they performed properly on your dataset.** In addition, although theoretically the assignments can be improved by using primer-specific classifiers, we recommend the full-length 16S classifier be run as well whenever you are running a custom 16S classifier for the first time or on a new environment.

The custom classifiers available include ([see download][18] and [commands used to create these files](https://github.com/LangilleLab/microbiome_helper/wiki/Creating-QIIME-2-Taxonomic-Classifiers)):
* 16S V4/V5 region (```classifier_silva_132_99_16S_V4.V5_515F_926R.qza```)
* 16S V3/V4 region (```classifier_silva_132_99_16S_V3.V4_341F_805R.qza```)
* 16S V6/V8 region (```classifier_silva_132_99_16S_V6.V8_B969F_BA1406R.qza```)
* 16S V6/V8 region targeting archaea (```classifier_silva_132_99_16S_V6.V8_A956F_A1401R.qza```)
* 16S V3/V4 region targeting cyanobacteria (```classifier_silva_132_99_16S_V3.V4_CYA359F_CYA781R.qza```)
* 18S V4 region (```classifier_silva_132_99_18S_V4_E572F_E1009R.qza```)
* Full ITS - fungi only (```classifier_sh_refs_qiime_ver8_99_s_02.02.2019_ITS.qza```)
* Full ITS - all eukaryotes (```classifier_sh_refs_qiime_ver8_99_s_all_02.02.2019_ITS.qza```)

### 3.2 Run taxonomic classification

You can run the taxonomic classification with this command, which is one of the longest running and most memory-intensive command of the SOP. If you receive an error related to insufficient memory (and if you cannot increase your memory usage) then you can look into the `--p-reads-per-batch` option and set this to be lower than the default (which is dynamic depending on sample depth and the number of threads) and also try running the command with fewer jobs (e.g. set `--p-n-jobs 1`).

```
qiime feature-classifier classify-sklearn \
   --i-reads deblur_output/representative_sequences.qza \
   --i-classifier /home/shared/taxa_classifiers/qiime2-2020.2_classifiers/classifier_silva_132_99_16S.qza \
   --p-n-jobs $NCORES \
   --output-dir taxa
```

As with all QZA files, you can export the output file to take a look at the classifications and confidence scores:

```
qiime tools export \
   --input-path taxa/classification.qza --output-path taxa
```

### 3.3 Assess subset of taxonomic assignments with BLAST

The performance of the taxonomic classification is difficult to assess without a gold-standard reference, but nonetheless one basic sanity check is to compare the taxonomic assignments with the top BLASTn hits for certain ASVs.

It is simple to do this with QIIME 2 by running:

```
qiime feature-table tabulate-seqs --i-data deblur_output/representative_sequences.qza \
                                  --o-visualization deblur_output/representative_sequences.qzv
```

The file `deblur_output/representative_sequences.qzv` is a QIIME 2 visualization file that you can open in the [QIIME 2 viewer][3]. The format makes it easy to BLAST certain ASVs against the NCBI nt database. By comparing these BLAST hits with the taxonomic assignment of ASVs generated above you can reassure yourself that the taxonomic assignments overall worked correctly. It's a good idea to select ~5 ASVs to BLAST for this validation, which should be from taxonomically different groups, such as different phyla, according to the taxonomic classifier.


## 4. Filtering resultant table

Filtering the denoised table is an important step of microbiome data analysis. You can see more details on this process in the [QIIME 2 filtering tutorial][14].

### 4.1 Filter out rare ASVs

Based on the summary visualization created in step 2.4 above you can choose a cut-off for how frequent a variant needs to be (and optionally how many samples need to have the variant) for it to be retained. One possible choice would be to remove all ASVs that have a frequency of less than 0.1% of the mean sample depth. This cut-off excludes ASVs that are likely due to MiSeq bleed-through between runs (reported by Illumina to be 0.1% of reads). To calculate this cut-off you would identify the mean sample depth in the visualization created in step 2.4, multiply it by 0.001, and round to the nearest integer.

Once you've determined how you would like to filter your table you can do so with this command (X is a placeholder for your choice):

```
qiime feature-table filter-features \
   --i-table deblur_output/table.qza \
   --p-min-frequency X \
   --p-min-samples 1 \
   --o-filtered-table deblur_output/deblur_table_filt.qza
```

### 4.2 Filter out contaminant and unclassified ASVs

Now that we have assigned taxonomy to our ASVs we can use that information to remove ASVs which are likely contaminants or noise based on the taxonomic labels. Two common contaminants in 16S sequencing data are mitochondrial and chloroplast 16S sequences, which can be removed by excluding any ASV which contains those terms in its taxonomic label. It can also be useful to exclude any ASV that is unclassified at the phylum level since these sequences are more likely to be noise (e.g. possible chimeric sequences). Note that if your data has not been classified against SILVA you will need to change `D_1__` to be a string that enables phylum-level assignments to be identified or simply omit that line. You may also want to omit that line if you are studying a poorly characterized environment where you have a good chance of identifying novel phyla.

```
qiime taxa filter-table \
   --i-table deblur_output/deblur_table_filt.qza \
   --i-taxonomy taxa/classification.qza \
   --p-include D_1__ \
   --p-exclude mitochondria,chloroplast \
   --o-filtered-table deblur_output/deblur_table_filt_contam.qza
```

### 4.3 Exclude low-depth samples

Often certain samples will have quite low depth after these filtering steps, which can be excluded from downstream analyses since they will largely add noise. There is no single cut-off that works best for all datasets, but researchers often use minimum cut-offs within the range of 1000 to 4000 reads. You can also use a cut-off much lower than this if you want to retain all samples except those that failed entirely (e.g. depth < 50 reads). Ideally you would choose this cut-off after visualizing rarefaction curves to determine at what read depth the richness of your samples plateaus and choose a cut-off as close to this plateau as possible while retaining sufficient sample size for your analyses.

To perform this rarefaction curve analysis you would first need to summarize the filtered table we produced in the last step:
```
qiime feature-table summarize \
   --i-table deblur_output/deblur_table_filt_contam.qza \
   --o-visualization deblur_output/deblur_table_filt_contam_summary.qzv
```

From this table you need to determine the maximum depth across your samples. You can then generate the rarefaction curves with this command (where `X` is a placeholder for the max depth across samples).

```
qiime diversity alpha-rarefaction \
   --i-table deblur_output/deblur_table_filt_contam.qza \
   --p-max-depth X \
   --p-steps 20 \
   --p-metrics 'observed_otus' \
   --o-visualization rarefaction_curves_test.qzv
```

Take a look at these curves to help decide on a minimum depth cut-off for retaining samples. Once you decide on a hard cut-off you can exclude samples below this cut-off with this command (where `SET_CUTOFF` is a placeholder for the minimum depth you select):

```
qiime feature-table filter-samples \
   --i-table deblur_output/deblur_table_filt_contam.qza \
   --p-min-frequency SET_CUTOFF \
   --o-filtered-table deblur_output/deblur_table_final.qza
```

**Alternatively, if you do not wish to exclude any samples** then you can simply make a copy of the QZA file with the final table filename (i.e. `cp deblur_output/deblur_table_filt_contam.qza deblur_output/deblur_table_final.qza`), since this is the filename used for the remaining commands below.

### 4.4 Subset and summarize filtered table

Once we have our final filtered table we will need to subset the QZA of ASV sequences to the same set. You can exclude the low frequency ASVs from the sequence file with this command:

```
qiime feature-table filter-seqs \
   --i-data deblur_output/representative_sequences.qza \
   --i-table deblur_output/deblur_table_final.qza \
   --o-filtered-data deblur_output/rep_seqs_final.qza
```

Finally, you can make a new summary of the final filtered abundance table:

```
qiime feature-table summarize \
   --i-table deblur_output/deblur_table_final.qza \
   --o-visualization deblur_output/deblur_table_final_summary.qzv
```

## 5. Build tree with [SEPP QIIME 2 plugin][8]

[SEPP][9] is one method for placing short sequences into a reference phylogenetic tree. This is a useful way of determining a phylogenetic tree for your ASVs. **For 16S data** you can do this with q2-fragment-insertion using the below command:

```
qiime fragment-insertion sepp \
   --i-representative-sequences deblur_output/rep_seqs_final.qza \
   --i-reference-database /home/shared/rRNA_db/16S/sepp-refs-gg-13-8.qza \
   --o-tree asvs-tree.qza \
   --o-placements insertion-placements.qza \
   --p-threads $NCORES
```

Note that if you do not already have this file locally you will need to download `sepp-refs-gg-13-8.qza` as specified in the [fragment-insertion instructions][29]. You can specify custom reference files to place other amplicons, but the easiest approach for **18S and ITS data** is to instead create a [_de novo_ tree][22].

## 6. Generate rarefaction curves

A key quality control step is to plot rarefaction curves for all of your samples to determine if you performed sufficient sequencing. The below command will generate these plots (X is a placeholder for the maximum depth in your dataset, which you can determine by running the summarize command above). Depending on if you decided to exclude any samples you may not want to re-create rarefaction curves. Note however that the below command will output rarefaction curves for a range of alpha-diversity metrics (including phylogenetic metrics), whereas above the curves were based on richness (referred to as `observed_otus`) only. Also note that the `$METADATA` bash variable was defined at the first step of this SOP and simply points to the metadata table.

```
qiime diversity alpha-rarefaction \
   --i-table deblur_output/deblur_table_final.qza \
   --p-max-depth X \
   --p-steps 20 \
   --i-phylogeny asvs-tree.qza \
   --m-metadata-file $METADATA \
   --o-visualization rarefaction_curves.qzv
```

For some reason, the QIIME 2 default in the above curves with the metadata file (which you can see in the visualization) is to not give you the option of seeing each sample's rarefaction curve individually (even though this is the default later on in stacked barplots!), only the "grouped" curves by each metadata type. As it can be quite important in data QC to see if you have inconsistent samples, we need to rerun the above command, but this time omitting the metadata file (use the same X for the maximum depth, as above).

```
qiime diversity alpha-rarefaction \
   --i-table deblur_output/deblur_table_final.qza \
   --p-max-depth X \
   --p-steps 20 \
   --i-phylogeny asvs-tree.qza \
   --o-visualization rarefaction_curves_eachsample.qzv
```

## 7. Generate stacked barchart of taxa relative abundances

A more useful output is the interactive stacked bar-charts of the taxonomic abundances across samples, which can be output with this command:

```
qiime taxa barplot \
   --i-table deblur_output/deblur_table_final.qza \
   --i-taxonomy taxa/classification.qza \
   --m-metadata-file $METADATA \
   --o-visualization taxa/taxa_barplot.qzv
```

Now the QIIME 2 default in the above barplots is to plot each sample individually. However, in the visualizer you can label the samples according to their metadata types, but the plots are not summed together according to their metadata (as we could do in QIIME1 using the `summarize_taxa_through_plots.py` script), so we have to rerun the above command after running a new command first to group the samples by metadata - this creates a new feature table (you have to do this for each metadata category) which becomes the new input for the above same taxa barplot command (again, run each time for each metadata category). Note that CATEGORY here below is a placeholder for the text label of your category of interest from the metadata file. Also you will need to create a new metadata file (called `CATEGORY_METADATA` below) to make a barplot of this grouped data.

```
qiime feature-table group \
   --i-table deblur_output/deblur_table_final.qza \
   --p-axis sample \
   --p-mode sum \
   --m-metadata-file $METADATA \
   --m-metadata-column CATEGORY \
   --o-grouped-table deblur_output/deblur_table_final_CATEGORY.qza

qiime taxa barplot \
   --i-table deblur_output/deblur_table_final_CATEGORY.qza \
   --i-taxonomy taxa/classification.qza \
   --m-metadata-file CATEGORY_METADATA \
   --o-visualization taxa/taxa_barplot_CATEGORY.qzv
```

## 8. Calculating diversity metrics and generating ordination plots

Common alpha and beta-diversity metrics can be calculated with a single command in QIIME 2. In addition, ordination plots (such as PCoA plots for weighted UniFrac distances) will be generated automatically as well. This command will also rarefy all samples to the sample sequencing depth before calculating these metrics (X is a placeholder for the lowest _reasonable_ sample depth; samples with depth below this cut-off will be excluded).

```
qiime diversity core-metrics-phylogenetic \
   --i-table deblur_output/deblur_table_final.qza \
   --i-phylogeny asvs-tree.qza \
   --p-sampling-depth X \
   --m-metadata-file $METADATA \
   --p-n-jobs $NCORES \
   --output-dir diversity
```

You can then produce boxplots comparing the different categories in your metadata file. For example, to create boxplots comparing the Shannon alpha-diversity metric you can use this command:

```
qiime diversity alpha-group-significance \
   --i-alpha-diversity diversity/shannon_vector.qza \
   --m-metadata-file $METADATA \
   --o-visualization diversity/shannon_compare_groups.qzv
```

Note that you can also export (see below) this or any other diversity metric file (ending in _.qza_) and analyze them with a different program.

## 9. Identifying differentially abundant features with ANCOM

[ANCOM][12] is one method to test for differences in the relative abundance of features between sample groupings. It is a compositional approach that makes no assumptions about feature distributions. However, it requires that all features have non-zero abundances so a pseudocount first needs to be added (1 is a typical pseudocount choice):

```
qiime composition add-pseudocount \
   --i-table deblur_output/deblur_table_final.qza \
   --p-pseudocount 1 \
   --o-composition-table deblur_output/deblur_table_final_pseudocount.qza
```

Then ANCOM can be run with this command; note that CATEGORY is a placeholder for the text label of your category of interest from the metadata file:

```
qiime composition ancom \
   --i-table deblur_output/deblur_table_final_pseudocount.qza \
   --m-metadata-file $METADATA \
   --m-metadata-column CATEGORY \
   --output-dir ancom_output
```

## 10. Exporting the final abundance, profile and sequence files

Lastly, to get the BIOM file (with associated taxonomy) and FASTA file (one per ASV) for your dataset to plug into other programs you can use the commands below.

To export the FASTA:
```
qiime tools export \
   --input-path deblur_output/rep_seqs_final.qza \
   --output-path deblur_output_exported
```

To export the BIOM table (with taxonomy added as metadata):
```
sed -i -e '1 s/Feature/#Feature/' -e '1 s/Taxon/taxonomy/' taxa/taxonomy.tsv

qiime tools export \
   --input-path deblur_output/deblur_table_final.qza \
   --output-path deblur_output_exported

biom add-metadata \
   -i deblur_output_exported/feature-table.biom \
   -o deblur_output_exported/feature-table_w_tax.biom \
   --observation-metadata-fp taxa/taxonomy.tsv \
   --sc-separated taxonomy

biom convert \
   -i deblur_output_exported/feature-table_w_tax.biom \
   -o deblur_output_exported/feature-table_w_tax.txt \
   --to-tsv \
   --header-key taxonomy
```

## Other resources

There are many other possible QIIME 2 analyses that we recommend you look into. You may also find these other resources useful:

* [ALDEx2][25] for testing for differential relative abundances in R
* [corncob][26] for testing for differential relative abundances in R
* [Building Random Forest Models in R][24]
* [PICRUSt2][23] for metagenome prediction based on amplicon sequences
* [STAMP][13] for straight-forward visualization (see [workflow here][20])

[1]: https://docs.qiime2.org/2020.2/tutorials/
[2]: https://docs.qiime2.org/2020.2/tutorials/metadata/#metadata-formatting-requirements
[3]: https://view.qiime2.org/
[4]: http://cutadapt.readthedocs.io/en/stable/guide.html
[5]: https://github.com/biocore/deblur
[6]: https://benjjneb.github.io/dada2/tutorial.html
[7]: https://github.com/torognes/vsearch
[8]: https://github.com/qiime2/q2-fragment-insertion
[9]: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5904434/
[10]: http://scikit-learn.org/stable/
[11]: https://www.arb-silva.de/
[12]: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4450248/
[13]: http://kiwi.cs.dal.ca/Software/STAMP
[14]: https://docs.qiime2.org/2020.2/tutorials/filtering/
[15]: https://www.bioinformatics.babraham.ac.uk/projects/fastqc/
[16]: https://multiqc.info/
[17]: https://github.com/LangilleLab/microbiome_helper/wiki/QIIME2-DADA2-Quick-Reference
[18]: http://kronos.pharmacology.dal.ca/public_files/taxa_classifiers/qiime2-2020.2_classifiers
[20]: https://github.com/LangilleLab/microbiome_helper/wiki/STAMP-preparation
[21]: http://kronos.pharmacology.dal.ca/public_files/deblur_ref/
[22]: https://github.com/LangilleLab/microbiome_helper/wiki/QIIME-2-de-novo-tree-creation
[23]: https://github.com/picrust/picrust2/wiki
[24]: https://github.com/LangilleLab/microbiome_helper/wiki/Random-Forest-Tutorial
[25]: https://bioconductor.org/packages/release/bioc/html/ALDEx2.html
[26]: https://github.com/bryandmartin/corncob
[27]: https://docs.qiime2.org/2020.2/data-resources/
[28]: https://cme.h-its.org/exelixis/web/software/pear/
[29]: https://library.qiime2.org/plugins/q2-fragment-insertion/16/
[30]: https://github.com/LangilleLab/microbiome_helper/wiki/Alternative-Processing-of-Reads-with-PEAR