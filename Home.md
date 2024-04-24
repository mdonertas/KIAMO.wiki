# Welcome to KIAMO Wiki

**KIAMO (Killifish Immune Ageing MultiOmics)** is a web-based analytical tool designed to explore the effects of ageing on gene expression in killifish (GRZ-AD strain) at the proteomics and single-cell RNA sequencing (scRNA-Seq) levels. This platform allows researchers to investigate gene expression changes associated with ageing in killifish kidney marrow and plasma.

**[Access here](https://genome.leibniz-fli.de/shiny/kiamo)**

## Getting Started
### Selecting a Gene

To begin your analysis:
- Enter the Gene Symbol in the search bar or select it from the dropdown menu.
- Click GO to retrieve the data.

### Filtering Gene Lists
You can filter the gene list based on proteomics expression change with age by selecting the following options:
- Increase with age in kidney marrow
- Decrease with age in kidney marrow
- Significant change with age in kidney marrow
- Increase with age in plasma
- Decrease with age in plasma
- Significant change with age in plasma

After selecting your desired filters, click Filter to apply them.

## Understanding the Data Panels

### Plasma Proteomics

This panel shows a box plot representing the change in protein expression between young (5 x 7-week-old) and old (5 x 16-week-old) fish. Log2 fold change, and p-value calculated using a non-parametric Wilcoxon test are given on the plot. 

### Kidney Marrow Proteomics
Here, you see a box plot similar to the Plasma Proteomics panel but for the kidney marrow.

### Kidney Marrow scRNASeq
The t-SNE plot visualizes unsupervised clustering of RNA-Seq data, allowing you to observe gene expression levels (colour) and prevalence (number of dark-coloured points). By clicking on the tSNE plot, you can see the cluster annotation.

The dot plot shows the percentage of cells expressing the gene (size) and the mean normalized expression level (colour) across different cell types.

## Example Use Cases

### Case 1: Genes with discrepant expression patterns at proteome and scRNASeq levels

Let's assume we are interested in genes that show an increase with age in kidney marrow. We use the filters:
- Increase with age in kidney marrow
- Significant change with age in kidney marrow

![image](https://github.com/mdonertas/KIAMO/assets/25200633/24080732-12d1-4a1e-985a-ff24015c6000)

Upon some exploration, we may encounter cases with discrepant expression patterns in proteomics and scRNASeq, like in the case of SOD1, superoxide dismutase 1, which shows an increase in expression at the proteomics level while the expression levels or the prevalence across cells seem to be stable or reverse*. This may indicate potential changes at the bulk level either due to cell composition changes or translation differences. KIAMO can be used as an initial exploration tool for further hypothesis generation.

*Please note that because of the sample size (two young vs three old) comparison in scRNASeq data, this data should not be used to make strong conclusions about expression changes at the single-cell level but can be used as an exploration tool for further analysis.

### Case 2: Exploration of specific genes of interest

Using KIAMO, we can explore the expression of different proteins we are interested in and how their expression changes with age in plasma and kidney marrow at the protein level. We can also explore cell-type specificity using scRNAseq data. For example, we can use this tool to explore the expression of the proliferation-associated gene PCNA.

![image](https://github.com/mdonertas/KIAMO/assets/25200633/eebbdd9f-e7a0-47e6-8a57-5ab863d3c56b)


