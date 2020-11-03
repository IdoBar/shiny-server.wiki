## Hosting
* Shiny server hosted on a cloud-service (AWS, **NECTAR**, DigitalOcean, etc.) - see details in [Dean Attali's Blog](http://deanattali.com/2015/05/09/setup-rstudio-shiny-server-digital-ocean/). I wrote a script to automate installation and setup in Ubuntu: [install_shiny_server.bash](https://gist.github.com/IdoBar/3d5979cc5ac2bc903ac0d957fce21335) (downloaded links are automagically updated with recent versions of [RStudio-server](https://www.rstudio.com/products/rstudio/download-server/) and [Shiny-server](https://www.rstudio.com/products/shiny/download-server/))  
* Enable user authentication and secure connection (TLS/SSL) - this is available as a built-in functionality in Shiny-server pro, but can also be implemented in the Shiny-server open source edition through `nginx`'s user authentication (see this [guide in r-bloggers](https://www.r-bloggers.com/add-authentication-to-shiny-server-with-nginx/)), or by a third-party service, such as [Auth0](https://auth0.com/blog/adding-authentication-to-shiny-server/)  
* Mount analysis servers to the cloud-server using `sshfs` - see this [guide](https://www.digitalocean.com/community/tutorials/how-to-use-sshfs-to-mount-remote-file-systems-over-ssh) from Digital Ocean (currently not implemented due to performance and stability issues)  

## Data Preparation
### BLAST Annotation tables
**Shinotate** connects to a Trinotate `.sqlite` database and assumes that it had been populated with the standard BLAST, GO and Pfam annotations, following the steps detailed in the Trinotate documentation. Shinotate will present by default the standard BLAST annotation table, but quite often (specially when analysing non-model species), a custom BLAST is performed against the general non-redundant nucleotide and protein NCBI databases (nt/nr, respectively). **Shinotate** can use these additional annotation tables and they should be loaded into the Trinotate database, as follows:
   
1. Annotate the predicted protein/nucleotide sequences against the chosen database with BLASTp/BLASTn  
2. Make sure to use `-outfmt 6` (tabular format), but additional fields such as taxonomy ids `staxids` and full description `stitle` are highly recommended (see example below and full specification of available fields at the [Metagenomics wiki](http://www.metagenomics.wiki/tools/blast/blastn-output-format-6))    
3. Create a table for the custom BLAST results and import the results table into it  
4. Add to the same table any additional BLAST results and populate the `DatabaseSource` column with the relevant database source  
5. Modify the SQL query in **Shinotate** to use the new table (in the settings icon on the side bar)  

Example code:  
```
# Run BLASTp on transdecoder predicted proteins
blastp -db nr -outfmt "6 std stitle staxids sscinames scomnames" -max_target_seqs 1 -max_hsps 1\
 -evalue 1e-7 -query input.fasta.transdecoder.pep -num_threads 4 > output.blastp.nr.outfmt6

# load BLASTp results to Trinotate
printf "BEGIN TRANSACTION;\n\
CREATE TABLE Blast_tax (TrinityID, Accession,PercentIdentity REAL, length INT, MisMatch INT,GapOpen INT,\
QueryStart REAL,QueryEnd REAL,SubjecttStart REAL,SubjectEnd REAL,Evalue REAL,BitScore REAL, Description, \
Tax_id, Tax_name, Common_name);\n\
.mode tabs\n\
.import output.blastp.nr.outfmt6 Blast_tax\n\
ALTER TABLE Blast_tax ADD COLUMN DatabaseSource varchar default '';\n\
UPDATE Blast_tax SET DatabaseSource='nr' WHERE DatabaseSource='';\n\
CREATE INDEX Blast_tax_ID_idx ON Blast_tax (TrinityID, BitScore);\n\
COMMIT;\n" | sqlite Trinotate.sqlite

# Load BLASTn results to Trinotate 
printf "BEGIN TRANSACTION;\n\
.mode tabs\n\
.import input.fasta.blastn.nt.outfmt6 Blastn_temp\n\
INSERT INTO Blast_tax SELECT *,'nt' FROM Blastn_temp;\n\
DROP TABLE Blastn_temp;\n\
COMMIT;\n" | sqlite Trinotate.sqlite
```
### Custom Annotation tables
Additional tables containing other annotations, such as InterPro and KEGG can be loaded as well and joined together to provide a more comprehensive annotation for each transcript. Make sure to use `TrinityID` as the sequence/protein identifier.  

:information_source:  The animation below demonstrates how to use the `Trinotate db settings` button (green gear button on the side bar) to enter custom SQL queries or change the source Trinotate db file. Note that selecting a file displays a list of the underlying tables in the db, to assist in identifying the table names and constructing the query.

<kbd>
  [[/images/screencasts/db_settings.gif|Shinotate db settings]]
</kbd>


### Samples and Expression tables
Once all annotation tables were loaded, additional experimental and expression information need to be added (such as experimental groups, count matrices, differential expression, clustering, etc.).  Loading this additional information can be performed by the `runMe.sh` script provided with Trinotate, but only if the analysis pipeline followed the exact steps detailed in the [Trinity DE guide](https://github.com/trinityrnaseq/trinityrnaseq/wiki/Trinity-Differential-Expression). To load these tables separately from the main pipeline, one should extract and modify the relevant commands from the _Load Expression info and DE analysis results for Trinotate-web_ section of the [runMe.sh script](https://github.com/Trinotate/Trinotate/blob/master/sample_data/runMe.sh).  The documentation of this process is scarce and the above was found from searching through Trinity and Trinotate Google mailing list groups ([comment by Brian Haas](https://groups.google.com/d/msg/trinityrnaseq-users/cw-FyjW2ELY/5SjG96kDDwAJ)).  

Given the restrictive nature of the procedure mentioned above, **Shinotate** was designed to enable the user to load custom sample tables and count matrices (raw or normalised), perform count normalisation if requested, produce exploratory data analysis PCA plots, exclude outlier samples and plot normalised expression of selected genes/transcripts.

:information_source: To load a custom samples table (must be named samples_table), create a tab delimited file containing the sample id in the first column (make sure to use the same sample names used to produce the count matrix).  
Example code:
```
# Load samples table results to Trinotate 
printf "BEGIN TRANSACTION;\n\
.mode tabs\n\
.headers on\n\
.import samples_table.txt samples_table\n\
COMMIT;\n" | sqlite Trinotate.sqlite
```
