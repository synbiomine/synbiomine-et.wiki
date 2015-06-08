fetchSynbioData_v3.pl fetches raw data for synbiomine.org from
* EBI 
  * Map of taxon IDs to GO annotations (ftp://ftp.ebi.ac.uk/pub/databases/GO/goa/proteomes/proteome2taxid).
    * Format is \<organism-name>\t\<taxon-id>\t\<go-annotation-filename>
  * GO annotation files for selected species (ftp://ftp.ebi.ac.uk/pub/databases/GO/goa/proteomes).
  * UniProt
    * Additional sequences to the UniProt data set that represent all annotated splice variants (ftp://ftp.ebi.ac.uk/pub/databases/uniprot/current_release/knowledgebase/complete/uniprot_sprot_varsplic.fasta.gz)
    * Schema definition for UniProt XML (ftp://ftp.ebi.ac.uk/pub/databases/uniprot/current_release/knowledgebase/complete/uniprot.xsd)
    * UniProt keyword list (ftp://ftp.ebi.ac.uk/pub/databases/uniprot/current_release/knowledgebase/complete/docs/keywlist.tar.gz)
* NCBI
  * Assembly summary information (ftp://ftp.ncbi.nlm.nih.gov/genomes/ASSEMBLY_REPORTS/assembly_summary_refseq.txt).
  * Selected species assembly reports, FASTA and GFF files (ftp://ftp.ncbi.nlm.nih.gov/genomes/refseq/bacteria/).
* KEGG