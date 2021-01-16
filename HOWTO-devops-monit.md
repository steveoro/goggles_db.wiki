# HOWTO: install & configure Monit on Ubuntu

Install & configure Monit for checking MongoDB/web server status.

- see: [D.O. tutorial on Monit](https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-monit)
- see: [Monit documentation](https://mmonit.com/monit/documentation/monit.html)
- the Monit embedded http server is _needed_ especially if you want to issue monit commands from
  the command line (it uses HTTP to talk to the demon): for instance, when lanunching: `$ monit status` or `$ monit summary`


### Install:

Install `vim` to edit config files (otherwise, use "nano" editor):

```bash
$> sudo apt-get install vim
```

Install sendmail to send out mail notifies on process events:

```bash
$> sudo apt-get install sendmail
```

Install monit:

```bash
$> sudo apt-get install monit
```

Add monit to the startup scripts:

```bash
$> sudo update-rc.d monit defaults
```

### Edit config file:

_(Update 20180807)_ Currently, on the main project there's a dedicated Capistrano task that creates the required configuration after a correct Monit installation.

```bash
$> cap <DEPLOY_ENV_NAME> monit:deploy_config
```

This will copy (overwrite) to the specified `DEPLOY_ENV_NAME` stage/server the required
additional service configuration for the current app.

(Typically, it will add checking for MySQL, Apache, Memory usage & DelayedJob services.)

To fine tune the configuration file and in order to setup any additional services that are in need of monitoring (any other web server, additional DB server, whatever...), use:

```bash
$> sudo vim /etc/monit/monitrc
```

See below for some configuration examples.


***


### Commands:
Some misc command examples.


#### Launch manually:

```bash
$> monit
```

#### Check status:

```bash
$> monit status
```

#### Relaunch service:

```bash
$>  monit reload
```

#### Quit service:

```bash
$>  monit quit
```


### Setup for resource monitoring

Configuration setup for resource monitoring:

_----8<----_[`> vi /etc/monit/monitrc`]

```bash
# [...]
check system localhost
  group system
  if memory usage > 85% then alert
  if cpu usage (user) > 95% then alert
  if cpu usage (system) > 50% then alert
# [...]
```
_----8<----_


### Setup for Apache2 monitoring

Configuration setup for Apache2 monitoring:

_----8<----_[`> vi /etc/monit/monitrc`]
```bash
# [...]
check process apache2 with pidfile /run/apache2/apache2.pid
  group server
  start program = "/etc/init.d/apache2 restart" with timeout 30 seconds
  stop program  = "/etc/init.d/apache2 stop"
# [...]
```
_----8<----_


### Setup for NGinx monitoring

Configuration setup for NGinx monitoring:

_----8<----_[`> vi /etc/monit/monitrc`]
```bash
    # [...]
    check process nginx with pidfile /var/run/nginx.pid
        start program = "/etc/init.d/nginx start"
        stop program = "/etc/init.d/nginx stop"
    # [...]
```
_----8<----_



### Testing configuration file syntax

Useful after each modify to the config file:

```bash
$> monit -t
```


### Start all monitored programs:

```bash
$> monit start all
```


***


### Monit config file example

Taken directly from Goggles, legacy vers. 5:

_----8<----_[`> vi /etc/monit/monitrc`]
```bash
# [...]
  set daemon 180            # check services at 2-minute intervals
    with start delay 120    # optional: delay the first check by 2-minutes
# [...]
  set logfile /var/log/monit.log
# [...]
  set mailserver localhost
# [...]
  set eventqueue
      basedir /var/lib/monit/events # set the base directory where events will be stored
      slots 100                     # optionally limit the queue size
# [...]
  set mail-format { from: monit@<SITE_NAME.DOMAIN> }
# [...]
  set alert webmaster@<SITE_NAME.DOMAIN> not on { instance, action }

# Local httpd server for status reporting:
 set httpd port 2812 and
     use address localhost  # only accept connection from localhost
     allow localhost        # allow localhost to connect to the server and
#     allow admin:monit      # require user 'admin' with password 'monit'

# [...]
  check system localhost
    group system
    if memory usage > 85% then alert
    if cpu usage (user) > 95% then alert
    if cpu usage (system) > 50% then alert

# [...]

# [Steve, 20150521] Apache 2:
  check process apache2 with pidfile /run/apache2/apache2.pid
    group server
    start program = "/etc/init.d/apache2 restart" with timeout 30 seconds
    stop program  = "/etc/init.d/apache2 stop"

# [...]

# [Steve, 20150521] MySql:
  check process mysql with pidfile /run/mysqld/mysqld.pid
    group database
    start program = "/etc/init.d/mysql restart"
    stop program = "/etc/init.d/mysql stop"

# [...]
```
_----8<----_


- On OpenSuse installations, AppArmor must not block MySql instances upon periodic check:see [this](https://blogs.oracle.com/jsmyth/entry/apparmor_and_mysql)
