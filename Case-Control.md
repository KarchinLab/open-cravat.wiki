# Case-Control Analysis

OpenCRAVAT can perform basic comparisons between case and control cohorts in a study. 

## Installing

Simply install the `casecontrol` module. This module may not be available in older versions of OpenCRAVAT.

```bash
oc module install casecontrol
```

## Running

Case-Control may be run from the command line in most OpenCRAVAT versions, and from the GUI in versions above 2.2.0.

Both methods will require a text file which assigns samples to a cohort. The file contains two columns, with whitespace as the delimiter.

```
sample_0    case
sample_1    control
```

Samples which are not in the cohorts file, or are assigned a cohort other than case or control, will not be included in the analysis.

### Command line

Run casecontrol in the command line by pointing the module to the cohorts file.

```bash
oc run input --module-option casecontrol.cohorts=cohorts.txt
```

### GUI

Run casecontrol in the GUI by scrolling to the bottom of the left hand panel in the submit page, to the section called "Additional Analysis". Then, click the "Case-Control cohorts" button to select your cohorts file.

## Interpreting results

There will be nine output columns. The three columns shown by default are p-values of the liklihood that a variant occurs more in case samples under three different inheritance models. Six hidden columns include counts of homozygous, heterozygous and reference variants across the cohorts.
