fetchSynbioData_v3.pl fetches raw data for synbiomine.org from
* EBI 
  * FTP base is ftp://ftp.ebi.ac.uk/pub/databases/
  * Map of taxon IDs to GO annotations (GO/goa/proteomes/proteome2taxid).
    * Format is \<organism-name>\t\<taxon-id>\t\<go-annotation-filename>
  * GO annotation files for selected species (GO/goa/proteomes).
  * UniProt
    * Additional sequences to the UniProt data set that represent all annotated splice variants (uniprot/current_release/knowledgebase/complete/uniprot_sprot_varsplic.fasta.gz)
    * Schema definition for UniProt XML (uniprot/current_release/knowledgebase/complete/uniprot.xsd)
    * UniProt keyword list (uniprot/current_release/knowledgebase/complete/docs/keywlist.tar.gz)
* NCBI
  * FTP base is ftp://ftp.ncbi.nlm.nih.gov/
  * Assembly summary information (genomes/ASSEMBLY_REPORTS/assembly_summary_refseq.txt).
  * Selected species assembly reports, FASTA and GFF files (genomes/refseq/bacteria/).
* KEGG