[open-cravat-multiuser](https://github.com/KarchinLab/open-cravat-multiuser) is an add-on package to [OpenCRAVAT](https://github.com/KarchinLab/open-cravat) and adds the support for multiple user accounts to OpenCRAVAT.

## Installation and requirements

Currently, multiuser support is only available through manual installation of `open-cravat` and `open-cravat-multiuser` packages through `pip`.

open-cravat-multiuser requires [OpenCRAVAT](https://github.com/KarchinLab/open-cravat) >= 1.6.0, aiohttp_session, and cryptography pip packages, which will be installed while open-cravat-multiuser is installed, if missing.

Install open-cravat-multiuser package with the following command.

`pip install open-cravat-multiuser`

## Turning on multiuser support in OpenCRAVAT

While launching OpenCRAVAT server with `wcravat`, add `--multiuser` option to turn on multiuser support in OpenCRAVAT server:

`wcravat --multiuser`

## User account operations

### Login

`wcravat --multiuser` will launch your default browser and open `http://localhost:8060/server/nocache/login.html`. `localhost:8060` part can be different if your OpenCRAVAT is hosted somewhere else than your local machine. The login page can be accessed with just `http://localhost:8060`.

![](figures/multiuser_login.png)

