# Shinotate
A shiny app for querying processed and annotated transcriptome data stored in [Trinotate](https://trinotate.github.io/) databases.  

Watch a brief introduction to Shinotate below (from the useR!2018 conference):  
[![Shinotate at use!R](http://img.youtube.com/vi/3cRG-wyxrtM/0.jpg)](https://www.youtube.com/watch?v=3cRG-wyxrtM "Shinotate at use!R")

## Main features
### Transcriptome Stats
* Summarise number of annotated features (table)  
* Show ExN50 plot [Transcriptome-Contig-Nx-and-ExN50-stats](https://github.com/trinityrnaseq/trinityrnaseq/wiki/Transcriptome-Contig-Nx-and-ExN50-stats)  
 
### Annotation
* Select from available transcriptome databases and custom annotation tables  
* Allow filtering based on keyword/transcript/gene  
* Download selected sequences and annotation table  
* Summarise annotation metrics, such as Pfam domains and KEGG pathways (as table/infographics)

### Expression
* Show selected transcript expression (in a table/graph)  
* Allow consolidating multiple transcripts under one gene name/symbol   
* Provide basic plotting of normalised expression data  

### Metadata
* Provide basic information on the experimental design (samples, replicates), sequencing platform (read files), etc.  
* EDA of expression data per sample (PCA plot)  
* Selection/exclusion of samples from the analysis  
* Analysis methods/pipeline (Rmarkdown)