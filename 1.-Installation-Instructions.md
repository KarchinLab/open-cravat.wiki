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
