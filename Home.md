# OpenCRAVAT

OpenCRAVAT is a python package that performs genomic variant interpretation including variant impact, annotation, and scoring.  OpenCRAVAT is similar to the original web-based [CRAVAT](http://cravat.us) but it can be installed locally and is easy to integrate into bioinformatics pipelines.  Also, OpenCRAVAT has a modular architecture with a wide variety of analysis modules that can be selected and installed based on the needs of a given study.  The modules are made available via the CRAVAT Store and are developed both by the CRAVAT team and the broader variant analysis community.  OpenCRAVAT is a product of the [Karchin Lab](http://karchinlab.org/) at [Johns Hopkins University](https://www.jhu.edu/) in collaboration with [In Silico Solutions](http://insilico.us.com) with funding provided by the National Cancer Institute's [ITCR](https://itcr.cancer.gov/) program.  

## Overview

![CRAVAT_Overview](figures/OpenCRAVAT_Overview.png)

OpenCRAVAT is a modular python package that is available in the pip [PyPI repository](https://pypi.org/project/open-cravat/).  It takes a file of genomic variants as input. The most common input format is a VCF file but other formats are supported. The OpenCRAVAT package includes 3 programs: 
* **cravat** runs variant analysis
* **cravat_admin** configures cravat including getting modules from the CRAVAT Store
* **cravat_view** is used to interactively visualize, sort, filter, and explore cravat results

The type of analysis performed by cravat is dependent on which annotators have been installed.  The CRAVAT Store contains all of the available annotators and can be browsed with the cravat_admin tool.  In the near future, we will have a graphical CRAVAT Store in cravat_view program.  Some annotators include large reference databases so they take time to install and use considerable disk space.  OpenCRAVAT provides several output formats including text reports, Excel spreadsheets, and a SQLite database of results used by cravat_view.

## OpenCRAVAT Processing

![CRAVAT_Components](figures/OpenCRAVAT_Components.png)

When the cravat program is run, it will execute a series of modules required for variant analysis.  First, the appropriate converter will be run to parse the input variant file.  Next, a mapper module will determine the transcripts and associated genes affected by each variant including protein impact.  Then cravat runs all of the requested/installed annotation modules and after all annotation is complete, an aggregator program collects and collates the results into a SQLite database.  Finally, reporter modules are run to produce the requested format of results.

## Available Annotators

As of 4/19/2019, openCRAVAT has the following annotators available, with more on the way.

- _Gene-level annotators:_ BioGRID, Cancer Gene Census, Cancer Gene Landscape, CIViC Gene, COSMIC Gene, Essential Genes, ExAC Gene and CNV, gnomAD, GRASP, GTEx, HGVS Format, InterPro, LINSIGHT, MuPIT, gnomAD Gene, Gene Ontology, HGDP, IntAct, LoFtool, MuPIT, NCBI Gene, NDEx, P(rec), p(HI), PubMed, RVIS, TARGET, UniProt, VEST
- _Variant-level annotators:_ ABraOM, BRCA1 Multiplex Assay, CHASMplus, CIViC, ClinVar, COSMIC, dbSNP, denovo-DB, ESP6500, FATHMM, Flanking Sequence, GERP++, GHIS, Mutation Assessor, MutPred, ncRNA, Phast Cons, PhD-SNPg, PhyloP, Promoter IR, Pseudogene, Repeat Sequences, REVEL, SiPhy, 1000 Genomes, 1000 Genomes-Ad Mixed American, 1000 Genomes-African, 1000 Genomes-East Asian, 1000 Genomes-European, 1000 Genomes-South Asian, UK10k Cohorts, VEST, VISTA Enhancer Browser



## System Capabilities

In most cases, OpenCRAVAT can process approximately **1 million variants per hour**. This estimate assumes that 2/3 of the input variants are in coding regions, approximately ten annotation modules, and the system is running on an at least 4 year old laptop with a solid state drive. Runtimes depend heavily on disk speed. A mechanical hard drive will perform about 1/3 to 1/4 as well as an SSD. Most modern processors are equivalent since the disk will bottleneck annotation speed before the processor. However, processors with fewer than four cores may see reduced runtimes. Memory size is not typically a limitation.

Submitting multiple input files is supported by OpenCRAVAT. The system will automatically merge and deduplicate your input files, and will only process each unique variant once. As a result, expected runtime for multiple input files depends on the uniqueness of the variants in each file. Runtimes will be the same as if each unique variant was submitted in a single file. OpenCRAVAT can process arbitrarily large numbers of input files. However, it may be hard to navigate the web viewer when more than 10 input files are used.
  
## OpenCRAVAT Documentation Pages
* [Quickstart Introduction](./quickstart)
* [Installation Instructions](./1.-Installation-Instructions)
* [Web Interface](./5-Web-Interface.md)
* [Running cravat](./2.-Running-cravat)
* [Results](./3.-Results)

## Method Developers 

For variant interpretation methods developers, the following pages describe how to package your method as an OpenCRAVAT annotation module and how to publish it to make it available to all OpenCRAVAT users.

* [Tutorial: Writing an Annotator](./4.-Developer-Tutorial-(Annotators))
* [Annotator Reference](./Annotator-Reference)
* [File Formats](./File-Formats)
* [Publishing an Annotator](./Publishing-an-Annotator)

## How to cite

Masica, D. L., Douville, C., Tokheim, C., Bhattacharya, R., Kim, R., Moad, K., ... & Karchin, R. (2017). CRAVAT 4: cancer-related analysis of variants toolkit. Cancer research, 77(21), e35-e38.