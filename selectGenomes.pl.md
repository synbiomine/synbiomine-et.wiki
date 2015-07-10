# Sources

* NCBI
  * FTP base is ftp://ftp.ncbi.nlm.nih.gov/genomes/

# Actions

* Assembly summary information from NCBI (ASSEMBLY_REPORTS/assembly_summary_refseq.txt).
  * Format is ...\<tax-id>\t\<species-tax-id>\t\<organism-name>...\<assembly-level>...
  * Select entries where organism names match "Bacillus", "Escherichia" and "Geobacillus" and other criteria.
  * Writes selected entries to <data_dir>/genbank/current/synbiomine_selected_assembly_summary_refseq.txt for use in next step.