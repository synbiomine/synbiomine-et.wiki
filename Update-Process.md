    ./infra/createNewDatasetStructure.py etc/project.xml.template $REPO_PATH
    ./infra/selectGenomes.pl -p etc/pre_selected_genomes.txt $DATASET_PATH
    ./infra/fetchSynbioData.pl $DATASET_PATH
    ./infra/writeSynbioMineProjectXML_v2.pl \
      -i ../synbiomine-jc-github/synbiomine2/project.xml $DATASET_PATH