# certbot-dns-openipam

For this to work you have to follow the Certbot install instructions and install with pip rather than your OS package manager.

https://certbot.eff.org/instructions?ws=nginx&os=pip&tab=wildcard

And then install this plugin with pip:

```
 /opt/certbot/bin/pip install git+https://git@github.com/utahstate/certbot-dns-openipam#egg=certbot-dns-openipam
```

You'll need an openipam api key saved in an openipam.ini file.

```
dns_openipam_api_token=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

Run the plugin like this:

```
certbot certonly --authenticator dns-openipam --dns-openipam-credentials=secrets/openipam.ini --dns-openipam-propagation-seconds=180 -d example.usu.edu
```
For multiple domain names, just append additional -d parameters.
```
certbot certonly --authenticator dns-openipam --dns-openipam-credentials=secrets/openipam.ini --dns-openipam-propagation-seconds=180 -d example.usu.edu -d example2.usu.edu -d example3.usu.edu
```

When the plugin has run successfully, certbot will show you where your certs are located and you can configure your webserver to use it.

Also, you need to make sure the service will automatically start using the new cert after it is renewed. Here are some examples of how to accomplish this:

1. Put a script in the /etc/letsencrypt/renewal-hooks/post/ directory that will take care of whatever needs to be done for you. For example, here is a script to restart apache:

```
#!/bin/bash
/usr/sbin/service apache2 restart
```

Put that in a file in the renewal-hook/post directory and make sure it is executable.

2. Add a line like this into /etc/letsencrypt/cli.ini or the renewal configuration file in /etc/letsencrypt/renewal/<hostname>.conf (this will reload an nginx server)

```
deploy-hook = service nginx reload
```
Finally, make sure to schedule a cron job to do the certificate renewals.  Installing certbot with pip does not install a cron or a systemd timer.
```
echo "0 0,12 * * * root /opt/certbot/bin/python -c 'import random; import time; time.sleep(random.random() * 3600)' && sudo certbot renew -q" | sudo tee -a /etc/crontab > /dev/null
```

## Using Azure Key Vault instead of an ini file

Instead of keeping the API token in a local file, the plugin can read it from an Azure Key Vault secret. Authentication uses the machine's system-assigned managed identity (such as with an Azure Arc-connected server).

Requirements:
- Store the OpenIPAM API token as a secret in the Key Vault.
- Give the machine's managed identity permission to read that secret ("Key Vault Secrets User" role, or a `get` secret access policy).
- On Azure Arc, run certbot as root or as a user in the `himds` group, so it can read the Arc identity token.

Run the plugin like this:

```
certbot certonly --authenticator dns-openipam --dns-openipam-azure-vault-url=https://<vault-name>.vault.azure.net/ --dns-openipam-azure-secret-name=<secret-name> --dns-openipam-propagation-seconds=180 -d example.usu.edu
```

`--dns-openipam-azure-auth` sets the Azure authentication method. Its default, `identity`, is currently the only option. Only the vault URL, secret name and auth method are saved in `/etc/letsencrypt/renewal/<hostname>.conf`. The token is fetched from Key Vault each time certbot runs and is never written to disk.

For existing installs that need the added Azure Key Vault functionality, run as root or with sudo:

```
/opt/certbot/bin/python -m pip install --upgrade certbot-dns-openipam --force-reinstall  # Make sure to replace "certbot-dns-openipam" with the full path if it you are in a different directory
```

Additionally, you will need to update the renewal .conf files with the new required parameters, being sure to remove any references to the OpenIPAM API credential file.
