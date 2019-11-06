[open-cravat-multiuser](https://github.com/KarchinLab/open-cravat-multiuser) is an add-on package to [OpenCRAVAT](https://github.com/KarchinLab/open-cravat) and adds the support for multiple user accounts to OpenCRAVAT.

## Installation and requirements

* From version 1.6.0, Windows and Mac installer of OpenCRAVAT will include open-cravat-multiuser package, and thus the above install command is not necessary if OpenCRAVAT 1.6.0 or higher is installed with Windows or Mac installer.

* If your OpenCRAVAT was installed with pip, install open-cravat-multiuser package with the below command.

  `pip install open-cravat-multiuser`

  open-cravat-multiuser requires [OpenCRAVAT](https://github.com/KarchinLab/open-cravat) >= 1.6.0, aiohttp_session, and cryptography pip packages, which will be installed automatically by the above installation command, if missing.

## Turning on multiuser support

* While launching OpenCRAVAT server with `wcravat`, add `--multiuser` option to turn on multiuser support in OpenCRAVAT server.

* If your OpenCRAVAT was installed with Windows installer, double-click OpenCRAVAT multiuser icon to run OpenCRAVAT server in multiuser mode.

* OpenCRAVAT installed with Mac installer does not support multiuser yet.

## Login

