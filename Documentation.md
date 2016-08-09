# Documentation on the use of the _in silico_ TILLING resource

## 1. Searching TILLING database with known gene or scaffold 

1. Enter your gene name(s) into the ‘Search TILLING data’ box (Fig 1a).You may also search for mutant lines using the IWGSC scaffold or by blasting the sequence. Blasting the sequence may be useful for when your gene model is not complete or not present in the IWGSC reference (see below for more details). 
1. Select the population you wish to find mutations in. You may select Cadenza (hexaploid), Kronos (tetraploid) or both (Fig 1b). The default is to search both populations.
1. Click ‘Search’ (Fig 1c). This will open up an HTML output (Fig 3).
1. You may also search for all mutations present in a specific mutant line by entering the Kronos or Cadenza mutant line name.
1. There is also an option to upload a “`.csv`” file containing a list of your terms of choice (Fig 1d). 

INSERT FIGURE 1 HERE

## 2. Using BLAST to identify mutations

An alternative way to search for mutations in your gene of interest is to BLAST the gene sequence. This could be useful if, for example, your gene of interest has an incomplete gene model or no gene model present in the IWGSC CSS assembly. Copy and paste your sequence into the ‘BLAST scaffolds’ box (Fig 1e) and click ‘BLAST’. The result will include: 

1. The visual representation of the query sequence and the hits to the database (Fig 2a). 
1. Table with the BLAST output (Fig 2b). Each row will be a scaffold that shows similarity to the Query input sequence. The scaffolds will either be an IWGSC CSS scaffold (e.g. IWGSC_CSS_5AL_scaff_2810281) or de novo assembled scaffolds with the “UCW_Kronos_U” or “TGAC_Cadenza_U” prefix. These ‘U’ scaffolds consist of de novo assembled reads from the exome capture and sequencing that did not align to any of the IWGSC CSS scaffolds (See Krasileva et al; Supplementary online text section 2.1). Clicking on the scaffold name (Fig 2c) will link to the HSP alignment below (Fig 2d). Beside the scaffold name is a link called “Mutations” which will hyperlink to the HTML output for the EMS mutations in the subject sequence (Fig 2e). This table is the same table that would have been obtained by searching the database using that scaffold name as described above. The E value and length of the Subject sequence are also part of the output.
1. The High-scoring Segment Pair (HSP) alignment of the Query and Subject sequences. Here the “View Mutations” button will also open up the HTML output for the EMS mutations (Fig 2f).

INSERT FIGURE 2 HERE

## Interpreting the output file
The HTML file output will have 25 columns and one row for each mutation found in your gene(s) of interest. A description of the columns is in table 1.  

Column Number | Column name | Description  
------------- | ----------- | -------------
1 | Scaffold | This is the name of the IWGSC CSS scaffold using the EnsemblPlants nomenclature. The name has a hyperlink to the actual FASTA sequence of the scaffold which allows users to identify the position within the genomic DNA context.
2 | Chr | This indicates to which chromosome an IWGSC scaffold is assigned to and is a useful filtering feature. 
3 | Line | Name of the mutant line, which consists of the name of the mutant population (Cadenza or Kronos) and a four digit number (e.g Cadenza1574).
4 | Category | EMS mutations were classified according to different categories which are detailed below
5 | Position | The position of the SNP relative to the start of the respective IWGSC scaffold. The actual FASTA sequence is available through the hyperlink in the scaffold name (Column 1)
6 | Chromosome position | The position of the SNP relative to the chromosome pseudomolecules hosted at EnsemblPlants ([Release 27](http://archive.plants.ensembl.org/Triticum_aestivum/Info/Index))
7 | Rf | Reference: This is the base call at the position in the reference genome of Chinese Spring (CS) published by the IWGSC.
8 | wt | Wildtype: This is the base call at the particular position in a non-mutagenized Wild Type control of either the hexaploid variety Cadenza or the tetraploid variety Kronos.
9 | mt | Mutant: This is the base call at the position in the EMS-mutagenized individual from either the hexaploid variety Cadenza or the tetraploid variety Kronos.
10 | Het/hom | Classification of the individual as heterozygous or homozygous for the mutant allele. If the wildtype coverage (WT_cov) is 0 or <15% of the total reads then the SNP is called as homozygous mutant. Otherwise the SNP is called as heterozygous.
11 | WT cov | Wild type coverage: Number of reads with the Wild type allele at the position. 
12 | Mut cov | Mutant coverage: Number of reads with the Mutant allele at the position.
13 | Gene | This is the name of the IWGSC gene model that is present on the IWGSC scaffold. More than one gene can be present on a single scaffold. The “.X” ending refers to the transcript variant which was used to predict the effect of the mutation. The gene name is hyperlinked to the EnsemblPlants gene page.
14 | Consequence | Consequence of the mutation on the transcript as predicted by the Variant Effect Predictor (VEP) tool from Ensembl based on the IWGSC gene model. A full detail of the different effects predicted is described [in VEP](http://www.ensembl.org/info/genome/variation/predicted_data.html) 
15 | cDNA pos | Position of the mutation relative to the cDNA of the predicted IWGSC gene model.
16 | CDS pos | Position of the mutation relative to the coding sequence (CDS) of the predicted IWGSC gene model.
17 | Amino acids | Indicates whether a mutation leads to the change of an amino acid in the translated protein of the predicted gene model. For UTR, intron and synonymous variants this value is empty; for non-synonymous mutations the amino acids encoded by the wild type and mutant alleles are shown. For example a value of “P/L” means that the wild type codon encoding for a proline (P) residue was mutated to a codon encoding for a Leucine (L) residue.
18 | Codons | Sequence of the wild type / mutant codon in the mutant line. The uppercase letter indicates the base which was mutated. For example, cCa/cTa corresponds to a mutation in the middle position of the CCA codon (P) which was mutated to a CTA codon (L).
19 | Sift score | Sorting Intolerant From Tolerant (SIFT) probability score that that the amino acid change is tolerated. Scores <0.05 are considered deleterious whereas all others are considered tolerated. SIFT was implemented through Ensembl VEP as described in Krasileva et al; Materials and Methods section 3.6. 
20 | Primer type | The predicted specificity of the designed KASP assays according to its ability to preferentially amplify a single target genome (specific), discriminate against at least one alternative genome (semi-specific) or not able to discriminate and hence amplifying all genomes or paralogues of the gene (non-specific). Specific and semi-specific assays are preferred where possible for downstream validation of the mutation. Primer were designed using http://polymarker.tgac.ac.uk/  (Bioinformatics (2015) 31:2038-2039; doi:10.1093/bioinformatics/btv069) 
21 | Orientation | Plus (+) or minus (-) according to the strand orientation of wild type and alternative primers on the IWGSC scaffold (column 1) sequence.
22 | WT primer* | Sequence of the wild type primer. Uppercase bases within the primer sequence correspond to genome specific SNPs, whereas the 3’ uppercase base corresponds to the target EMS SNP.
23 | Alt primer* | Sequence of the alternative primer which amplifies the mutant allele. 
24 | Common | Common primer sequence for the KASP assay
25 | Multimap | Additional scaffolds to which a mutation could be defined based on the multi-map pipeline (see below)

* Note: The diagnostic allelic primers do not contain probe sequences for fluorescent dyes (FAM and HEX/VIC) used in a typical KASP assay. These must be added to the 5’ end of the primers. Add the FAM probe sequence (GAAGGTGACCAAGTTCATGCT) to the 5’ end of the WT primer and VIC/HEX probe (GAAGGTCGGAGTCAACGGATT) to the 5’ end of the Alt primer.

###Exporting results: 
The HTML output can also be exported as an Excel compatible “`.csv`” file by clicking on the “`Export`” button (Fig 3a). This allows users to download the results for a given scaffold, gene or mutant line and perform additional analysis and filtering steps in a local environment. 

###Filtering: 
The results can be filtered for specific terms or names by using the search box in the HTML output (Fig 3b). For example the search term “`stop`” will filter the results to show only those mutations which have a “`stop_gained`” consequence. To remove the filtering, press the “x” at the end of the Search box.

###Sorting: 
The results for a given column can be sorted by clicking directly on the column header (Fig 3c). For example to display the mutations based on their zygocity then the “`Het/Hom`” header can be clicked, or the “`cDNA pos`” header can be clicked to sort the mutations based on their position within the target gene cDNA.  

###Displaying columns: 
The specific column to be displayed can be modified by pressing the “`show/hide columns`” icon (Fig 3d) and selecting or deselecting the desired columns. 

##Categories of mutations:
We defined five categories of mutations to be displayed on the [www.wheat-tilling.com](www.wheat-tilling.com) website. The first three relate to the minimum number of reads including a mutation that were required by the MAPS pipeline to consider a mutation real. The minimum coverage (_MC_) to call a mutation was established independently for homozygous (_Hom_) and heterozygous (_Het_) mutants using the _HomMC_ and _HetMC_ parameters (See Krasileva et al; Materials and Methods section 3.2.1). We selected as the optimal threshold a minimum coverage of five mutant reads for heterozygous (_HetMC5_) and three for homozygous mutations (_HomMC3_). Additional mutations were also identified at lower coverages _HetMC4/HomMC3_ and _HetMC3/HomMC2_ but at the expense of potential errors. It is safer to use mutations identified at higher stringencies (_HetMC5/HomMC3_), but if a desired mutation is identified in the lower categories, it still has a good probability of being real. For a detailed discussion on the use of these categories please see Krasileva et al Main text, Supplemental Online Text section 2.3 and tables S6-S7.

1. _HetMC5/HomMC3_: Highest stringency level. We estimated the potential error in this category to be below 1% using a series of parameters. Mutations in this category are >99% EMS-type and the % EMS error was calculated at 0.2%.
1. _HetMC4/HomMC3_: Includes an additional ~350,000 Kronos and ~630,000 Cadenza mutants detected at heterozygous coverage of four. Mutations in this category are ~86% EMS-type in both populations and the % EMS error was calculated at <3%.
1. _HetMC3/HomMC2_: This includes an additional ~600,000 Kronos and ~1,050,000 Cadenza mutants detected at heterozygous coverage of three and homozygous coverage of two. Mutations in this category are >56% EMS and the %EMS error was calculated at 10%.

Two additional categories were used to classify mutations.  

4. _Multi-Map (MM)_: This category was used to designate regions which have high sequence similarity across multiple scaffolds and hence reads from regions mapped to multiple scaffolds. These regions corresponds to recently duplicated genes, homoeologues with unusually high sequence similarity or artificially duplicated scaffolds generated during the assembly of the IWGSC reference sequence (see Krasileva et al Materials and Methods Section 3.3). Information of the additional putative scaffolds to which the mutation could be mapped are presented in the last column of the table output (column 25).
5. _Residual Heterogeneity (RH)_: This category corresponds to SNPs which were present in multiple individuals and are most likely the result of residual heterogeneity in the initial seed stocks used for the EMS mutagenesis (see Krasileva et al Materials and Methods Section 3.4).

The [www.wheat-tilling.com](www.wheat-tilling.com) output displays by default _HetMC5/HomMC3_, MM and RH mutations. If users cannot find an adequate mutation within these categories they can click the “`Show lower quality mutations`” to display mutations classified as _HetMC4/HomMC3_ and _HetMC3/HomMC2_ (Fig 3e). 




