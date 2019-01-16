This section explains how to publish an annotator to the Cravat store.

## Creating an Account
Publishing an annotator to the Cravat store requires an account. To create an account, use the command-line utility `cravat-admin create-account`. `create-account` requires two arguments, an email username, and a password.

```bash
$ cravat-admin create-account user@host.com pw1234
```

Upon creating an account, a confirmation email is sent to the user. The email contains a one-time use password verification link that must be clicked to verify the account's creation.

## Publishing
Once an account has been created and verified, publish a cravat module with:

```
cravat-admin publish -u user@host.com -p pw1234 -d|c module_name
```
The option -d and -c are mutually exclusive and one of them is mandatory. If your module has data (under your_module/data folder), -d option should be given. If no data, then -c option should be used.

