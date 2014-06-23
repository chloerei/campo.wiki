## Firewall

You should only allow access to the necessary port, like 22(ssh), 80(http), 443(https), or you will on risk of data leakage and remote execution.

By default, `script/setup.sh` setting a port whitelist for ssh, http and https. If you setup server manual or using early setup script, be ture to setting a port whitelist like this:

```bash
# Ubuntu port whitelsit for ssh, http, https
sudo ufw allow ssh
sudo ufw allow http
sudo ufw allow https
sudo ufw logging on
sudo ufw enable
```