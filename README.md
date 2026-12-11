# Hbb-database-search-annotation
Database search and annotation of the human HBB nucleotide sequence using NCBI BLASTn.

# HBB Database Search and Annotation Using BLASTn

## Aim
To search a nucleotide sequence against a public biological database using BLAST and identify and annotate similar sequences based on sequence similarity.

## Introduction
BLAST (Basic Local Alignment Search Tool) is a bioinformatics tool provided by NCBI. It is used to compare a query DNA sequence with sequences available in public databases and identify similar sequences.

In this project, the human Hemoglobin Subunit Beta (HBB) nucleotide sequence was used as a query sequence to search for similar sequences using BLASTn.

## Tools and Database Used
- **NCBI:** National Center for Biotechnology Information
- **BLASTn:** Nucleotide sequence similarity search tool
- **Database:** NCBI Nucleotide (nt)
- **Query sequence:** Human HBB gene in FASTA format

## Methodology
1. Obtained the human HBB nucleotide sequence in FASTA format.
2. Opened the NCBI BLAST website.
3. Selected the BLASTn program.
4. Submitted the HBB FASTA sequence as the query.
5. Performed a search against the NCBI nucleotide database.
6. Examined the BLAST results based on query coverage, percentage identity and E-value.
7. Selected five matching sequences and prepared an annotation table.

## Results
The BLASTn search identified several sequences similar to the human HBB query sequence.

The five selected hits were included in the annotation table with their accession numbers, organism names, query coverage, percentage identity and E-values.

## Interpretation
The first BLAST hit showed 100% query coverage and 100% sequence identity with the human HBB reference sequence. Other highly similar sequences were identified in bonobo, chimpanzee and gorilla. A human HBB variant was also identified.

These results indicate a high degree of sequence similarity among the selected HBB sequences.

## Conclusion
The BLASTn analysis successfully identified nucleotide sequences similar to the human HBB query sequence. The results demonstrate how NCBI BLAST can be used for nucleotide sequence comparison and basic biological annotation.

## Files Included
- `HBBsequence.fasta` – Input nucleotide sequence.
- `Annotation_Table.csv` – Table of five selected BLAST hits.
- `Interpretation.md` – Interpretation of the BLAST results.

## Reference
NCBI BLAST: https://blast.ncbi.nlm.nih.gov/Blast.cgi

NCBI Nucleotide: https://www.ncbi.nlm.nih.gov/nuccore/
