## ### The following rules are used to add filtering flags to the SNV/INDEL vcf file
### filter_vcf_on_format
Uses bcftools filter to add soft filter of you choice. Default is to filter based on:
1. FORMAT/DP > 100 - Read depth at least 100X
2. FORMAT/AD > 20 - Alternative allele should be observed in at least 20 reads
3. FORMAT/AF > 0.05 - Minor allele frequency should be at least 5%
Adds the DP_AD_AF flag in the filter column.
### artifact_filter
Based on counts per position and caller in normal samples it flags variants that has been seen more than once.  
Adds the Artifact flag in the filter column. Also adds artifact count information in the INFO field.
### background_filter
Based on error rates (or background substitutions) in normal samples the number. The variants maf is compared to the background median and the number of standard deviations from this median is calculated. The number of SD can be set, default is 5.  
Adds the Background flag in the filter column. Also adds background median and number sd in the INFO field.