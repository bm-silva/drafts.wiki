# Introduction

Besides many organisms have had their genomes completely sequenced, biologists frequently go to the field for collecting specimens and would benefit of a gene discovery approach. It would be nice if they could glance the amount of proteins that could be revealed from 50% up to 100% of their lengths, and the corresponding expression level in Transcripts per Million of the discovered genes. Therefore, we set out to determine these parameters with a panel of organisms which would inspire the investigation of similar ones. We are making about 20 organisms available, in an increasing number of reads used for transcriptome assembly (5, 12, 25, 50, 75, 100 million) and using 100 Mi + reads:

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

***

# Transcript Annotation

On the `transcripts annotations` page you can search for identifiers that will help you find a specific protein or enzyme in the annotation of transcripts/genes assembled by Trinity. This data is extracted from the BlastX and BlastP results and then paired with the data contained in our custom ID Mapping table. Alignment was performed in 2 different databases:
* Complete Proteomes, from Uniprot;
* Proteome of the organism.

It is possible to search by the following terms: `Transcript ID`, `UniprotKB-AC`, `UniprotKB-ID`, `Gene ID`, `Gene Symbol`, `RefSeq`, `NCBITaxon `and by words contained in the `description `of each identifier. The time to fill the table depends on the number of reads used in each assembly and the amount of results contained in the database. For example, a search for a generic term, which will return a large number of rows, takes longer than a more specific term, and a search in a larger transcriptome will also take longer than a smaller transcriptome. Be aware of your browser's memory usage, a search that returns a large amount of data can crash your browser! Remember: it is possible to use the `Search`field, inside the table, to filter the data.

***

<p align="center">
  <img src="https://user-images.githubusercontent.com/78855630/140804566-f1bfae4c-3142-409a-874c-1f7b571bb5b3.png" alt="Image6"/>
</p>
<p align="center">
  <img src="https://user-images.githubusercontent.com/78855630/140804560-01b3dfc6-7a45-4b48-99f0-5783769c34d5.png" alt="Image5"/>
</p>

***

In blue, you can use your cursor to click the Gene ID text and go to the Feature Report page of that particular gene, described further in this user guide. Pointing your cursor over the Annotation text area will pop up a message with the complete information in that field:

***

<p align="center">
  <img src="https://user-images.githubusercontent.com/78855630/140942088-4c461fa1-c7e0-4dbe-b40d-b48e2db9b716.png" alt="Image10"/>
</p>

***

# BLAST Data

In this page you can retrieve all BlastX and BlastP data of the transcripts. Here we can find all genes and isoforms assembled by Trinity. All ORFs were calculated using the TransDecoder software. This page allows search into the database using Trinity ID and UniprotKB-ID. Two tables will be created, one for the BLAST results into Complete Proteomes and one for the Specie Proteome. Trinity ID's ending with `.p#` are the predicted ORFs from the TransDecoder output and corresponds to the BlastP annotation. Same as in the Transcript Annotation table, you can click the Trinity ID and go to the Feature Report Page of that particular gene.

***

<p align="center">
  <img src="https://user-images.githubusercontent.com/78855630/140942097-019c8c89-e6c1-4c39-9df4-e781c9b7cbd7.png" alt="Image8"/>
</p>
<p align="center">
  <img src="https://user-images.githubusercontent.com/78855630/140942095-0f09c610-ca12-40cf-8258-dd5cc137f948.png" alt="Image9"/>
</p>

***

# HMMER and PFAM results

Here you can retrieve the data related to the `hmmsearch` function present in the [HMMER](http://eddylab.org/software/hmmer/Userguide.pdf) software package. You can use the Trinity ID and Pfam Accession in the search field to gather the results. The table has columns indicating the Pfam alignment, accession, name and description. Clicking in the Query ID data, in blue, will open the Feature Report page and, clinking in the Pfam Accession data, will open the Pfam website of that selected accession: pfam.xfam.org/search/keyword?query=`pfamaccession`.

***

<p align="center">
  <img src="https://user-images.githubusercontent.com/78855630/140944589-6b755923-355a-4af7-9f3a-ab5e88c7c5be.png" alt="Image11"/>
</p>

***

# Multi-Sample HeatMap

The Trinity RNAseq assemble pipeline uses a `.txt` file to separate the reads files in **samples** and **replicates**. All organisms in this work had their files described in this format. So, we have a page for multi-sample and cross-sample expression results. In the multi-sample page, all **samples** and **replicates** will be shown and, in the cross-sample pages, only the **replicates** of the selected samples will be considered.
To plot the heatmap graph, first it is necessary to determine its parameters. The graph is fully interactive and you can change de parameters and plot a new graph over the existing one:

* First, select the Specie and the Number of Reads used in the assembly;
* In the Feature Type dropdown you can select the Genes or Transcripts to be shown;
* Set the minimum fold change value to be considered;
* Set the FDR value cutoff;
* Set how many genes/transcripts will be shown in the x-axis of the graph;
* Check the `Restrict to top most expressed` box if you want only the Trinity IDs with the highest FPKM values.

***

<p align="center">
  <img src="https://user-images.githubusercontent.com/78855630/140949208-b9e41912-9014-414a-bd58-b73acbe7d0f4.png" alt="Image12"/>
</p>

***

The values in the graph were calculated using `logFPKM + 1`. You can click anywhere in x-axis and inside the graph to open the Feature Report page the selected Trinity ID. This CanvasXpress graphs allows you to perform some actions:

* Save the graph as `.png` file;
* Move the Canvas anywhere inside you web browser page;
* Get all data used to plot the graph in table form and further save the data, color the rows cells and transpose the data;
* Open a `Explore Data` window to be able to filter the variables;
* Open a Configure window to perform any kind of modification: change format, layout, properties, orientations and even change the graph types.

***

<p align="center">
  <img src="https://user-images.githubusercontent.com/78855630/140952875-f2137f32-0788-4d91-9904-a219e57479f8.png" alt="Image13"/>
</p>

***

# Cross-Sample Differential Expression Data

In Cross-Sample expression data pages we have first select the specie and the number of reads to start the analysis. After selecting the organism, a table will be created containing all cross-samples data available. Then, you need to select a pairwise match, exactly as present in the table (Sample A vs Sample B). In the end, you have set the heatmap parameters same as in Multi-Sample page.

***

<p align="center">
  <img src="https://user-images.githubusercontent.com/78855630/140966411-adb47b20-20c5-46ef-8694-615735bd5add.png" alt="Image14"/>
</p>

***

* A Volcano and a MA graph will be plotted. Their titles will have 2 information: (1) number of variables present in the graph and (2) how many are significant (FDR < 0.05);
* A heatmap graph will also be plotted with only the replicates present in the samples selected;
* All graphs works similar as present in previous topics.

# Cross-Sample Differential Expression Clusters

Similar to Cross-Sample Differential Expression Data page, first we need to select the database, with the specie and number of reads. By clicking in `Run!`, a table will be created will all clusters generated by 2 Trinity's scripts:

* `define_clusters_by_cutting_tree.pl`, with `--Ptree 60` as parameter;
* `analyze_diff_expr.pl`, with `-P 1e-3 -C 2` as parameters.

***

<p align="center">
  <img src="https://user-images.githubusercontent.com/78855630/140968788-708f6e65-95bc-4905-b456-be0410a89cf7.png" alt="Image14"/>
</p>

***

The clusters table created contains some valuable information:

* A `Cluster ID`, normally hitched to the `Analysis Name`, which  here we have **isoforms** and **genes** clusters;
* `Cluster Number`, where we can find different types of UP and DOWN regulated genes/transcripts in each sample;
* The `Group Name` indicates the software which made the differential expression analysis.

To properly generate the graphs, you have to match an existing pairwise group of **Cluster ID** and **Cluster Number**. Then, after `Run!`, a line and a heatmap graph will be plotted. All expression values here are in `logFPKM + 1`. Unfortunately here we can not set our desired parameters for the heatmap graph.

# All Species Annotation

In this page you can follow a desired protein/enzyme in all organisms BlastX results using the UniprotKB-AC ID or a eggNOG ID (KOG category). Here you can find the Trinity ID associated to its UniprotAC-ID, percentage of Identity and Hit Coverage, reads counts and its TPM value. This table facilitates the understanding of how a group of genes, or a particular gene, are expressed in all 20 present organisms.

***

<p align="center">
  <img src="https://user-images.githubusercontent.com/78855630/140973432-5a67e74b-460d-4b25-8713-3418eda17e05.png" alt="Image15"/>
</p>

***

# Feature Report

Last but not least we have the feature report page. By using your cursor to click in any of blue Trinity ID, in any table, you will be opening this page with the `TrinityID to search` text area already filled in. To complete the run you have to provide the Specie and the Number of Reads. After clicking `Go!` will be plotted a heatmap graph of the transcripts and gene associated to the TrinityID written and a transcript and gene line graph will be also drawn. Further below a table will be created containing information about the **ORF ID**, the **Transcript ID**, the **Lenght**, if the **Strand** is `+` or `-`, the **lend** and **rend** and the **amino acid sequence** of that translated ORF. At the end of the page you can retrieve the Transcript Blast individual data, in a form of a graph. In this Blast graph, you can choose how many hits will be displayed (in case if the blast results contains more than 1 target), and different colors mean different reading phases.

***

<p align="center">
  <img src="https://user-images.githubusercontent.com/78855630/140978154-f768bf1e-55b5-4d23-96e3-dbb2e9e52527.png" alt="Image16"/>
</p>

***