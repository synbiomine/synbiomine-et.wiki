# Sources

* EBI 
  * FTP base is ftp://ftp.ebi.ac.uk/pub/databases/
* KEGG
  * Data retrieval URL is http://www.genome.jp/dbget-bin/www_bfind_sub
    * This is an URL that returns human readable results.  Really want to use a proper data webservice URL.
* NCBI
  * FTP base is ftp://ftp.ncbi.nlm.nih.gov/genomes/
* UniProt
  * Data retrieval URL is http://www.uniprot.org/uniprot

# Actions

* Assembly summary information from NCBI (ASSEMBLY_REPORTS/assembly_summary_refseq.txt).
  * Format is ...\<tax-id>\t\<species-tax-id>\t\<organism-name>...\<assembly-level>...
  * Select entries where organism names match "Bacillus", "Escherichia" and "Geobacillus".
  * Construct information later used for downloading individual organism files.
* Map of taxon IDs to GO annotations from the EBI (GO/goa/proteomes/proteome2taxid).
  * Format is \<taxon-name>\t\<taxon-id>\t\<go-annotation-filename>
  * Select entries where organism names match "Bacillus", "Escherichia" and "Geobacillus".
* GO annotation files from the EBI (GO/goa/proteomes) for organisms that we have selected and where the GO annotation exists.
* UniProt summary files from EBI
  * Additional sequences to the UniProt data set that represent all annotated splice variants (uniprot/current_release/knowledgebase/complete/uniprot_sprot_varsplic.fasta.gz)
  * Schema definition for UniProt XML (uniprot/current_release/knowledgebase/complete/uniprot.xsd)
  * UniProt keyword list (uniprot/current_release/knowledgebase/complete/docs/keywlist.tar.gz)
* NCBI
  * Selected species assembly reports, FASTA and GFF files (refseq/bacteria/).
* KEGG
  * Organism codes to construct input files used by InterMine.
* UniProt
  * Swiss-Prot entries for selected organisms.
  * TrEMBL entries for selected organisms.

# Outputs

* genbank/
  * Assembly summary file (assembly_summary_refseq.txt).  Used to select organisms.
  * NCBI assembly directories with \<assembly-id>_\<assembly_name> format containing assembly report (*_assembly_report.txt), FASTA (*.fna) and GFF (*.gff) files
* go-annotation/
  * Map of NCBI taxon IDs to GO annotation filenames (proteome2taxid).
  * GO annotation files (*.goa).
* kegg/
  * kegg_org.txt and kegg_taxa.txt relating taxon IDs to KEGG organism names for InterMine loading.
* taxons/
  * taxons_<date>.txt taxon ID space separated summary file for InterMine loading.
* uniprot/
  * Additional sequences to the UniProt data set that represent all annotated splice variants (uniprot_sprot_varsplic.fasta).
  * Schema definition for UniProt XML (uniprot.xsd).
  * UniProt keyword list (keywlist.xml).
  * Swiss-Prot organism protein information where available (<taxon-id>_uniprot_sprot.xml).
  * TrEMBL organism protein information where available (<taxon-id>_uniprot_trembl.xml).