# Under Construction

This page aims to list many useful bioinformatic tools for microbial ecology and related areas. This is not an exhaustive list, but should be useful to newcomers to the field.

Some other lists you may be interested in are:
* [Wikipedia list of RNA-seq bioinformatic tools](https://en.wikipedia.org/wiki/List_of_RNA-Seq_bioinformatics_tools) - many of which are the same or similar tools that are commonly used in microbial ecology.

Some of the below tools are highlighted by asterisks, which correspond to:
```
* Tools that are in the Microbiome Helper virtual box.
** Tools that we are looking into and may add soon.
```

If you there are tools you think we are missing from this list then please let us know! 

# Amplicon Sequence Processing Toolkits
* **mothur*** ([paper](http://aem.asm.org/content/75/23/7537.full), [website](https://www.mothur.org/))
* **QIIME*** ([paper](http://www.nature.com/nmeth/journal/v7/n5/full/nmeth.f.303.html), [website](http://qiime.org/))
* **QIIME2**** - alpha release ([website](https://qiime2.org/))

# Pre-processing

## Quality Control  
* **FastQC*** ([website](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/)) - Java program that provides simple graphical user interface (GUI) or command-line options to quickly generate summary graphs and tables describing raw sequence files.  
* **fastqp** ([website](https://github.com/mdshw5/fastqp)) - Python alternative to FastQC that produces similar summaries.  

## Read Filtering and/or Trimming  
* **BBDuk*** ([website](https://sourceforge.net/projects/bbmap/), [helpful seqanswers thread](http://seqanswers.com/forums/showthread.php?t=41057)) - Java program implemented in the BBMap package, which includes bioinformatic tools for a number of diverse purposes. BBDuk's focus is on filtering, trimming, or masking reads based on matches to user-specified sequences/kmers, but can also be used for other purposes such as filtering reads by length and quality cut-off.
* **FASTX-Toolkit*** ([website](http://hannonlab.cshl.edu/fastx_toolkit/)) - Many different C and C++ command-line programs for filtering and transforming sequence files. 

## Chimera Filtering  
* **CATCh** ([paper](http://aem.asm.org/content/81/5/1573.full), [website](http://science.sckcen.be/en/Institutes/EHS/MCB/MIC/Bioinformatics/CATCh))
* **ChimeraSlayer** ([website](http://microbiomeutil.sourceforge.net/#A_CS))
* **UCHIME** ([paper](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3150044/), [website](http://drive5.com/usearch/manual/uchime_algo.html)) - Uses either a _de novo_ or reference-based approach by analyzing the abundance of amplicon sequences.
* **VSEARCH*** ([website](https://github.com/torognes/vsearch), [paper](https://peerj.com/articles/2584/)) - open-source implementation of the UCHIME algorithm.

## Error Correction 
* **AmpliconNoise** ([paper](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/1471-2105-12-38), [website](https://code.google.com/archive/p/ampliconnoise/)) - A collection of programs for removing noise from 454 amplicons.
* **DADA2*** ([paper](http://www.nature.com/nmeth/journal/v13/n7/full/nmeth.3869.html), [website](http://benjjneb.github.io/dada2/index.html))
* **Deblur****
* **IPED*** ([paper](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/s12859-016-1061-2), [website](http://science.sckcen.be/en/Institutes/EHS/MCB/MIC/Bioinformatics/IPED))
* **MED*** ([paper](https://www.ncbi.nlm.nih.gov/pubmed/25325381), [website](http://merenlab.org/software/oligotyping/))

# Amplicon Functional Prediction
* **PanFP** ([paper](https://bmcresnotes.biomedcentral.com/articles/10.1186/s13104-015-1462-8), [website](https://github.com/srjun/PanFP)) - Perl program that infers functions by pooling together all genes at a given OTU's taxonomic lineage. This package comes with a database of prokaryotic genomes functionally annotated by KEGG.
* **PAPRICA** ([paper](http://journals.plos.org/plosone/article?id=10.1371/journal.pone.0135868), [website](https://github.com/bowmanjeffs/paprica), [blog post](http://www.polarmicrobes.org/introducing-paprica/)) - Python package that uses phylogenetic placement approach to infer MetaCyc pathway abundances.
* **PICRUSt*** ([paper](http://www.nature.com/nbt/journal/v31/n9/full/nbt.2676.html), [website](http://picrust.github.io/picrust/), [online version](http://galaxy.morganlangille.com/), [command-line tutorial](https://github.com/LangilleLab/microbiome_helper/wiki/PICRUSt-tutorial)) - Python package that performs ancestral reconstruction to infer functional abundances. Currently limited to OTUs within the Greengenes database.
* **Piphillin** ([paper](http://journals.plos.org/plosone/article?id=10.1371/journal.pone.0166104), [website](http://secondgenome.com/Piphillin)) - Web-interface tool that is not dependent on a phylogeny and instead uses a nearest-neighbour approach.
* **SINAPS** ([pre-print](http://www.biorxiv.org/content/biorxiv/early/2017/04/04/124156.full.pdf)) - Fast kmer approach that is not dependent on alignments or trees.
* **Tax4Fun** ([paper](https://academic.oup.com/bioinformatics/article-lookup/doi/10.1093/bioinformatics/btv287), [website](http://tax4fun.gobics.de/)) - R package that estimates the metabolic profile of 16S sequences based on the SILVA database.
* **Vikodak** ([paper](http://journals.plos.org/plosone/article?id=10.1371/journal.pone.0148347), _broken website?_) - Includes extended features not covered by the above tools.

# Tree Building
* **BEAST**
* **FastTree***
* **MEGA**
* **RAxML****

# Phylogenetic Placement
* **Evolutionary Placement Algorithm (EPA)** in RAxML ([website](https://sco.h-its.org/exelixis/web/software/epa/index.html))
* **PAGAN** ([website](http://wasabiapp.org/software/pagan/pagan_phylogenetic_placement/), [paper](https://academic.oup.com/bioinformatics/article/28/13/1684/234353/Accurate-extension-of-multiple-sequence-alignments))
* **pplacer** ([website](http://matsen.fhcrc.org/pplacer/), [paper](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/1471-2105-11-538))
* **SEPP** ([website](https://github.com/smirarab/sepp), [paper](https://www.ncbi.nlm.nih.gov/pubmed/22174280#)


# Tree Analyzing
* **TreeStat** ([website](http://tree.bio.ed.ac.uk/software/treestat/))