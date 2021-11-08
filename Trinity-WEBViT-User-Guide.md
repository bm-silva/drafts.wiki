# Introduction

Besides many organisms have had their genomes completely sequenced, biologists frequently go to the field for collecting specimens and would benefit of a gene discovery approach. It would be nice if they could glance the amount of proteins that could be revealed form 50% up to 100% of their lengths, and the corresponding expression level in Transcripts per Million of the discovered genes. Therefore, we set out to determine these parameters with a panel of organisms which would inspire the investigation of similar ones. We are making about 20 organisms available, in an increasing number of reads used for transcriptome assembly (5, 12, 25, 50, 75, 100 million) and using 100 Mi + reads:

***

* Two **trypanosomatids**: *Leishmania major*, *Trypanosoma cruzi CL Brener*;
* A **basidiomycete**: *Pleurotus ostreatus*;
* A **budding yeast**, *Saccharomyces cerevisiae*, and a **fission yeast**, *Schizosaccharomyces pombe*;
* Two **green algae**, *Chlamydomonas reinhardtii* and *Chlorella variabilis*, and a **red alga**, *Porphyra umbilicalis*;
* Five **invertebrates**: *Aedes aegypti*, *Apis mellifera*, *Drosophila melanogaster*, *Ixodes scapularis* and *Schistosoma mansoni*;
* Four **plants** being two **dicots**, *Arabidopsis thaliana* and *Glycine max*, and two **monocots**, *Oryza sativa* and *Zea mays*;
* Two **fishes**: *Labeo rohita* and *Oreochromis niloticus*;
* A **frog**: *Xenopus tropicalis*.

***

All tables used on our tool are fully interactive. You can use the `Search` field to filter the data you want. Also, you can choose how much data will be shown and sort the data by values within columns.
This tool allows finding data related to the assembly of all available transcriptomes and their genes/transcripts expression levels. In the left corner of your browser window you can find the menu with the functions present in this results visualization platform.

***

<p align="center">
  <img src="https://user-images.githubusercontent.com/78855630/140800641-35cae58d-7cd6-4c71-a1c2-dcf5860b0986.png" alt="Image1"/>
</p>

***

# Index

On this first page, it is possible to find the data related to the experiments that originated the reads of each organisms and the assembly data using the Trinity script `TrinityStats.pl`.
The first table is related to experimental data. It contains the columns: Organism, Sequencer, Strategy, Source, Selection, Layout, Size (bp), Total Reads, Uniprot Proteins, Sample Type, Bioproject Accession. By clicking on the data in the Bioproject Accession column, you are redirected to each project's page on the NCBI platform to get more details about the experiments.

***

<p align="center">
  <img src="https://user-images.githubusercontent.com/78855630/140801880-e9dd6091-53c1-4642-9cf0-d856b1822997.png" alt="Image2"/>
</p>

***

The second table is related to the data of each assembly performed in this work and has columns such as the percentage of GC, Contigs N50 and the number of bases assembled.
This way you can assess the quality of the assembled transcriptomes.

***

<p align="center">
  <img src="https://user-images.githubusercontent.com/78855630/140802012-d44e9174-1e02-4847-b272-7c69ac47e383.png" alt="Image3"/>
</p>

***

# ID Mapping

The first function is our customized ID Mapping. It is based on the data present in the [ID Mapping table](https://ftp.uniprot.org/pub/databases/uniprot/current_release/knowledgebase/idmapping/README) provided by Uniprot merged with [NCBI's Gene Info](https://ftp.ncbi.nih.gov/gene/DATA/README) data 

This tool uses the text present in the `Type text to search` region to perform the search in the database. The table has the columns: UniprotKB-AC, UniprotKB-ID, Gene ID, Symbol, RefSeq, Ncbi Taxon and Description. You can search for all these terms by clicking on `String Type`, except for the search for `description`.

***
<p align="center">
  <img src="https://user-images.githubusercontent.com/78855630/140803196-6d7ab69b-de6c-4631-b4d0-fa028c937669.png" alt="Image4"/>
</p>
<p align="center">
  <img src="https://user-images.githubusercontent.com/78855630/140803206-2d050e1a-f926-4f6d-83c8-6be1c6a0a6df.png" alt="Image5"/>
</p>

***

In Blue, it is the data that can be clicked and redirected to specific websites to acquire more information:
* UniprotKB-AC column data is redirected to uniprot.org/uniprot/`uniprotid`;
* Gene ID and Symbol column data is redirected to ncbi.nlm.nih.gov/gene/?term=`geneid/symbol`;
* RefSeq column data redirects to ncbi.nlm.nih.gov/protein/`refseq`;
* The data from the Ncbi Taxon column is redirected to ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=`ncbitaxon`.
