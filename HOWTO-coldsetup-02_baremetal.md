# HOW-TO: Cold Deploy Server step-by-step

## Part 2: Initial bare-metal setup

**References:**

- [Initial Server Setup with Ubuntu 20.04](https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-20-04)

Remember that in order to avoid being asked a passphrase during SSH login, an unencrypted public key must be used (i.e., `id_rsa.pub`) and added to the remote host `.ssh/authorized_keys` file with something like this:

```bash
$> cat ~/.ssh/id_rsa.pub | ssh username@remote_host "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"
```


## Setup dedicated deploy user, firewall & project folders

Use IPs instead of the actual domain (`master-goggles.org`) if the DNS is not yet set:

```bash
$> ssh root@master-goggles.org
$> adduser deploy
$> usermod -aG sudo deploy
$> ufw app list
$> ufw allow OpenSSH
$> ufw allow Apache
$> ufw enable
$> ufw status
$> rsync --archive --chown=deploy:deploy ~/.ssh /home/deploy
$> cd /home/deploy
$> mkdir -p Projects/goggles_deploy
$> cd Projects/goggles_deploy
$> mkdir backups db.prod db.staging
$> mkdir -p log.prod/api log.staging/api
$> exit
```


## Copy cold deploy files

_(@ localhost)_

```bash
$> scp *.sh deploy@master-goggles.org:~/
$> scp *.conf deploy@master-goggles.org:~/
$> scp *.bz2 deploy@master-goggles.org:~/Projects/goggles_deploy/
$> scp *.key deploy@master-goggles.org:~/Projects/goggles_deploy/
$> scp *.yml deploy@master-goggles.org:~/Projects/goggles_deploy/
$> scp .env deploy@master-goggles.org:~/Projects/goggles_deploy/
$> scp *.rb deploy@master-goggles.org:~/Projects/goggles_deploy/
```


## Finalize deploy folders structure & unpack DB images

_(@ remote server)_

```bash
$> ssh deploy@master-goggles.org

# Logrotate permissions:
$> sudo chmod 0644 logrotate*
$> sudo chown -R root:root log*

$> cd Projects/goggles_deploy

# Logging folders ownership:
$> sudo chown -R root:root log*

# Expand DB dumps to prepare for data restore:
$> bunzip2 -ck production.sql.bz2 > production.sql
$> bunzip2 -ck staging.sql.bz2 > staging.sql
```
