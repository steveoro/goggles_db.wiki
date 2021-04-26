# HOW-TO: build pipeline setup

## References

- [Wiki: Cold-Deploy Server set-up, framework intro and overview](HOWTO-coldsetup-01_intro_and_gotchas)
- [CodeClimate.com docs: configuring test coverage](https://docs.codeclimate.com/docs/configuring-test-coverage) :link:
- [CodeCov.io docs](https://docs.codecov.io/docs) :link:

The simple idea behind the current build pipeline is to be _as fully automated as possible,_ with _the least human intervention._ As additional bonus, we'll add:

1. support for both `staging` & `production` servers
2. test suite run for different destination devices
3. auto-deploy successful builds on `staging`, for each _`latest` update_
4. auto-deploy successful builds on `production`, for each _tagged release_

Any push to the `main`|`master` branch of a project will trigger a _`latest` update_ build.

Conversely, _tagged release_ builds are spawn by simply tagging the current `main` or `master` branch of a project, directly from the GitHub account of the maintainer.

Tags should be equal to - or at least coherent with - the current sematic versioning of that specific project (`MAJOR.MINOR.PATCH`).

Given that we're aiming at running dockerized applications, the normal test suite build has first to be promoted to a Docker build; then, in turn, it has to be promoted for actual deployment only when completely successful.


_The resulting simple flow behind the current Build Pipeline setup:_

![Pipeline hi-level graph](images/build_pipeline_hilevel.png)


Each sub-project thus includes several build configurations, depending on scope, target and environment.

Each build is composed of different steps, the majority of which start automatically as soon as the changes are pushed back to the repository (or the release is made from GitHub).

Some additional or redundant build checks can be run from localhost or invoked manually, such as most of the linters used, the documentation scans by [Inch](https://github.com/rrrene/inch) or the license scan results from [FOSSA](https://docs.fossa.com/docs).

Regarding code linters & documentation scans, each project has a dedicated `Guardfile` that should take care of everything else the builds occurring on code push do not. Currently that is indeed "not much", meaning everything is basically automated - but keep an eye on the configuration files because things may change from time to time depending on the project.

For this reason, do keep a running `guard` in the background while you code in order to catch early failing builds and to prevent cluttering the build queue.



## Preparing for a new release:

1. Make sure the build is locally green :green_heart: (check locally, including `Brakeman`)
2. Update `lib/version.rb` to reflect the upcoming release
3. Check eager loading on `localhost` for possible conflicts with a simple `RAILS_ENV=production rails zeitwerk:check` (or `app:zeitwerk:check` for `goggles_db` or any other engine)

_Optional steps:_

4. Update the `TAG` environment value of your local `.env` file in case you need to create a container on `localhost`
5. Update the versioning used for the build cache in `.semaphore/semaphore.yml` (typically something like `bundle-X.YY-$(checksum Gemfile.lock yarn.lock)`) only if you need or want to force the usage of a brand new cache set up



## Available `docker-compose` scripts

Each project using containers has different `docker-compose.yml` script for the most common usage scenarios:

1. `dev`: _development_ on localhost. Uses (or builds) tagged images specified by
the local `.env` file.
2. `staging`: manually testing _staging_ on localhost. Uses (or builds) the `latest` images.
3. `prod`: manually testing _production_ on localhost. Uses (or builds) tagged images as `dev`.
4. `deploy_staging`: running _staging_ anywhere while using the `latest` images.
5. `deploy_prod`: running _production_ anywhere while using _tagged_ images specified by the local `.env` file.

The first 3 have context definition for building locally an image and obtaining the resulting composed service, while the latter 2 use available Docker images to run in their target environment.

Depending on the project, additional configuration files may be mapped onto the container to bespoke the setup for the running host. For instance, the `docker-compose.deploy_<ENV_SHORT_NAME>.yml` files for `goggles_main` add mapping for `config/environment/*.rb` in order to use host-specific versions of them.


## Environment conventions

| | `development` | `production` | `staging` | `test` |
| --- | --- | --- | --- | --- |
| _Assets type_ | uncached | cached & precompiled | cached & precompiled | uncached |
| _Usability_ | localhost-only | localhost & deploy-ready | localhost & deploy-ready | localhost & test-suite ready |
| _Versioning_ | tagged version | tagged version | latest version | latest version |
| _Rails DB_ | `goggles_development` | `goggles` | `goggles` | `goggles_test` |
| _app & DB Docker services_ | `main` | `main` | `main.staging` | / |
| | `api` | `api` | `api.staging` | / |
| | `goggles-db` | `goggles-db` | `goggles-db.staging` | / |
| _app & DB containers_ | `goggles-main.dev` | `goggles-main` | `goggles-main.staging` | / |
| | `goggles-api.dev` | `goggles-api` | `goggles-api.staging` | / |
| | `goggles-db.dev` | `goggles-db` | `goggles-db.staging` | / |
| _Docker ports_ | 8080 _(main)_ | 8080 _(main)_ | 9080 _(main)_ | / |
| | 8081 _(api)_ | 8081 _(api)_ | 9081 _(api)_ | / |
| | 33060 _(db)_ |33060 _(db)_ | 33070 _(db)_ | / |

- `production` & `staging` are designed to coexist & being run at the same time, pointint to different services and different volumes (although the DB has the same name, it's actually a different set of files).

- when run locally with Rails from a cloned project root all environments should be able to cohexist, with `production` & `staging` pointing to the same local DB.


## Deploy-like scenario: running any image using the custom docker-compose scripts

Aiming towards a _cold deploy_, or just for running any composed service locally without cloning any repo, you'll need to make all sensible data files accessible locally using the same volume mappings stored inside each `docker-compose.<ENV_SHORT_NAME>.yml` that you intend to use.

For `goggles_main`, the main sensible data files are the `.key`s, the `.env` and any available DB data dump.

Make sure to recreate the following structure on the running host:

```txt
 /home/deploy # (any custom deploy user will do)
         |
         |  # Needed for remote ssh auto-deploy run from the build pipeline:
         |- deploy_staging.sh
         |- deploy_prod.sh
         |
         +----- Projects
                   |
                   +------ goggles_deploy
                             |
                             |  # Needed for actual execution on localhost:
                             |- docker-compose.deploy_prod.yml
                             |- docker-compose.deploy_staging.yml
                             |- production.rb       # /app/config/environments/ bespoke version
                             |- staging.rb          # /app/config/environments/ bespoke version
                             |- .env                # stores running prod TAG & DB credentials
                             |- master-api.key      # goggles-api credentials key
                             |- master-main.key     # goggles-main credentials key
                             |- any extracted DB dump file when needed
                             |
                             +------ backups        # stores compressed DB dumps
                             +------ db.prod        # actual data files for production DB
                             +------ db.staging     # actual data files for staging DB
                             +------ log.prod       # production log files
                             |          +------ api # production API log files
                             |
                             +------ log.staging    # staging log files
                                        +------ api # staging API log files
```


---


## Available build configurations, divided by project:

### `goggles_db`

Isolated base engine & common gem, no container usage.

![GogglesDb CI pipeline](images/goggles_db_ci_pipeline.png)

- [Semaphore 1.0](https://semaphoreci.com/steveoro/goggles_db): dual stage legacy build configuration, w/ full test suite run in one single stage
- [Semaphore 2.0](https://steveoro.semaphoreci.com/projects/goggles_db): multi-staged build separated by testing context
  => auto-updates code coverage at the end

  => any tagged release on GitHub will yield another build, bearing the GitHub tag as parameter

- [CodeClimate.com](https://codeclimate.com/github/steveoro/goggles_db): code-coverage & maintainability build
- [CodeCov.io](https://codecov.io/gh/steveoro/goggles_db/): code-coverage & maintainability build
- [~Coveralls.io~](https://coveralls.io/github/steveoro/goggles_db): ~code-coverage build~ _(NO LONGER SUPPORTED)_
- [FOSSA](https://app.fossa.com/projects/git%2Bgithub.com%2Fsteveoro%2Fgoggles_db/refs/branch/master/e27ec0bc6a0ec8cfaee0a186b596a6bc60206bb4): license scan


---


### `goggles_api`

API service

![GogglesAPI CI pipeline](images/goggles_api_ci_pipeline.png)

- [Semaphore 2.0](https://steveoro.semaphoreci.com/projects/goggles_api): multi-staged build separated by testing context

  => auto-updates code coverage at the end

  => starts automated Docker build on `latest` when successful

  => any tagged release on GitHub will yield another build, bearing the GitHub tag as parameter

- [CodeClimate.com](https://codeclimate.com/github/steveoro/goggles_api): code-coverage & maintainability build
- [CodeCov.io](https://codecov.io/gh/steveoro/goggles_api/): code-coverage & maintainability build
- [~Coveralls.io~](https://coveralls.io/github/steveoro/goggles_api): ~code-coverage build~ _(NO LONGER SUPPORTED)_
- [Docker.org](https://hub.docker.com/repository/docker/steveoro/goggles-api): container build; version-tagged images updated upon GitHub release publication
- [FOSSA](https://app.fossa.com/projects/git%2Bgithub.com%2Fsteveoro%2Fgoggles_api/refs/branch/master/c4764ef6cd0cdcebf305c1365271baf725616626): license scan


---


### `goggles_main`

Full Continuous Delivery Pipeline, with auto-deploy on successful builds for both `staging` & `production` environment.

_Phases toward delivery:_

![GogglesMain CI Workflow](images/goggles_main_ci_workflow.png)


![GogglesMain CI pipeline](images/goggles_main_ci_pipeline.png)


Main front-end UI

- [Semaphore 2.0](https://steveoro.semaphoreci.com/projects/goggles_main): multi-staged build separated by testing context and job phases

  => Multiple Cucumber runs to tests different devices & display sizes

  => auto-updates code coverage at the end

  => starts automated Docker builds when successful

  => starts automated deployment after successful Docker builds

  => any tagged release on GitHub will yield another build, bearing the GitHub tag as parameter

- [CodeClimate.com](https://codeclimate.com/github/steveoro/goggles_main): code-coverage & maintainability build
- [CodeCov.io](https://codecov.io/gh/steveoro/goggles_main/): code-coverage & maintainability build
- [Docker.org](https://hub.docker.com/repository/docker/steveoro/goggles-main): container build; version-tagged images updated upon GitHub release publication
- [FOSSA](https://app.fossa.com/projects/git%2Bgithub.com%2Fsteveoro%2Fgoggles_main/refs/branch/main/2dbf8f13d242d0061a1eda5de55d354272471bbb): license scan


---


### HOW-TO: Trigger a _manual_ deployment

Starting directly from Semaphore UI for any completed build, scroll the build pipeline until the Deploy stage becomes visible.

Click on the "Deploy" button => click on "Promote now".

![GogglesMain manual deploy](images/manual_deploy_trigger.png)


---


### `goggles_chrono`

Chronometer sub-app for direct race timing recording, editing & upload. Isolated Engine mounted directly on `Main`.

- [Semaphore 2.0](#): multi-staged build separated by testing context and job phases

  => Multiple Cucumber runs to tests different devices & display sizes

  => auto-updates code coverage at the end

  => any tagged release on GitHub will yield another build, bearing the GitHub tag as parameter

- [CodeClimate.com](#): code-coverage & maintainability build
- [CodeCov.io](#): code-coverage & maintainability build
- [Docker.org](#): container build; version-tagged images updated upon GitHub release publication
- [FOSSA](#): license scan

_(WIP: :construction:)_


---


### `goggles_admin`

Admin UI, working stand-alone as a Docker container, interfacing directly to a server hosting the API container, runnable anywhere (typically: `localhost`).

- [Semaphore 2.0](#): multi-staged build separated by testing context and job phases

  => Multiple Cucumber runs to tests different devices & display sizes

  => auto-updates code coverage at the end

  => starts automated Docker builds when successful

  => any tagged release on GitHub will yield another build, bearing the GitHub tag as parameter

- [CodeClimate.com](#): code-coverage & maintainability build
- [CodeCov.io](#): code-coverage & maintainability build
- [Docker.org](#): container build; version-tagged images updated upon GitHub release publication
- [FOSSA](#): license scan

_(WIP: :construction:)_


---


## HOW-TO: CodeClimate test reporter

CodeClimate relies on a stand-alone binary utility to report the code coverage to the remote service.

The automated builds on Semaphore automatically take care of downloading & installing the utility, so these setup steps are not actually needed for your day-by-day usage.

1. Download the separate test-reporter binary from CodeClimate [here](https://docs.codeclimate.com/docs/configuring-test-coverage#locations-of-pre-built-binaries)

2. Assuming you're on Linux AMD64, the downloaded file should be `test-reporter-latest-linux-amd64`; make it executable and rename it to `cc-test-reporter`:

  ```bash
  $> mv test-reporter-latest-linux-amd64 cc-test-reporter
  $> chmod +x cc-test-reporter
  ```

3. Move the exe to `/usr/local/bin`:

  ```bash
  $> sudo mv cc-test-reporter /usr/local/bin
  ```

You are now able to run `cc-test-reporter` for any project that has an associated build on CodeClimate.

Before running the test suite:

```bash
$> cc-test-reporter before-build
```

Run all tests to recompute `/coverage`:

```bash
$> rspec
```

At the end of the test run, push the code coverage specifying both the format & the destination TOKEN for the project:

```bash
$> cc-test-reporter format-coverage -t simplecov
$> cc-test-reporter upload-coverage -r <YOUR_CODECLIMATE_REPO_TOKEN>
```
Steve has a convenient `send_coverage.sh` Bash script that updates the coverage from localhost for any project. Ask him one copy, in case you are interested.
