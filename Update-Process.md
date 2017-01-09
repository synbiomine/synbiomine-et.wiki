    COLLECTION_PATH=/where/you/want/to/build/the/new/dataset/collection
    ECOCYC_DATA_PATH=/separately/obtained/ecocyc/data

    ./infra/createDataset.py etc/project.xml.template etc/genomic_model.xml \ 
        $COLLECTION_PATH
    ./infra/selectGenomes.pl -p etc/pre_selected_genomes.txt $COLLECTION_PATH

    # TODO: Put proteome2taxid somewhere other than goa/ 
    # to stop InterMine trying to load it as a go annotation file
    ./infra/fetchSynbioData.pl $COLLECTION_PATH
    ./infra/writeSynbioMineProjectXml.pl $COLLECTION_PATH

    # ecocyc_pathways_flat_files_2itemsXML.py needs files pathways.dat and pathways.col 
    # from Ecocyc for E coli K-12 MG1655. Unfortunately, these are only available 
    # under a license, though the data itself redistributable.  Therefore, you need to
    # first obtain these and put them at $ECOCYC_DATA_PATH
    ./sources/ecocyc/fetchEcocycData.py $ECOCYC_DATA_PATH $COLLECTION_PATH
    ./sources/ecocyc/ecocyc_pathways_flat_files_2itemsXML.py $COLLECTION_PATH
    ./sources/ecocyc/writeEcocycProjectXml.py $COLLECTION_PATH

    ./sources/uniprot/writeUniprotProjectXml.py $COLLECTION_PATH

    ./sources/eggnog/fetchEggNogData-v4p5.py $COLLECTION_PATH
    ./sources/eggnog/eggNog-v4p5-2ItemsXML.py $COLLECTION_PATH
    ./sources/eggNog/writeEggNogProjectXml.py $COLLECTION_PATH

    # todo: script to copy data from previous dataset, we don't need to regenerate
    ./sources/promoters/writePromotersProjectXml.py $COLLECTION_PATH

    # todo: script to copy data from previous dataset, we don't need to regenerate
    ./sources/geo/writeGeoProjectXml.py $COLLECTION_PATH

    ./sources/interpro/writeInterProProjectXml.py $COLLECTION_PATH

    ./sources/go/writeGoProjectXml.py $COLLECTION_PATH

    ./sources/goa/writeGoaProjectXml.py $COLLECTION_PATH

    # TODO: Write script to download and unpack relevant biogrid files
    # At the moment, need to go to https://thebiogrid.org/download.php and extract
    # the Bacillus_subtilis_168 and Escherichia_coli_K12_MG1655 psi25 ones manually
    ./sources/biogrid/writeBiogridProjectXml.py $COLLECTION_PATH

    ./sources/reactome/writeReactomeProjectXml.py $COLLECTION_PATH

    ./sources/orthodb/writeOrthoDbProjectXml.py $COLLECTION_PATH $ORTHDB_DATA_PATH

    # todo: script to copy data from previous dataset, we don't need to regenerate
    ./sources/path2model/writePath2ModelProjectXml.py $COLLECTION_PATH

    ./sources/pubmed/writePubMedProjectXml.py $COLLECTION_PATH $PUBMED_DATA_PATH

    ./sources/entrez/writeEntrezOrganismProjectXml.py $COLLECTION_PATH

    ./sources/infra/adoptDataset.py $COLLECTION_PATH $MINE_PATH