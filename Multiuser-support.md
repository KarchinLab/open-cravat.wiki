OpenCRAVAT can be installed on a server to support multiple users each with their own login and workspace for analysis results.  [open-cravat-multiuser](https://github.com/KarchinLab/open-cravat-multiuser) is an add-on package to [OpenCRAVAT](https://github.com/KarchinLab/open-cravat) and adds the support for multiple user accounts to OpenCRAVAT (from OpenCRAVAT 1.6.0).

## Installation and requirements

Currently, multiuser support is only available through manual installation of `open-cravat` and `open-cravat-multiuser` packages through `pip`.

open-cravat-multiuser requires [OpenCRAVAT](https://github.com/KarchinLab/open-cravat) >= 1.6.0, aiohttp_session, and cryptography pip packages, which will be installed while open-cravat-multiuser is installed, if missing.

Install open-cravat-multiuser package with the following command.

`pip install open-cravat-multiuser`

## Turning on multiuser support in OpenCRAVAT

While launching OpenCRAVAT server with `wcravat`, add `--multiuser` option to turn on multiuser support in OpenCRAVAT server:

`wcravat --multiuser`

Generally users will connect to the server with their browsers on remote computers so it would make sense to start the multiuser version of cravat without opening a browser when it starts on the server:

`wcravat --multiuser --donotopenbrowser`

## User account operations

### Creating a user account

`wcravat --multiuser` will launch your default browser and open `http://localhost:8060/server/nocache/login.html`. The domain name and port (`localhost:8060`) can be different if your OpenCRAVAT is hosted somewhere else than your local machine. Web protocol can be HTTP or HTTPS, depending on the setup of your OpenCRAVAT server. To see how to change the domain name and port of your OpenCRAVAT server, see [here](https://github.com/KarchinLab/open-cravat/wiki/5.-Web-Interface#changing-domain-name-and-port). How to enable HTTPS connection in OpenCRAVAT is explained [here](https://github.com/KarchinLab/open-cravat/wiki/5.-Web-Interface#https-support). On this page, `http://localhost:8060` will be used as the web protocol, domain, and port for simplicity. The login page can be accessed also with just `http://localhost:8060`.

![](figures/multiuser_login.png)

Click `Sign up` to create your user account.

![](figures/multiuser_signup.png)

Enter your email, password, and password again. `Question` and `Answer` are for retrieving your password. Enter your own password retrieval question and answer. Click `Create account`. If there is any error, the browser will notify. If your account has been successfully created, a success notification will show and you will be redirected to the main page of OpenCRAVAT web interface.

### Login

On the login page, enter your email and password and type `Enter` or click `Login`. If login is successful, you will be redirected to the main page of OpenCRAVAT web interface.

![](figures/multiuser_login.png)

### Retrieving password

If you forgot your password, on the login page, click `Forgot password?`. Below page will show.

![](figures/multiuser_forgotpassword_1.png)

Enter your email and click `Get password question`. You will be directed to the next page of password retrieval, which will show the password retrieval question you entered while creating your account.

![](figures/multiuser_forgotpassword_2.png)

Type the password retrieval answer you entered while creating your account and click `Submit`. If the answer is right, a popup will show which states that your password has been reset to a temporary password shown on the popup.

![](figures/multiuser_forgotpassword_3.png)

Click `Ok` on the popup and the browser will show the login page again. Enter your email and the temporary password to login. You will be redirected to the main page of OpenCRAVAT web interface.

### Change password

At the top right corner of the main page of OpenCRAVAT web interface, your email, change password icon, and logout icon are shown.

![](figures/multiuser_main_1.png)

Click the change password icon to change your password. Enter your current password in `Old password`, and a new password in both `New password` and `Retype new password`. Click `Submit` to finish the password change.

![](figures/multiuser_main_2.png)

### Logout

Click the logout button to logout. You will be redirected to the login page.

![](figures/multiuser_main_1.png)

## Admin operations

### Login

Initially, the username and the password for the admin account are `admin` and `admin`, respectively. We strongly recommend changing the admin password after the initial login.

### Jobs tab

`admin` account cannot submit jobs and the job list on the Jobs tab of the main page will show an additional column which will have the username of each job in the list.

![](figures/multiuser_admin_1.png)

Jobs under `default` username are the jobs submitted through `wcravat` without `--multiuser` option.

### Admin tab

Admin tab shows job statistics. Choose the date range of interest in `Date range` and click `Update`. Click `Export` to get the statistics as a tab-separated file.

![](figures/multiuser_admin_2.png)

## Changing domain name and port

To run OpenCRAVAT server on a public domain name and a different port than the default 8060, see [here](https://github.com/KarchinLab/open-cravat/wiki/5.-Web-Interface#changing-domain-name-and-port).

## System setting

Settings icon (triple bar icon at the top right corner of the main page of OpenCRAVAT web interface) will show only when logged in as `admin`. Details of the system setting is [here](https://github.com/KarchinLab/open-cravat/wiki/5.-Web-Interface#system-setting).

## HTTPS support

OpenCRAVAT can support HTTPS on its own. For details, see [here](https://github.com/KarchinLab/open-cravat/wiki/5.-Web-Interface#https-support).