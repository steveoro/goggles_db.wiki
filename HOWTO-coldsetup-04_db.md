# HOW-TO: Cold Deploy Server step-by-step

## Part 4: Database setup: client & server

We'll need:
- the `mysql` client running on the host
- the composed DB service running in `docker-compose` in order to access the actual DB


## Make sure the MariaDB client is present

_(@ remote server)_

This will make rebuilding a DB from a dump somewhat easier:

```bash
$> sudo apt install mariadb-client-core-10.3
```

Having a `mysql` client on the host allows us to connect to the DB using just the correct port number instead of having to type a `docker exec -it ...` each time.


## Prepare the DBs

_(@ remote server)_

Working inside the actual deploy directory. See the Wiki page about[running any image using the custom docker-compose scripts (Build pipeline setup)](HOWTO-devops-build_pipeline_setup#deploy-like-scenario-running-any-image-using-the-custom-docker-compose-scripts).

The running folder must contain the sensible keys, the docker-compose `.yml` files for the execution, the data dumps to be restored & the expected directory structure for the volume mappings from the containers.

### Prepare `staging` DB:

Bring up just the DB service alone, restore the data from the dump, then stop the service so that we can restart the whole composed app later on:

```bash
$> docker-compose -f docker-compose.deploy_staging.yml up -d goggles-db.staging

$> mysql --host=0.0.0.0 --port=33070 --user=<DB_USER> --password="<DB_PASSWORD>" --execute="drop database if exists goggles; create database goggles;"
$> mysql --host=0.0.0.0 --port=33070 --user=<DB_USER> --password="<DB_PASSWORD>" --database=goggles --execute="\. ./staging.sql"

$> docker-compose -f docker-compose.deploy_staging.yml stop
```

### Prepare `production` DB:

Similar to staging, bring up just the DB service alone:

```bash
$> docker-compose -f docker-compose.deploy_prod.yml up -d goggles-db

$> mysql --host=0.0.0.0 --port=33060 --user=<DB_USER> --password="<MY_AWESOME_PASSWORD>" --execute="drop database if exists goggles; create database goggles;"

$> mysql --host=0.0.0.0 --port=33060 --user=<DB_USER> --password="<MY_AWESOME_PASSWORD>" --database=goggles --execute="\. ./production.sql"

$> docker-compose -f docker-compose.deploy_prod.yml stop
```


## Run & test both services

_(@ remote server)_

Bring up both deployed stages in detached mode:

```bash
$> docker-compose -f docker-compose.deploy_staging.yml up -d
$> docker-compose -f docker-compose.deploy_prod.yml up -d
```

Connect to a Rails console to test its connection to the database (for instance, use the `production` app service `goggles-main`):

```bash
$> docker exec -it goggles-main sh -c 'bundle exec rails c'
Loading production environment (Rails 6.0.3.5)
#...
```

Inside the console, check any value linked to the database to see if it actually reflects the expected restored DB image:

```ruby
> GogglesDb::AppParameter.maintenance?
=> true

> GogglesDb::User.first
=> #...(whatever)...

> row = GogglesDb::AppParameter.versioning_row.settings(:framework_urls)
=> # URL & port settings for this image

> # Tweak port settings manually if needed:
> { main: 8080, api: 8081, chrono: 8090, admin: 8091 }.each { |key, val| row.send("#{key}=", "0.0.0.0:#{val}") }
=> # ...

> row.save!
```

See the Wiki page about [Build Pipeline environments conventions](HOWTO-devops-build_pipeline_setup#environment-conventions) for actual ports & URLs settings values.
