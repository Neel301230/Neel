# Neel
hello

This project contains two R scripts that perform different bioinformatics analyses. The first script focuses on gene expression analysis using RNA-seq data. The input for this part is a tab-delimited count matrix (gene_expression.tsv), where the first column contains gene identifiers. The script imports the dataset, calculates the mean expression for each gene across three samples, identifies the top ten most highly expressed genes, counts the number of lowly expressed genes (those with a mean expression value below 10), and visualizes the overall distribution of gene expression with a histogram on a log10 scale. The outputs from this script include summary tables showing the first six genes, the top ten expressed genes, and the number of low-expression genes, as well as a histogram plot that illustrates the expression profile across all genes.

The second script carries out comparative sequence analysis between Escherichia coli MG1655 and Mycobacterium tuberculosis. The inputs for this section are coding DNA sequence (CDS) FASTA files downloaded from Ensembl Bacteria. The script determines the number of CDS entries for each organism, calculates the total coding DNA length, and compares CDS length distributions using both descriptive statistics (mean and median) and boxplots. It also analyzes nucleotide and amino acid frequencies, examines codon usage (including counts and relative synonymous codon usage, RSCU), and performs amino acid k-mer analysis for k = 3, 4, and 5 to highlight over- and under-represented motifs. The outputs include summary tables, boxplots of CDS length distributions, barplots of nucleotide and amino acid frequencies, codon usage barplots, and comparative barplots for protein k-mers.

Both scripts are written in R (version 4.0 or higher) and require the seqinr and R.utils packages. They can be executed in R or RStudio, with results displayed as console tables and plots. The first script (partA_gene_expression.R) should be used for expression data analysis, while the second (partB_sequence_analysis.R) is designed for sequence and codon usage analysis.



This project contains two R scripts for bioinformatics data analysis:

Part A — Gene Expression Analysis

Input: RNA-seq gene expression counts (gene_expression.tsv)

Tasks:

Import gene expression matrix

Calculate per-gene mean expression

Identify top expressed genes

Count lowly expressed genes (mean < 10)

Visualize distribution of expression with histogram

Outputs:

Summary tables (first 6 genes, top 10 genes by mean expression, count of low-expression genes)

Histogram: distribution of mean expression (log10-scaled)

Part B — Comparative Sequence Analysis

Input: CDS FASTA files from Ensembl Bacteria

Escherichia coli MG1655 (ecoli_cds.fa)

Mycobacterium tuberculosis (mtb_cds.fa)

Tasks:

Count CDS entries per organism

Compute total coding DNA length

Compare CDS length distributions (boxplot + mean/median table)

Analyze nucleotide and amino acid frequencies

Calculate codon usage (counts and RSCU)

Protein motif analysis using amino acid k-mers (k=3,4,5)

Outputs:

Tables (CDS counts, total DNA length, CDS length statistics)

Boxplot: CDS length distribution

Barplots: nucleotide, amino acid, and codon frequency (top codons by RSCU)

Comparative barplots of protein k-mers (over- and under-represented)

Requirements

R (≥ 4.0)

Packages: seqinr, R.utils

How to Run

Clone or download this repository.

Run scripts in R or RStudio:

partA_gene_expression.R → performs expression data analysis.

partB_sequence_analysis.R → performs CDS and codon usage analysis.

Outputs will be displayed in the R console and as plots.