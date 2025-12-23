Overview

>This project contains a Python script for analysing TP53 somatic mutation data across multiple cancer sites. The script filters mutation datasets, identifies mutation hotspots at the codon level, and visualises mutation patterns using summary plots.


Functionality

>The script performs the following steps:

>Loads tab-separated mutation data files

>Filters to key mutation-related columns

>Extracts codon positions from protein change annotations

>Identifies the top 10 most frequent mutation hotspots

>Computes mutation type distributions


Generates:

>Bar plots of mutation hotspot frequency

>Pie charts of mutation type composition

>Exports filtered datasets as CSV files for downstream analysis


Input

>Tab-separated mutation data files containing at least the following columns:

>Sample ID

>Protein Change

>Cancer Type

>Cancer Type Detailed

>Mutation Type

>User-specified cancer site names (entered interactively)

>Corresponding file paths for each site


Output

>Hotspot bar plots and mutation type pie charts (displayed during runtime)

>Filtered CSV files saved per cancer site


Dependencies

>Python

>pandas

>matplotlib


Project Status

>This is an early-stage analytical script developed as part of an exploratory cancer genomics project. The current implementation is designed for local use and will be refactored and modularised in future versions.

Author

>Dhashvin Ravikumar