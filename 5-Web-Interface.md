# Web Interface

## Overview

openCRAVAT comes with a web interface that can be used to install annotators, submit jobs, and launch the CRAVAT viewer.

## Startup

The web interface is started by running a local web server, then connecting it using a browser. Both these actions can be taken by running the following command in any command shell.
```
wcravat
```

This will start a python server in the shell it was run in. Closing the command line shell will shutdown the server.

## Submitting Jobs

The submit page is divided into two sections. Jobs are submitted using the form on the left. Running and finished jobs can be viewed in the table on the right.

![](figures/submit-page.jpg)

To submit a job, either upload a file, or input text which matches a supported file format. Then, use the checkboxes below to select annotators, and which types of reports to run. If you are submiting variants in an assembly other than hg38, be sure to select the correct assembly at the top. When you have selected the right options, click the annotate button to submit the job.

After submission, a new row should appear at the top of the jobs table. The status column should say "Submitted". As the job runs, you can click the "Refresh Table" button to view the current status of all submitted jobs. 

When a job is finished, launch the web viewer in a new tab by clicking the "Launch" button, or download different types of reports using the buttons in the "Download" column. If a report download button is red, that is because the report has not been generated yet. Click on the button to generate the report, then periodically refresh the table until it is finished.


## Managing Modules

The store tab of the cravat web interface contains controls for managing which modules are installed to openCRAVAT. By default, it will launch into a view of all available annotators in the openCRAVAT store.

![](figures/store-page.jpg)

Clicking on one of the panels will open up a detail panel for that module.

![](figures/store-page-detail.jpg)

The detail panel has documentation and attribution information submitted by the developer of the module.

The "Install" button on the top right will install that module. Once clicked, the panel can be closed. The install will proceed in the background. Multiple installs can be queued at once, and will be managed in the order they were clicked. Modules will not install simultaneously. You can see install status at the bottom of each modules panel in the module overview, or in the top right of a module's detail panel.

Modules can be deleted, or updated, in a similar way. The "Install" button will changed based on the install status of the module.

## Stopping the web interface

On the terminal where you started wcravat, press Ctrl-c. On some operating systems, Ctrl-c may be well executed with wcravat. In that case, press Ctrl-break. If your computer does not have a break key, usually there is a key combination that produces the effect of a break key. Examples of alternative key combinations for ctrl-break are: Ctrl+Fn+Esc, Ctrl+Fn+B, Ctrl+Fn+F11, Ctrl+Fn+Shift.