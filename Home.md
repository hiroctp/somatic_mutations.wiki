Welcome to the somatic_mutations wiki!


## Steps
1. Generate a smaller BAM file for interested genes using samtools. 
2. Run _cellsnp-lite_ with BAM file with --minCOUNT = 1. 
3. Run script _01-parse_cellsnp.pl_ to generate **cellsnp.SAMPLE.parsed.out** table. 
4. Run script _02-extract_SNV.pl_ to extract cells with variants from **cellsnp.SAMPLE.parsed.out** according to the reference table **grep_info_SNV.tsv**. 
`perl 02-extract_SNV.pl extracted_SAMPLE.bam grep_info_SNV.tsv > outSNV.SAMPLE` 
5. Run script _02-identify_INDEL.pl_ to extract variants according to the reference table grep_info_INDEL.tsv 
`perl 02-extract_INDEL.pl extracted_SAMPLE.bam grep_info_INDEL.tsv > outINDEL.SAMPLE` 
6. Merge results and assign final annotation at gene level. 
`perl merge_out.pl SAMPLE GENE full_barcodes > merged.GENE` 
	For each gene, cells are annotated based on the following criteria: 
	- A cell with at least one site containing an ALT allele is annotated as ALT for the gene. 
	- A cell without any ALT sites but with at least one site containing a REF allele is annotated as REF. 
	- A cell with no ALT or REF sites but at least one site containing an OTH (other) allele is annotated as OTH (applicable only to  SNVs). 
	- A cell with no recorded sites is annotated as MIS (missing). 
	ALT alleles are defined as pathogenic variants referred from the result of panel sequencing. 