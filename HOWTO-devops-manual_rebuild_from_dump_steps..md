# HOW-TO: do a manual "rebuild-from-dump", step-by-step

Assuming something went wrong during main app service start-up (like messed-up migrations) and the `db:rebuild` task is not runnable on the container directly, we'll need to perform the individual steps by hand:

1. upload the compressed dump file to be restored
2. extract the dump file
3. make sure the DB service for the container can be started individually
4. run the dump file on just the DB container service
5. stop the individual service
6. restart the whole composed service (DB+API+App)

The following is explicitly written for the `staging` environment, but it can be easily adapted for `production` as well, with the only difference being the stage name (`production`), the port used (`33060`), the service names (without the extensions: `goggles-db.staging` => `goggles-db`) and the added precaution of setting up the "static maintenance" mode before, in order to avoid any user issues during the intervention.

(To set up the static maintenance site just do a `cap production maintenance:site` to move all proxy traffic to the static WIP page and a `cap production maintenance:site[off]` to toggle it off afterwards.)


## Staging

From `localhost`, upload the DB dump file that needs to be restored using the proper `cap` task:

```bash
$ cap staging db:dump[put]
```

The file `db/dump/staging.sql.bz2` from the main app project repo will be uploaded to the server's folder `~/Projects/goggles_deploy/backups`.

Log-in to the remote server & expand the file:

```bash
$ cd Projects/goggles_deploy/
$ bunzip2 -ck backups/staging.sql.bz2 > staging.sql
```

Now, if the composed service was brought down and the individual containers have been killed, just bring it up again (not in detached mode) and press `CTRL-C` to abort as soon as the failing phase is reached:

```bash
$ docker-compose -f docker-compose.deploy_staging.yml up
```

The `CTRL-C` will bring all services to a stop.
Now start just the DB service and verify that's the only service running for this stage environment:

```bash
$ docker-compose -f docker-compose.deploy_staging.yml start goggles-db.staging
$ docker ps -a
```

It should display the running service container, with the others stopped.
Proceed with dropping and recreating the DB:

```bash
$ docker exec -it goggles-db.staging sh -c 'mysql --user=root --password="MyAwesomePwd" --execute="drop database if exists goggles; create database goggles;"'
```

Restore the extracted dump file:

```
$ mysql --host=0.0.0.0 --port=33070 --database=goggles --user=root --password="MyAwesomePwd" < ./staging.sql
```

Stop the composed service:

```bash
$  docker-compose -f docker-compose.deploy_staging.yml stop
```

Re-run the composed service:

```bash
$ docker-compose -f docker-compose.deploy_staging.yml up -d
```

If anything needs to be checked, connect to the app container with the usual `docker exec`:

```bash
$ docker exec -it goggles-main.staging sh
```

...Or, for the Rails console:

```bash
$ docker exec -it goggles-main.staging sh -c 'bundle exec rails c'
```
