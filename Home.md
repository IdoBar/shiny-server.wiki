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
 
 
## Implementation
### Hosting
* Shiny server hosted on a cloud-service (AWS, **NECTAR**, DigitalOcean, etc.) - see [details](http://deanattali.com/2015/05/09/setup-rstudio-shiny-server-digital-ocean/)  
* Enable user authentication and secure connection (TLS/SSL) - this is available as a built-in functionality in shiny-server pro, but can be implemented in the Shiny-server open source edition through `nginx` (see this [guide](https://www.r-bloggers.com/add-authentication-to-shiny-server-with-nginx/)), or by a third-party service, such as [Auth0](https://auth0.com/blog/adding-authentication-to-shiny-server/)  
* Mount analysis servers to the cloud-server using `sshfs` - see [details](https://www.digitalocean.com/community/tutorials/how-to-use-sshfs-to-mount-remote-file-systems-over-ssh) (currently not implemented due to performance and stability issues)  

### Data Preparation
Shinotate connects to a Trinotate `.sqlite` database and assumes that it had been populated with the standard BLAST, GO and Pfam annotations, following the steps detailed in the Trinotate documentation. Shinotate will present by default the standard BLAST annotation table, but quite often (specially when analysing non-model species), a custom BLAST is performed against the general non-redundant nucleotide and protein NCBI databases (nt/nr, respectively). Shinotate can use these additional annotation tables and they should be loaded into the Trinotate database, as follows:
   
1. Annotate the predicted protein/nucleotide sequences against the chosen database with BLASTp/BLASTn  
2. Make sure to use `-outfmt 6` (tabular, additional fields such as taxonomy groups are optional)  
3. Create a table for the custom BLAST results and import the results table into it  
4. Add to the same table any additional BLAST results and populate the `DatabaseSource` column with the relevant database source  

```
# Run BLASTp on transdecoder predicted proteins
blastp -db nr -outfmt "6 std stitle staxids sscinames scomnames" -max_target_seqs 1 -max_hsps 1 -evalue 1e-7 -query input.fasta.transdecoder.pep -num_threads 4 > output.blastp.nr.outfmt6

# load BLASTp results to Trinotate
printf "BEGIN TRANSACTION;\n\
CREATE TABLE Blast_tax (TrinityID, Accession,PercentIdentity REAL, length INT, MisMatch INT,GapOpen INT,\
QueryStart REAL,QueryEnd REAL,SubjecttStart REAL,SubjectEnd REAL,Evalue REAL,BitScore REAL, Description, \
Tax_id, Tax_name, Common_name);\n\
.import output.blastp.nr.outfmt6 Blast_tax\n\
ALTER TABLE Blast_tax ADD COLUMN DatabaseSource varchar default '';\n\
UPDATE Blast_tax SET DatabaseSource='nr' WHERE DatabaseSource='';\n\
CREATE INDEX Blast_tax_ID_idx ON Blast_tax (TrinityID, BitScore);\n\
COMMIT;\n" | sqlite Trinotate.sqlite

# Load BLASTn results to Trinotate (ignore import warnings about number of columns)
printf "BEGIN TRANSACTION;\n\
.import input.fasta.blastn.nt.outfmt6 Blast_tax\n\
UPDATE Blast_tax SET DatabaseSource='nt' WHERE DatabaseSource='';\n\
COMMIT;\n" | sqlite Trinotate.sqlite
```

5. Modify the SQL query in Shinotate to use the new table (in the settings tab)  

Additional tables containing other annotations, such as InterPro and KEGG can be loaded as well and joined together to provide a more comprehensive annotation for each script (see example below). Make sure to use `TrinityID` as the sequence/protein identifier. 
 
Once all annotation tables were loaded, additional experimental and expression information need to be addressed. (experimental groups, count matrices, differential expression, clustering, etc.). 

## Alternatives
* [https://trinotate.github.io/TrinotateWeb.html](TrinotateWeb) - Graphical Interface for Navigating Trinotate Annotations and Expression Analyses. Part of the Trinotate package, provides similar functionality, but implemented in perl and [canvasXpress](https://canvasxpress.org/html/index.html)  
* [trinotateR](https://github.com/cstubben/trinotateR) - an R package to summarize annotation reports from Trinotate  
* 