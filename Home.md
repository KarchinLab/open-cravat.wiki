# Open-CRAVAT

Open-CRAVAT is a python package that performs genomic variant interpretation including variant impact, annotation, and scoring.  Open-CRAVAT is similar to the original web-based [CRAVAT](http://cravat.us) but it can be installed locally and is easy to integrate into bioinformatics pipelines.  Also, Open-CRAVAT has a modular architecture with a wide variety of analysis modules that can be selected and installed based on the needs of a given study.  The modules are made available via the CRAVAT Store and are developed both by the CRAVAT team and the broader variant analysis community.  Open-CRAVAT is a product of the [Karchin Lab](http://karchinlab.org/) at [Johns Hopkins University](https://www.jhu.edu/) in collaboration with [In Silico Solutions](http://insilico.us.com) with funding provided by the National Cancer Institute's [ITCR](https://itcr.cancer.gov/) program.  

## Overview

![CRAVAT_Overview](figures/OpenCRAVAT_Overview.png)

Open-CRAVAT is a modular python package that is available in the pip [PyPI repository](https://pypi.org/project/CRAVAT/).  It takes a file of genomic variants as input. The most common input format is a VCF file but other formats are supported. The Open-CRAVAT package includes 3 programs: 
* **cravat** runs variant analysis
* **cravat_admin** configures cravat including getting modules from the CRAVAT Store
* **cravat_view** is used to interactively visualize, sort, filter, and explore cravat results

The type of analysis performed by cravat is dependent on which annotators have been installed.  The CRAVAT Store contains all of the available annotators and can be browsed with the cravat_admin tool.  In the near future, we will have a graphical CRAVAT Store in cravat_view program.  Some annotators include large reference databases so they take time to install and use considerable disk space.  Open-CRAVAT provides several output formats including text reports, Excel spreadsheets, and a SQLite database of results used by cravat_view.

## Open-CRAVAT Processing

![CRAVAT_Components](figures/OpenCRAVAT_Components.png)

When the cravat program is run, it will execute a series of modules required for variant analysis.  First, the appropriate converter will be run to parse the input variant file.  Next, a mapper module will determine the transcripts and associated genes affected by each variant including protein impact.  Then cravat runs all of the requested/installed annotation modules and after all annotation is complete, an aggregator program collects and collates the results into a SQLite database.  Finally, reporter modules are run to produce the requested format of results.

## Available Annotators

As of 4/19/2019, openCRAVAT has the following annotators available, with more on the way.

- ATAC-seq
- BioGRID
- BRCA1 Multiplex Assay
- Cancer Gene Census
- Cancer Gene Landscape
- CHASMplus
- CIViC
- CIViC Gene
- ClinVar
- COSMIC
- COSMIC Gene
- dbSNP
- Denovo-DB
- ESP6500
- Essential Genes
- ExAC Gene and CNV
- FATHMM
- Flanking Sequence
- GERP++
- GHIS
- gnomAD
- gnomAD Gene
- Gene Ontology
- GRASP
- GTEx
- HGVS Format
- IntAct
- InterPro
- Promoter IR
- LINSIGHT
- LoFtool
- MuPIT
- Mutation Assessor
- MutPred
- NCBI Gene
- ncRNA
- NDEx
- Phast Cons
- PhD-SNPg
- p(HI)
- PhyloP
- P(rec)
- Pseudogene
- PubMed
- Repeat Sequences
- REVEL
- RVIS
- SiPhy
- TARGET
- 1000 Genomes
- 1000 Genomes-Ad Mixed American
- 1000 Genomes-African
- 1000 Genomes-East Asian
- 1000 Genomes-European
- 1000 Genomes-South Asian
- UK10k Cohorts
- UniProt
- VEST
- VISTA Enhancer Browser

## System Capabilities

In most cases, Open-CRAVAT can process approximately **1 million variants per hour**. This estimate assumes that 2/3 of the input variants are in coding regions, approximately ten annotation modules, and the system is running on an at least 4 year old laptop with a solid state drive. Runtimes depend heavily on disk speed. A mechanical hard drive will perform about 1/3 to 1/4 as well as an SSD. Most modern processors are equivalent since the disk will bottleneck annotation speed before the processor. However, processors with fewer than four cores may see reduced runtimes. Memory size is not typically a limitation.

Submitting multiple input files is supported by Open-CRAVAT. The system will automatically merge and deduplicate your input files, and will only process each unique variant once. As a result, expected runtime for multiple input files depends on the uniqueness of the variants in each file. Runtimes will be the same as if each unique variant was submitted in a single file. Open-CRAVAT can process arbitrarily large numbers of input files. However, it may be hard to navigate the web viewer when more than 10 input files are used.
  
## Quick Start

### NEW! Windows and Mac OS Installers

Installation programs for Windows and Mac OS are now available for OpenCRAVAT. 

[Windows installer](http://karchinlab.org/opencravat/installers/open-cravat-1.4.3.exe)

[Mac OS installer](http://karchinlab.org/opencravat/installers/OpenCRAVAT.dmg)

**Windows users**: you may get a security warning about Microsoft Defender stopping an unrecognized application from running.  If you do, select the 'More' link and then use the 'Run Anyway' button to install OpenCRAVAT. An "OpenCRAVAT" icon will be created on the Desktop and the Start Menu. Open it to launch the web interface of Open-CRAVAT.

**Mac OS users**: Double-click the downloaded OpenCRAVAT.dmg file to mount it on your computer and "OpenCRAVAT" icon will appear on the Desktop. Double-click the icon and a Finder window will appear. Drag "OpenCRAVAT" app icon in the Finder window and drop it on "Applications" folder icon. This will install OpenCRAVAT in your Application folder. Double-click the app icon to launch the web interface of Open-CRAVAT. Running this OpenCRAVAT app may be prevented by your computer due to the fact that it is not from the App Store and the developer is not registered with Apple. If this happens, Go to the folder where OpenCRAVAT is installed (e.g., /Applications) and use ctrl-click to open. Choose open from the shortcut menu. Click open. Once this step is done, OpenCRAVAT app will open normally afterwards.

### Installing Open-CRAVAT Python package

If you prefer installing the Open-CRAVAT Python package directly rather than using the installers, you need Python 3.6 or newer](http://www.python.org). There are two steps in installing Open-CRAVAT, installing Open-CRAVAT pip package and installing the base components of Open-CRAVAT which are essential in the operation of Open-CRAVAT.

**For Mac OS:** We recommend installing Python 3 using the installation file provided at [python.org](http://www.python.org) instead of using any other manual way of installing Python 3. After installing Python 3, a new terminal should be opened and used in executing the below commands. Any terminal session which was already open before installing Python 3 will not work properly with open-cravat commands.

**For Ubuntu:** pip3 provided by apt does not install executables properly. We recommend the following steps before proceeding. `sudo apt remove python-pip` if pip3 has already been installed with apt. Then `wget https://bootstrap.pypa.io/get-pip.py` and `sudo python3 get-pip.py`.

#### Install Python Package

`pip3 install open-cravat`

#### Install Base Components

`cravat-admin install-base`

One of them, hg38 gene mapper, can take ~15 minutes to install.

#### Test Run

Open-CRAVAT is now ready to use. With the base components installed, Open-CRAVAT can annotate variants with genes and sequence ontology. If you want more annotation, you can pick and choose annotation modules and use them, as shown in "Install Annotators" section.

If you want, you can test if Open-CRAVAT is working properly using a built-in test input. Make the test input file with

`cravat-admin make-example-input .`

which will create example_input in the current working directory. If you want to create the file in another directory, replace "." with the path to the directory.

Then, run Open-CRAVAT analysis on the test input file with

`cravat ./example_input`

If example_input is not in the current working directory, use the full path to example_input instead of just "example_input". The run will create a bunch of files, all with the prefix "example_input.". The final result file is example_input.xlsx which can be opened with Excel.

#### Install Annotators

You can search for annotators to install with the command

`cravat-admin ls –a`

This also tells you which annotators you have installed.

To install a new one:

`cravat-admin install <annotator name>`

For example: `cravat-admin install clinvar`

Depending on the size of the data for the annotator, it may take some time to download and install.

#### Run Analysis

To run your analysis you then can just type:

`cravat <input file>`

This command has various command line options you can see by typing cravat –h. By default, it will create text, excel, and SQLite output in the current directory and will run all of the installed annotators. Command line options can be used to select specific output or to run a subset of the installed annotators.


## Open-CRAVAT Documentation Pages

* [Installation Instructions](./1.-Installation-Instructions)
* [Web Interface](./5-Web-Interface.md)
* [Running cravat](./2.-Running-cravat)
* [Results](./3.-Results)

## Method Developers 

For variant interpretation methods developers, the following pages describe how to package your method as an Open-CRAVAT annotation module and how to publish it to make it available to all Open-CRAVAT users.

* [Tutorial: Writing an Annotator](./4.-Developer-Tutorial-(Annotators))
* [Annotator Reference](./Annotator-Reference)
* [File Formats](./File-Formats)
* [Publishing an Annotator](./Publishing-an-Annotator)

## How to cite

Masica, D. L., Douville, C., Tokheim, C., Bhattacharya, R., Kim, R., Moad, K., ... & Karchin, R. (2017). CRAVAT 4: cancer-related analysis of variants toolkit. Cancer research, 77(21), e35-e38.