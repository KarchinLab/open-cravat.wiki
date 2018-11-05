# Command line quickstart

Do not start this section until you have finished installing the open-cravat pip package. Instructions to do so are [here](./quickstart).

## Install Base Components

Now that the openCRAVAT python package is installed, you must install the base cravat modules. This can be done either through openCRAVAT's web GUI, or though the command line interface. This quickstart will continue with instructions using the web GUI. Command line instructions are available [here](./quickstart-command-line).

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