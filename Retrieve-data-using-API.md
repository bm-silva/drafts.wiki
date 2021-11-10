# Index
As written in [Wikipedia](https://en.wikipedia.org/wiki/API):

> An application programming interface (API) is a connection between computers or between computer programs. In contrast to a user interface, which connects a computer to a person, an application programming interface connects computers or pieces of software to each other.

In this tool you can retrieve your data using an API, which is accessed by a web URL returning a JSON text format. 
You can sue your desired programing language to perform the data acquisition, down below we have a Python3 example:

```
from urllib.request import urlopen
import json

# store the URL in url as parameter for urlopen
url = <URLpath>

# store the response of URL
response = urlopen(url)

# storing the JSON response from url in data
data_json = json.loads(response.read())

# print the json response
print(data_json)
```
This code will return a list of all elements used to build the user interface or compose the graphs data. You can use the JavaScript Fetch function as well:

```
fetch(<URLpath>).then(function(response) {
  var contentType = response.headers.get("content-type");
  if(contentType && contentType.indexOf("application/json") !== -1) {
    return response.json().then(function(json) {
      // process your JSON further
    });
  } else {
    console.log("No JSON!");
  }
});
```

To fetch all data used in the index page, you can acesses the following paths:

* `/databases/organisms_data.csv` - Get all information about the reads experiments;
* `/databases/trinity_report.csv` - Get all trinity report data.

These two URLs are the only ones that will return a plain text in a `.csv` format.

# ID Mapping

To perform a search in our customized Uniprot ID Mapping, you must provide two parameters: `stringType` and `stringID`:

* uniprotKBAC - if you are using a UniprotKB-AC ID at `stringID` parameter;
* uniprotKBID - using UniprotKB-ID;
* geneID - using NCBI's Gene ID;
* symbol - using a Gane Name/Symbol;
* refSeq - using NCBI's RefSeq ID;
* ncbiTaxon - using NCBItaxon ID;

Then, you need to use the following URL, change the `stringType` and `stringID` parameters:

* `/api/fetchuniprotID/<stringType>/<stringID>`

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