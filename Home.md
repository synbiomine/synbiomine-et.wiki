This repository contains scripts used by synbiomine.org to download data from various genetic databases.  Some of this is loaded by existing InterMine data transformers.  Other data is transformed by further scripts into an item XML format that can be directly loaded into InterMine.  The scripts are as follows

* createNewDatasetStructure.py - creates a new dataset structure to be populated by the other scripts.
* [[selectGenomes.pl]] - selects genomes for which we want data in all other steps from NCBI refseq summary info.
* [[fetchSynbioData.pl]] - downloads data from various sources and produces some summary files.
* writeSynbioMineProjectXML.pl - creates InterMine project XML entries from downloaded Genbank data.
* eggNog/fetchEggNogData.py - fetches and filters EggNOG data files required by eggNog2ItemsXML.pl.  The contents of fetched files never change but id_conversion.tsv, for instance, is >4G and ftp is slow.  Therefore, this script will reuse existing files if already present.
* eggNog/eggNog2ItemsXML.pl - produces functional categories and EggNOG orthology groups.  Maps selected organism genes to these to produce InterMine items XML.  Uses data from fetchEggNogData.py
* kegg/[[kegg_org_pathway_doc.pl]] - Creates tab delimited <kegg-org-id>_gene_map.tab files
* kegg/[[kegg_path2react_items.pl]] - Creates InterMine XML to represent generic mappings of reactions to all pathways.
* kegg/writeKeggPathProjectXML.pl - Generate and optionally insert a kegg-pathway source entry into an InterMine project XML.
* orthodb/writeOrthoDbProjectXML.pl - Generate and optionally insert an orthdb source entry into an InterMine project XML.
* pubmed/writePubMedProjectXML.pl - Generate and optionally insert a pubmed-gene entry into an InterMine project XML file.This repository contains scripts used by synbiomine.org to download data from various genetic databases.  Some of this is loaded by existing InterMine data transformers.  Other data is transformed by further scripts into an item XML format that can be directly loaded into InterMine.  The scripts are as follows

* createNewDatasetStructure.py - creates a new dataset structure to be populated by the other scripts.
* [[selectGenomes.pl]] - selects genomes for which we want data in all other steps from NCBI refseq summary info.
* [[fetchSynbioData.pl]] - downloads data from various sources and produces some summary files.
* writeSynbioMineProjectXML.pl - creates InterMine project XML entries from downloaded Genbank data.
* eggNog/fetchEggNogData.py - fetches and filters EggNOG data files required by eggNog2ItemsXML.pl.  The contents of fetched files never change but id_conversion.tsv, for instance, is >4G and ftp is slow.  Therefore, this script will reuse existing files if already present.
* eggNog/eggNog2ItemsXML.pl - produces functional categories and EggNOG orthology groups.  Maps selected organism genes to these to produce InterMine items XML.  Uses data from fetchEggNogData.py
* kegg/[[kegg_org_pathway_doc.pl]] - Creates tab delimited <kegg-org-id>_gene_map.tab files
* kegg/[[kegg_path2react_items.pl]] - Creates InterMine XML to represent generic mappings of reactions to all pathways.
* kegg/writeKeggPathProjectXML.pl - Generate and optionally insert a kegg-pathway source entry into an InterMine project XML.
* orthodb/writeOrthoDbProjectXML.pl - Generate and optionally insert an orthdb source entry into an InterMine project XML.
* pubmed/writePubMedProjectXML.pl - Generate and optionally insert a pubmed-gene entry into an InterMine project XML file.
* uniprot/writeUniprotProjectXML.pl - Generate and optionally insert uniprot, uniprot-fasta and uniprot-keywords entries into an InterMine project XML file.
* [[expression_GEO.pl]] - Processes Gene Expression Omnibus (GEO) series data into a form digestible by geo_expression_2itemsXML.pl.  At this point, whole-genome analysis sets of Bacillus subtilis subsp. 168 (Nicolas et al. (2012), PMID: 22383849) and E Coli K-12 (Faith et al. (2007), PMID: 17214507).
* geo_expression_2itemsXML.pl - Converts data from expression_GEO.pl into InterMine items XML loading form.
* [[nicolasExpr_toItemsXML.pl]] - Converts data on promoter sequences, operons and transcription factors from Table S4 in the Nicolas et al. (2012) publication to items XML.
* [[dbtbs2itemsXML.pl]] - Transforms privately provided dbtbs.xml file from dbtbs.hgc.jp into InterMine items XML.
* [[path2model_itemsXML.pl]] - Transforms whole genome analysis files from the Path2Models project into InterMine items XML.

* [[expression_GEO.pl]] - Processes Gene Expression Omnibus (GEO) series data into a form digestible by geo_expression_2itemsXML.pl.  At this point, whole-genome analysis sets of Bacillus subtilis subsp. 168 (Nicolas et al. (2012), PMID: 22383849) and E Coli K-12 (Faith et al. (2007), PMID: 17214507).
* geo_expression_2itemsXML.pl - Converts data from expression_GEO.pl into InterMine items XML loading form.
* [[nicolasExpr_toItemsXML.pl]] - Converts data on promoter sequences, operons and transcription factors from Table S4 in the Nicolas et al. (2012) publication to items XML.
* [[dbtbs2itemsXML.pl]] - Transforms privately provided dbtbs.xml file from dbtbs.hgc.jp into InterMine items XML.
* [[path2model_itemsXML.pl]] - Transforms whole genome analysis files from the Path2Models project into InterMine items XML.
