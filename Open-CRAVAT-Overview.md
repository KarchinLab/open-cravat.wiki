# Open-CRAVAT

Open-CRAVAT is a python package that performs genomic variant interpretation including variant impact, annotation, and scoring.  Open-CRAVAT is similar to the original web-based [CRAVAT](http://cravat.us) but it can be installed locally and is easy to integrate into bioinformatics pipelines.  Also, Open-CRAVAT has a modular architecture with a wide variety of analysis modules that can be selected and installed based on the needs of a given study.  The modules are made available via the CRAVAT Store and are developed both by the CRAVAT team and the broader variant analysis community.  Open-CRAVAT is a product of the [Karchin Lab](http://karchinlab.org/) at [Johns Hopkins University](https://www.jhu.edu/) in collaboration with [In Silico Solutions](http://insilico.us.com) with funding provided by the National Cancer Institute's [ITCR](https://itcr.cancer.gov/) program.  

## Citing

Please cite:

* Masica DL, Douville C, Tokheim C, Bhattacharya R, Kim R, Moad K, Ryan MC and Karchin R (2017), CRAVAT 4: Cancer-Related Analysis of Variants Toolkit, [Cancer Res DOI: 10.1158/0008-5472.CAN-17-0338](http://cancerres.aacrjournals.org/content/77/21/e35)

**Note:** Each module in the CRAVAT Store includes publication information.  Please also include citation of modules used in your study to properly credit researchers who provide their methods as CRAVAT modules.

## Overview

Open-CRAVAT is a modular python package that is available in the pip [PyPI repository](https://pypi.org/project/CRAVAT/).  
  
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