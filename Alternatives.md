# Shinotate
A shiny server app to deliver processed and annotated transcriptome data stored in [Trinotate](https://trinotate.github.io/) databases

## Main features
* Select from available transcriptome databases or custom tables  
* Allow filtering based on keyword/transcript/gene  
* Download selected sequences or annotation table  
* Provide basic summarised information (sequences, annotation, expression)  
### Expression
* Show selected transcript expression (in a table and graph)  
* Allow consolidating multiple transcripts under one gene name/symbol   
* Provide basic plotting (expression)  
### Metadata
* Provide basic information on the experimental design (samples, replicates), sequencing platform (read files), etc.  
* Analysis methods/pipeline (Rmarkdown)  
 

* [https://trinotate.github.io/TrinotateWeb.html](TrinotateWeb) - Graphical Interface for Navigating Trinotate Annotations and Expression Analyses. Part of the Trinotate package, provides similar functionality, but implemented in perl and [canvasXpress](https://canvasxpress.org/html/index.html)  
* [trinotateR](https://github.com/cstubben/trinotateR) - an R package to summarize annotation reports from Trinotate  
* 