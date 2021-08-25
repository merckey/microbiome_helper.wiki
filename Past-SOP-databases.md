_**Note these requirements are for the original SOPs are no longer needed.**_

**Databases (dropbox download links)**
* 16S chimera checking: [RDP_trainset16_022016.fa](https://www.dropbox.com/s/dy1d6eb95ukiyb3/RDP_trainset16_022016.fa?dl=1) (20 MB). This DB was originally from the Ribosome Database Project (RDP) and was parsed to include only bacteria.   
* 18S chimera checking: [Eukaryota_SILVA_123_SSURef_Nr99_tax_silva_U-replaced.fa](https://www.dropbox.com/s/nstt3zv5xgdj9j3/Eukaryota_SILVA_123_SSURef_Nr99_tax_silva_U-replaced.fasta?dl=1) (117 MB). This DB was taken from SILVA and was parsed to include only eukaryotes and all Us were converted to Ts.
* ITS2 chimera checking: [UNITE_uchime_ITS2only_01.01.2016.fasta](https://www.dropbox.com/s/60ls0kdbxwg3q68/UNITE_uchime_ITS2only_01.01.2016.fasta?dl=1) (8.6 MB) taken from [UNITE database](https://unite.ut.ee/).
* Eukaryotic OTU-picking files (from the [PR2 database](https://github.com/vaulot/pr2_database)):
   * [gb203_pr2_all_10_28_99p_tax_Xs-fixed_poly-fixed.txt](https://www.dropbox.com/s/fukj804zav9t4db/gb203_pr2_all_10_28_99p_tax_Xs-fixed_poly-fixed.txt?dl=1) (9 MB)
   * [gb203_pr2_all_10_28_99p_clean.fasta](https://www.dropbox.com/s/c0t6zm5sdixydoh/gb203_pr2_all_10_28_99p_clean.fasta?dl=1) (98 MB)
   * [90_Silva_111_rep_set_euk_aligned.filter.fasta](https://www.dropbox.com/s/avhzi5170fcw42u/90_Silva_111_rep_set_euk_aligned.filter.fasta?dl=1) (95 MB)
  
* ITS2 OTU-picking files (taken from [UNITE database](https://unite.ut.ee/)):
   * [UNITE_sh_refs_qiime_ver7_dynamic_20.11.2016.fasta](https://www.dropbox.com/s/3b7fuuu5fzxmewm/UNITE_sh_refs_qiime_ver7_dynamic_20.11.2016.fasta?dl=1) (16.9 MB).
   * [UNITE_sh_refs_qiime_ver7_dynamic_20.11.2016.goodASCII.txt](https://www.dropbox.com/s/9pswac9ucrza4r5/UNITE_sh_refs_qiime_ver7_dynamic_20.11.2016.goodASCII.txt?dl=1) (4.2 MB) - we converted all non-ASCII characters to ASCII format.
  
* To use "run_contaminant_filter.pl" you will need to download the appropriate [Bowtie2 index](http://bowtie-bio.sourceforge.net/bowtie2/index.shtml). 
  
