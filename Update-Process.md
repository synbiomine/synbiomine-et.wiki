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
    ./ecocyc/fetchEcocycData.py $ECOCYC_DATA_PATH $DATASET_PATH
    ./ecocyc/ecocyc_pathways_flat_files_2itemsXML.py $DATASET_PATH
    ./ecocyc/writeEcocycProjectXml.py $DATASET_PATH

    ./uniprot/writeUniprotProjectXml.py $DATASET_PATH

    ./eggnog/fetchEggNogData-v4p5.py $DATASET_PATH
    ./eggnog/eggNog-v4p5-2ItemsXML.py $DATASET_PATH
    ./eggNog/writeEggNogProjectXml.py $DATASET_PATH

    # todo: script to copy data from previous dataset, we don't need to regenerate
    ./promoters/writePromotersProjectXml.py $DATASET_PATH

    # todo: script to copy data from previous dataset, we don't need to regenerate
    ./geo/writeGeoProjectXml.py $DATASET_PATH

    ./interpro/writeInterProProjectXml.py $DATASET_PATH

    ./go/writeGoProjectXml.py $DATASET_PATH

    ./goa/writeGoaProjectXml.py $DATASET_PATH

    # TODO: Write script to download and unpack relevant biogrid files
    ./biogrid/writeBiogridProjectXml.py $DATASET_PATH

    ./reactome/writeReactomeProjectXml.py $DATASET_PATH

    ./orthodb/writeOrthoDbProjectXml.py $DATASET_PATH $ORTHDB_DATA_PATH

    # todo: script to copy data from previous dataset, we don't need to regenerate
    ./path2model/writePath2ModelProjectXml.py $DATASET_PATH

    ./pubmed/writePubMedProjectXml.py $DATASET_PATH $PUBMED_DATA_PATH

    ./entrez/writeEntrezOrganismProjectXml.py $DATASET_PATH

    ./infra/adoptDataset.py $DATASET_PATH $MINE_PATH