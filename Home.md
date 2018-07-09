# Open-CRAVAT

Open-CRAVAT is a python package that performs genomic variant interpretation including variant impact, annotation, and scoring.  Open-CRAVAT is similar to the original web-based [CRAVAT](http://cravat.us) but it can be installed locally and is easy to integrate into bioinformatics pipelines.  Also, Open-CRAVAT has a modular architecture with a wide variety of analysis modules that can be selected and installed based on the needs of a given study.  The modules are made available via the CRAVAT Store and are developed both by the CRAVAT team and the broader variant analysis community.  Open-CRAVAT is a product of the [Karchin Lab](http://karchinlab.org/) at [Johns Hopkins University](https://www.jhu.edu/) in collaboration with [In Silico Solutions](http://insilico.us.com) with funding provided by the National Cancer Institute's [ITCR](https://itcr.cancer.gov/) program.  

## Citing

Please cite:

* Masica DL, Douville C, Tokheim C, Bhattacharya R, Kim R, Moad K, Ryan MC and Karchin R (2017), CRAVAT 4: Cancer-Related Analysis of Variants Toolkit, [Cancer Res DOI: 10.1158/0008-5472.CAN-17-0338](http://cancerres.aacrjournals.org/content/77/21/e35)

**Note:** Each module in the CRAVAT Store includes publication information.  Please also include citation of modules used in your study to properly credit researchers who provide their methods as CRAVAT modules.

## Overview

![CRAVAT_Overview](https://github.com/KarchinLab/open-cravat/wiki/figures/OpenCRAVAT_Overview.png)

Open-CRAVAT is a modular python package that is available in the pip [PyPI repository](https://pypi.org/project/CRAVAT/).  It takes a file of genomic variants as input. The most common input format is a VCF file but other formats are supported. The Open-CRAVAT package includes 3 programs: 
* **cravat** runs variant analysis
* **cravat_admin** configures cravat including getting modules from the CRAVAT Store
* **cravat_view** is used to interactively visualize, sort, filter, and explore cravat results

The type of analysis performed by cravat is dependent on which annotators have been installed.  The CRAVAT Store contains all of the available annotators and can be browsed with the cravat_admin tool.  In the near future, we will have a graphical CRAVAT Store in cravat_view program.  Some annotators include large reference databases so they take time to install and use considerable disk space.  Open-CRAVAT provides several output formats including text reports, Excel spreadsheets, and a SQLite database of results used by cravat_view.

## Open-CRAVAT Processing

![CRAVAT_Components](https://github.com/KarchinLab/open-cravat/wiki/figures/OpenCRAVAT_Components.png)

When the cravat program is run, it will execute a series of modules required for variant analysis.  First, the appropriate converter will be run to parse the input variant file.  Next, a mapper module will determine the transcripts and associated genes affected by each variant including protein impact.  Then cravat runs all of the requested/installed annotation modules and after all annotation is complete, an aggregator program collects and collates the results into a SQLite database.  Finally, reporter modules are run to produce the requested format of results.    
  
## Quick Start

To install open CRAVAT you need Python 3.5 or newer.

#### Install Python Package

`pip install cravat`

#### Install Base Components

Then you need some base components. One is big so will take ~15 minutes to install.

`cravat-admin install-base`

#### Install Annotators

Then you can search for annotators to install with the command

`cravat-admin ls –a`

This also tells you which annotators you have installed.

To install a new one:

`cravat-admin install <annotator name>`

For example: `cravat-admin install clinvar`

Depending on the size of the data for the annotator, it may take some time to download and install.

#### Running Analysis

To run your analysis you then can just type:

`cravat <input file>`

This command has lots of command line options you can see by typing cravat –h. By default, it will create text, excel, and sqlite output in the current directoy and will run all of the installed annotators. Command line options can be used to select specific output or to run a subset of the installed annotators.


# Table of Contents

* [Tutorial: Writing an Annotator](./Tutorial-(Writing-an-Annotator))
  * [Locating the Modules Directory](./Tutorial-(Writing-an-Annotator)#locating-the-modules-directory)
  * [Starting from the Template](./Tutorial-(Writing-an-Annotator)#starting-from-the-template)
  * [Establishing Inputs and Outputs](./Tutorial-(Writing-an-Annotator)#establishing-inputs-and-outputs)
  * [Adding the Data](./Tutorial-(Writing-an-Annotator)#adding-the-data)
  * [Adding the Code](./Tutorial-(Writing-an-Annotator)#adding-the-code)
    * [The `setup` method](./Tutorial-(Writing-an-Annotator)#setup)
    * [The `annotate` method](./Tutorial-(Writing-an-Annotator)#annotate)
    * [The `cleanup` method](./Tutorial-(Writing-an-Annotator)#cleanup)
* [Annotator Reference](./Annotator-Reference)
  * [`annotator.md`](./Annotator-Reference#annotatormd)
  * [`annotator.yml`](./Annotator-Reference#annotatoryml)
    * [Properties](./Annotator-Reference#properties)
    * [Output Columns](./Annotator-Reference#output-columns)
  * [`annotator.py`](./Annotator-Reference#annotatorpy)
    * [`setup`](./Annotator-Reference#setup)
    * [`annotate`](./Annotator-Reference#annotate)
    * [`cleanup`](./Annotator-Reference#cleanup)
  * [`data`](./Annotator-Reference#data)
* [File Formats](./File-Formats)
  * [Input Files](./File-Formats#input-files)
  * [Internal Files](./File-Formats#internal-files)
  * [Output Files](./File-Formats#output-files)
* [Publishing an Annotator](./Publishing-an-Annotator)
  * [Creating an Account](./Publishing-an-Annotator#creating-an-account)
  * [Publishing](./Publishing-an-Annotator#publishing)