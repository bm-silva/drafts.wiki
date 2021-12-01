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

***

* `http://bioinfo.icb.ufmg.br/trevis/databases/organisms_data.csv` - Get all information about the reads experiments;
* `http://bioinfo.icb.ufmg.br/trevis/databases/trinity_report.csv` - Get all trinity report data.

***

These two URLs are the only ones that will return a plain text in a `.csv` format.

# ID Mapping

To perform a search in our customized Uniprot ID Mapping, you must provide two parameters: `stringType` and `stringID`:

* uniprotKBAC - if you are using a UniprotKB-AC ID at `stringID` parameter;
* uniprotKBID - using UniprotKB-ID;
* geneID - using NCBI's Gene ID;
* symbol - using a Gane Name/Symbol;
* refSeq - using NCBI's RefSeq ID;
* ncbiTaxon - using NCBItaxon ID;

Then, you need to use the following URL, changing the `stringType` and `stringID` parameters:

***

* `http://bioinfo.icb.ufmg.br/trevis/api/fetchuniprotID/<stringType>/<stringID>`

***

# Database IDs

To perform a search using the API, you need to provide the database ID to indicate the specie an the number of reads used in the transcriptome assembly.
All database ID's follow the pattern: `organism + number of million of reads` (e.g. aaegypti5, for _Aedes aegypti_ with 5 million reads used)

| Specie |  5 Mi Database ID  |  12 Mi Database ID  |  25 Mi Database ID  |  50 Mi Database ID  |  75 Mi Database ID  |  100 Mi Database ID  |   All Reads Database ID  |
| ------------------- | ------------------- | ------------------- | ------------------- | ------------------- | ------------------- | ------------------- | ------------------- |
| _Aedes aegypti_ |`aaegypti5` | `aaegypti12` | `aaegypti25` | `aaegypti50` | `aaegypti75` | `aaegypti100` | `aaegypticomplete` |
| _Apis mellifera_ |`amellifera5` | `amellifera12` | `amellifera25` | `amellifera50` | `amellifera75` | `amellifera100` | `amelliferacomplete` |
| _Arabidopsis thaliana_ |`athaliana5` | `athaliana12` | `athaliana25` | `athaliana50` | `athaliana75` | `athaliana100` | `athalianacomplete` |
| _Chlamydomonas reinhardtii_ |`creinhardtii5` | `creinhardtii12` | `creinhardtii25` | `creinhardtii50` | `creinhardtii75` | `creinhardtii100` | `creinhardtiicomplete` |
| _Chlorella variabilis_ |`cvariabilis5` | `cvariabilis12` | `cvariabilis25` | `cvariabilis50` | `cvariabilis75` | `cvariabilis100` | `cvariabiliscomplete` |
| _Drosophila melanogaster_ |`dmelanogaster5` | `dmelanogaster12` | `dmelanogaster25` | `dmelanogaster50` | `dmelanogaster75` | `dmelanogaster100` | `dmelanogastercomplete` |
| _Glycine max_ |`gmax5` | `gmax12` | `gmax25` | `gmax50` | `gmax75` | `gmax100` | `gmaxcomplete` |
| _Ixodes scapularis_ |`iscapularis5` | `iscapularis12` | `iscapularis25` | `iscapularis50` | `iscapularis75` | `iscapularis100` | `iscapulariscomplete` |
| _Labeo rohita_ |`lrohita5` | `lrohita12` | `lrohita25` | `lrohita50` | `lrohita75` | `lrohita100` | `lrohitacomplete` |
| _Leishmania major_ |`lmajor5` | `lmajor12` | `lmajor25` | `lmajor50` | `lmajor75` | `lmajor100` | `lmajorcomplete` |
| _Oreochromis niloticus_ |`oniloticus5` | `oniloticus12` | `oniloticus25` | `oniloticus50` | `oniloticus75` | `oniloticus100` | `oniloticuscomplete` |
| _Oryza sativa_ |`osativa5` | `osativa12` | `osativa25` | `osativa50` | `osativa75` | `osativa100` | `osativacomplete` |
| _Pleurotus ostreatus_ |`postreatus5` | `postreatus12` | `postreatus25` | `postreatus50` | `postreatus75` | `postreatus100` | `postreatuscomplete` |
| _Porphyra umbilicalis_ |`pumbilicalis5` | `pumbilicalis12` | `pumbilicalis25` | `pumbilicalis50` | `pumbilicalis75` | `pumbilicalis100` | `pumbilicaliscomplete` |
| _Saccharomyces cerevisiae_ |`scerevisiae5` | `scerevisiae12` | `scerevisiae25` | `scerevisiae50` | `scerevisiae75` | `scerevisiae100` | `scerevisiaecomplete` |
| _Schistosoma mansoni_ |`smansoni5` | `smansoni12` | `smansoni25` | `smansoni50` | `smansoni75` | `smansoni100` | `smansonicomplete` |
| _Schizosaccharomyces pombe_ |`spombe5` | `spombe12` | `spombe25` | `spombe50` | `spombe75` | `spombe100` | `spombecomplete` |
| _Trypanosoma cruzi CL Brener_ |`tcruzi5` | `tcruzi12` | `tcruzi25` | `tcruzi50` | `tcruzi75` | `tcruzi100` | `tcruzicomplete` |
| _Xenopus tropicalis_ |`xtropicalis5` | `xtropicalis12` | `xtropicalis25` | `xtropicalis50` | `xtropicalis75` | `xtropicalis100` | `xtropicaliscomplete` |
| _Zea mays_ |`zmays5` | `zmays12` | `zmays25` | `zmays50` | `zmays75` | `zmays100` | `zmayscomplete` |

# Transcript Annotation

To fetch transcript annotation you need to provide the Database ID (`database_id`) of your organism of choice and what you want to search (`text`). With that, just use the following URL:

***

* `http://bioinfo.icb.ufmg.br/trevis/api/<database_id>/getannotations/<text>`

***

For each result, the returned JSON has 3 columns:

* 0: Gene ID;
* 1: Transcript ID;
* 2: Annotation;

# Blast Data

For the Blast Data, we have 4 URL (change the `<text>` parameter to a proper term):

***

* `/api/<database_id>/getBlastResults_specie/<text>` - To fetch Blast results from the organism's proteome and using the Trinity ID;
* `/api/<database_id>/getBlastResults_specie/<text>/accessionID` - To fetch Blast results from the organism's proteome and usign the UniprotKB-ID;
* `/api/<database_id>/getBlastResults_cp/<text>` - To fetch Blast results from the complete proteome and using the Trinity ID;
* `/api/<database_id>/getBlastResults_cp/<text>/accessionID` - To fetch Blast results from the complete proteome and using the UniprotKB-ID;

***

For each result, the returned JSON has 12 columns:

* 0: Trinity ID;
* 1: UniprotKB-ID;
* 2: Query Start;
* 3: Query End;
* 4: Query Coverage;
* 5: Hit Start;
* 6: Hit End;
* 7: Hit Coverage;
* 8: Percent Identity;
* 9: e-value;
* 10: BitScore;
* 11: Database Source (Complete Proteomes or Organism Proteome);

# HMMER and Pfam

For the HMMER and Pfam data, we have 2 URL (change the `<text>` parameter to a proper term):

***

* `http://bioinfo.icb.ufmg.br/trevis/api/<database_id>/getHMMPfamresults/<text>` - To fetch using Trinity ID;
* `http://bioinfo.icb.ufmg.br/trevis/api/<database_id>/getHMMPfamresults/pfamAC/<text>` - To fetch using Pfam Accession

***

For each result, the returned JSON has 8 columns:

* 0: Trinity ID;
* 1: Query Start;
* 2: Query End;
* 3: PFAM Start Align;
* 4: PFAM End Align;
* 5: PFAM Accession;
* 6: PFAM Domain Name;
* 7: PFAM Domain Description;
* 8: Domain Evalue;

# Multi Sample Expression HeatMap

To fetch expression data to build your own graph/table, we have 3 URL to perform the searches:

***

* `http://bioinfo.icb.ufmg.br/trevis/api/<database_id>/database/<minFC>/<maxFDR>/<featureType>` - To get all expression data;

* `http://bioinfo.icb.ufmg.br/trevis/api/<database_id>/database/<minFC>/<maxFDR>/<featureType>/mostExpressed` - To get all expression data of most expressed genes/transcripts;

* `http://bioinfo.icb.ufmg.br/trevis/api/<database_id>/database/info/experiments` - To get information related to the samples and replicates of the chosen database;

***

Change the `<minFC>` and `<maxFDR>` parameters to filter results with a minimum Fold Change and a FDR cutoff respectively. The `<featureType>` (**G** or **T**) allows you to search for **Genes (G)** or **Transcripts (T)**.

For the expression data, each result return a JSON with 3 columns:

* 0: Trinity ID;
* 1: Replicate Name;
* 2: FPKM value.

The experiment information URL return a JSON with 4 columns:

* 0: Replicate ID;
* 1: Replicate Name;
* 2: Sample ID;
* 3: Sample Name.

# Cross-Sample DE Data

For the Cross-Sample differencial expression data, you can retrieve information about the pair of samples available with the following URL:

***

* `http://bioinfo.icb.ufmg.br/trevis/api/<database_id>/database/info/samples` - This URL is also used to create the table present in the web page;

***

This will return a JSON with 2 columns:

* 0: Sample A Name;
* 1: Sample B Name.

Next, we have 3 URL to gather the FPKM values related to the genes/transcripts in each pair of samples:

***

* `http://bioinfo.icb.ufmg.br/trevis/api/<database_id>/database/crosssample/<sampleA>/<sampleB>/<featureType>/MAnV` - To get data for the MA and volcano graphs;

***

This will return a JSON with 8 columns:

* 0: Sample ID A;
* 1: Sample ID B;
* 2: Trinity ID;
* 3: Feature type (G or T);
* 4: Log AVG Expression;
* 5: Log Fold Change;
* 6: FDR value;
* 7: Transcript Annotation.

***

* `http://bioinfo.icb.ufmg.br/trevis/api/<database_id>/database/crosssample/<sampleA>/<sampleB>/<featureType>/<minFC>/<maxFDR>` - To get the heatmap parameters;

* `http://bioinfo.icb.ufmg.br/trevis/api/<database_id>/database/crosssample/<sampleA>/<sampleB>/<featureType>/<minFC>/<maxFDR>/mostExpressed` - To get the heatmap parameters of the most expressed genes/transcripts

***

This two expression URL will return a JSON with 3 columns:

* 0: Trinity ID;
* 1: Replicate Name;
* 2: FPKM value.

Remember to change the `<sampleA>` and `<sampleB>` parameters with a valid available pair. The `<minFC>`, `<maxFDR>` and `<featureType>` parameters work similar as in the previous topic.

# Cross-Samples Clusters

Similar to the  Cross-Sample DE Data topic, we have a URL to get the available clusters and a URL to get expression levels:

***

* `http://bioinfo.icb.ufmg.br/trevis/api/<database_id>/database/crosssample/clusters/info` - Also used to create the table in the web interface to get all available clusters IDs and Numbers;

***

This will return a JSON with 4 columns:

* 0: Cluster ID;
* 1: Cluster Number;
* 2: Analysis Group Name.
* 3: Analysis Name (isoforms_clusters or genes_clusters).

***

* `http://bioinfo.icb.ufmg.br/trevis/api/<database_id>/database/crosssample/clusters/<clusterID>/<clusterNumber>` - To get Trinity IDs and their FPKM values in the indicated cluster;

***

This will return a JSON with 3 columns:

* 0: Trinity ID;
* 1: Sample Name;
* 2: FPKM value.

Remember to set an available `<clusterID>` and `<clusterNumber>` parameters!

# Run Diamond

To run a Diamond BlastP/BlastX with an our API its easy, just change de `<database_id>`, to you desired organism, and change use your query at the `<query>` parameter:

***

* `http://bioinfo.icb.ufmg.br/trevis/<database_id>/blastp/<query>` - For BlastP
* `http://bioinfo.icb.ufmg.br/trevis/<database_id>/blastx/<query>` - For BlastX

***

This will return the following JSON:

* **qseqid**: Trinity ID;
* **qlen**: Trinity ID lenght;
* **sseqid**: UniprotKB-AC ID;
* **slen**: UniprotKB-AC ID lenght;
* **qstart**: Trinity ID Start Alignment; 
* **qend**: Trinity ID End Alignment;
* **sstart**: UniprotKB-AC Start Alignment;
* **send**: UniprotKB-AC End Alignment;
* **pident**: Identity Percentage;
* **qcovhsp**: Query Coverage;
* **scovhsp**: Protein Coverage;
* **evalue**: e-value;
* **bitscore**: BitScore.

# Annotation all species

To use the API to search a eggNOG ID or a UniprotKB-AC in all species annotation, you can use the following URL:

***

* `http://bioinfo.icb.ufmg.br/trevis/api/annotation_eggnog/<stringtype>/<text>`

***

Change the `<stringtype>` to **uniprot**, if you are using a **UniprotKB-AC**, and change to **eggNOG** if you are using a **KOG ID**. Your query goes to the `<text>` parameter. The JSON returned will look like:

* 0: Trinity ID;
* 1: UniprotKB-AC;
* 2: Identity Percentage;
* 3: UniprotKB-AC Coverage;
* 4: Counts;
* 5: TPM value;
* 6: Organism;
* 7: N. of Reads (Mi);
* 8: eggNOG ID;
* 9: BitScore.

# Feature Report

To fetch data about a specific Trinity ID, we have the following URL:

***

* `http://bioinfo.icb.ufmg.br/trevis/api/<database_id>/database/featurereport/expression/<TrinityID>` - To get DE data

***

JSON columns:

* 0: Trinity ID;
* 1: Replicate Name;
* 2: FPKM value.


***

* `http://bioinfo.icb.ufmg.br/trevis/api/<database_id>/database/featurereport/expression/<featureType>/<TrinityID>` - To get DE data of the Trinity ID. Only for G or T (isoforms) at `<featureType>`

***

JSON columns:

* 0: Trinity ID;
* 1: Replicate Name;
* 2: FPKM value.

***

* `http://bioinfo.icb.ufmg.br/trevis/api/<database_id>/database/featurereport/ORFS/graph/<TrinityID>` - To get ORF information. `<TrinityID>` must be a Isoform.

***

JSON columns:

* 0: ORF ID;
* 1: Transcript ID;
* 2: Lenght;
* 3: Strand, `+` or `-`;
* 4: Lend;
* 5: Rend;
* 6: Amino acid sequence.

***

* `http://bioinfo.icb.ufmg.br/trevis/api/<database_id>/database/featurereport/data/<TrinityID>` - To get annotation and sequence information. `<TrinityID>` must be a Isoform.

***

JSON columns:

* 0: Gene ID;
* 1: Transcript ID;
* 2: Annotation;
* 3: Nucleotide Sequence.