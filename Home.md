fetchSynbioData_v3.pl fetches raw data from these sources

* EBI 
  * FTP base is ftp://ftp.ebi.ac.uk/pub/databases/
* KEGG
  * Webservice URL is http://www.genome.jp/dbget-bin/www_bfind_sub
* NCBIfetchSynbioData_v3.pl fetches raw data from these sources

* EBI 
  * FTP base is ftp://ftp.ebi.ac.uk/pub/databases/
* KEGG
  * Webservice URL is http://www.genome.jp/dbget-bin/www_bfind_sub
* NCBI
  * FTP base is ftp://ftp.ncbi.nlm.nih.gov/genomes/

Data is fetched and processed in this order

* Assembly summary information from NCBI (ASSEMBLY_REPORTS/assembly_summary_refseq.txt).
  * Format is ...\<tax-id>\t\<species-tax-id>\t\<organism-name>...\<assembly-level>...
  * Select entries where organism names match "Bacillus", "Escherichia" and "Geobacillus".
  * Construct information later used for downloading individual organism files.
* Map of taxon IDs to GO annotations from the EBI (GO/goa/proteomes/proteome2taxid).
  * Format is \<taxon-name>\t\<taxon-id>\t\<go-annotation-filename>
  * Select entries where organism names match "Bacillus", "Escherichia" and "Geobacillus".
* GO annotation files from the EBI (GO/goa/proteomes) for organisms that we have selected and where the GO annotation exists.
* UniProt
  * Additional sequences to the UniProt data set that represent all annotated splice variants (uniprot/current_release/knowledgebase/complete/uniprot_sprot_varsplic.fasta.gz)
  * Schema definition for UniProt XML (uniprot/current_release/knowledgebase/complete/uniprot.xsd)
  * UniProt keyword list (uniprot/current_release/knowledgebase/complete/docs/keywlist.tar.gz)
* NCBI
  * Selected species assembly reports, FASTA and GFF files (refseq/bacteria/).
* KEGG
  * FTP base is ftp://ftp.ncbi.nlm.nih.gov/genomes/

Data is fetched and processed in this order

* Assembly summary information from NCBI (ASSEMBLY_REPORTS/assembly_summary_refseq.txt).
  * Format is ...\<tax-id>\t\<species-tax-id>\t\<organism-name>...\<assembly-level>...
  * Select entries where organism names match "Bacillus", "Escherichia" and "Geobacillus".
  * Construct information later used for downloading individual organism files.
* Map of taxon IDs to GO annotations from the EBI (GO/goa/proteomes/proteome2taxid).
  * Format is \<taxon-name>\t\<taxon-id>\t\<go-annotation-filename>
  * Select entries where organism names match "Bacillus", "Escherichia" and "Geobacillus".
* GO annotation files from the EBI (GO/goa/proteomes) for organisms that we have selected and where the GO annotation exists.
* UniProt
  * Additional sequences to the UniProt data set that represent all annotated splice variants (uniprot/current_release/knowledgebase/complete/uniprot_sprot_varsplic.fasta.gz)
  * Schema definition for UniProt XML (uniprot/current_release/knowledgebase/complete/uniprot.xsd)
  * UniProt keyword list (uniprot/current_release/knowledgebase/complete/docs/keywlist.tar.gz)
* NCBI
  * Selected species assembly reports, FASTA and GFF files (refseq/bacteria/).
* KEGG