    COLLECTION_PATH=/where/you/want/to/build/the/new/dataset/collection
    ECOCYC_DATA_PATH=/separately/obtained/ecocyc/data

    ./infra/createCollection.py etc/project.xml.template etc/genomic_model.xml \ 
        $COLLECTION_PATH
    ./infra/selectGenomes.pl -p etc/pre_selected_genomes.txt $COLLECTION_PATH

    # TODO: Put proteome2taxid somewhere other than goa/ 
    # to stop InterMine trying to load it as a go annotation file
    ./infra/fetchSynbioData.pl $COLLECTION_PATH

    ./sources/go/fetchGoData.py $COLLECTION_PATH

    # ecocyc_pathways_flat_files_2itemsXML.py needs files pathways.dat and pathways.col 
    # from Ecocyc for E coli K-12 MG1655. Unfortunately, these are only available 
    # under a license, though the data itself redistributable.  Therefore, you need to
    # first obtain these and put them at $ECOCYC_DATA_PATH
    ./sources/ecocyc/fetchEcocycData.py $ECOCYC_DATA_PATH $COLLECTION_PATH
    ./sources/ecocyc/ecocyc_pathways_flat_files_2itemsXML.py $COLLECTION_PATH

    ./sources/uniprot/fetchUniprotData.py $COLLECTION_PATH

    ./sources/eggnog/fetchEggNogData-v4p5.py $COLLECTION_PATH
    ./sources/eggnog/eggNog-v4p5-2ItemsXML.py $COLLECTION_PATH

    # TODO: script to copy data from previous dataset for promoters, we don't need to regenerate

    # TODO: script to copy data from previous dataset for geo, we don't need to regenerate

    # TODO: Write script to download and unpack relevant biogrid files
    # At the moment, need to go to https://thebiogrid.org/download.php and extract
    # the Bacillus_subtilis_168 and Escherichia_coli_K12_MG1655 psi25 ones manually

    # TODO: script to copy data from previous dataset for path2model, we don't need to regenerate

    ./infra/createProjectXml.py $COLLECTION_PATH

    ./infra/adoptCollection.py $COLLECTION_PATH $MINE_PATH