# Index

/databases/organisms_data.csv
/databases/trinity_report.csv

# ID Mapping

/api/fetchuniprotID/<stringType>/<stringID>

# Transcript Annotation

/api/<database_id>/getannotations/<textID>

# Blast Data

/api/<database_id>/getBlastResults_specie/<getBlastResults>

/api/<database_id>/getBlastResults_specie/<getBlastResults>/accessionID # using uniprot ID

/api/<database_id>/getBlastResults_cp/<getBlastResults>

/api/<database_id>/getBlastResults_cp/<getBlastResults>/accessionID # using uniprot ID

# HMMER and Pfam

/api/<database_id>/getHMMPfamresults/<getHMMPfamresults> # using tirnity ID

/api/<database_id>/getHMMPfamresults/pfamAC/<getHMMPfamresults> # using Pfam Accession

# Multi Sample expression heatmap

/api/<database_id>/database/<minFC>/<maxFDR>/<featureType> # get expression data

/api/<database_id>/database/<minFC>/<maxFDR>/<featureType>/mostExpressed #  get expression data of most expressed genes/transcripts

/api/<database_id>/database/info/experiments # information related to the samples and replicates

# Cross sample DE data

/api/<database_id>/database/crosssample/<sampleA>/<sampleB>/<featureType>/MAnV # get data for teh MA and volcano graphs

/api/<database_id>/database/info/samples # create table of cross samples available

/api/<database_id>/database/crosssample/<sampleA>/<sampleB>/<featureType>/<minFC>/<maxFDR> # fazer o heatmap do cross samples

/api/<database_id>/database/crosssample/<sampleA>/<sampleB>/<featureType>/<minFC>/<maxFDR>/mostExpressed # fazer o heatmap do cross samples of most expressed genes/transcripts

# Cross samples clusters

/api/<database_id>/database/crosssample/clusters/<clusterID>/<clusterNumber> # get trinity ids and their FPKM values

/api/<database_id>/database/crosssample/clusters/info # criar a tabela para fazer quais clusters estão disponíveis

# Run Diamond

/<database_id>/blastp/<query>

/<database_id>/blastx/<query>

# Annotation all species

/api/annotation_eggnog/<stringtype>/<textid>

# Feature Report

/api/<database_id>/database/featurereport/expression/<featureID> # DE data of a trinity ID

/api/<database_id>/database/featurereport/expression/<featureType>/<featureID> # DE data of a trinity ID only for Genes or Transcripts (isoforms)

/api/<database_id>/database/featurereport/ORFS/graph/<featureID> # get ORF information (must be T only)

/api/<database_id>/database/featurereport/data/<featureID> # get annotation and sequence information (must be T only)