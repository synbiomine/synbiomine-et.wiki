    DATASET_PATH=/where/you/want/to/build/the/new/dataset
    ECOCYC_DATA_PATH=/separately/obtained/ecocyc/data

    ./infra/createDataset.py etc/project.xml.template etc/genomic_model.xml \ 
        $DATASET_PATH
    ./infra/selectGenomes.pl -p etc/pre_selected_genomes.txt $DATASET_PATH

    # TODO: Put proteome2taxid somewhere other than goa/ 
    # to stop InterMine trying to load it as a go annotation file
    ./infra/fetchSynbioData.pl $DATASET_PATH
    ./infra/writeSynbioMineProjectXml.pl $DATASET_PATH

    # ecocyc_pathways_flat_files_2itemsXML.py needs files pathways.dat and pathways.col 
    # from Ecocyc for E coli K-12 MG1655. Unfortunately, these are only available 
    # under a license, though the data itself redistributable.  Therefore, you need to
    # first obtain these and put them at $ECOCYC_DATA_PATH
    ./sources/ecocyc/fetchEcocycData.py $ECOCYC_DATA_PATH $DATASET_PATH
    ./sources/ecocyc/ecocyc_pathways_flat_files_2itemsXML.py $DATASET_PATH
    ./sources/ecocyc/writeEcocycProjectXml.py $DATASET_PATH

    ./sources/uniprot/writeUniprotProjectXml.py $DATASET_PATH

    ./sources/eggnog/fetchEggNogData-v4p5.py $DATASET_PATH
    ./sources/eggnog/eggNog-v4p5-2ItemsXML.py $DATASET_PATH
    ./sources/eggNog/writeEggNogProjectXml.py $DATASET_PATH

    # todo: script to copy data from previous dataset, we don't need to regenerate
    ./sources/promoters/writePromotersProjectXml.py $DATASET_PATH

    # todo: script to copy data from previous dataset, we don't need to regenerate
    ./sources/geo/writeGeoProjectXml.py $DATASET_PATH

    ./sources/interpro/writeInterProProjectXml.py $DATASET_PATH

    ./sources/go/writeGoProjectXml.py $DATASET_PATH

    ./sources/goa/writeGoaProjectXml.py $DATASET_PATH

    # TODO: Write script to download and unpack relevant biogrid files
    ./sources/biogrid/writeBiogridProjectXml.py $DATASET_PATH

    ./sources/reactome/writeReactomeProjectXml.py $DATASET_PATH

    ./sources/orthodb/writeOrthoDbProjectXml.py $DATASET_PATH $ORTHDB_DATA_PATH

    # todo: script to copy data from previous dataset, we don't need to regenerate
    ./sources/path2model/writePath2ModelProjectXml.py $DATASET_PATH

    ./sources/pubmed/writePubMedProjectXml.py $DATASET_PATH $PUBMED_DATA_PATH

    ./sources/entrez/writeEntrezOrganismProjectXml.py $DATASET_PATH

    ./sources/infra/adoptDataset.py $DATASET_PATH $MINE_PATH