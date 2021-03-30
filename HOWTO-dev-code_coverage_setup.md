# HOW-TO: code coverage & build setup

## References

- [CodeClimate.com docs: configuring test coverage](https://docs.codeclimate.com/docs/configuring-test-coverage)
- [CodeCov.io docs](https://docs.codecov.io/docs)

Each sub-project includes several builds configurations, depending on scope and target; each build is composed of different steps, the majority of which start automatically as soon as the changes are pushed back to the repository.

Some additional or redundant build checks can be run from localhost or invoked manually, such as most of the linters used, the documentation scans by [Inch](https://github.com/rrrene/inch) or the license scan results from [FOSSA](https://docs.fossa.com/docs).

Regarding code linters & documentation scans, each project as a dedicated `Guardfile` that should take care of everything else the builds occurring on code push do not.

(So, do keep a running `guard` in the background while you code.)


## Available build configurations divided by project:

### `goggles_db`

Isolated base engine & common gem, no container usage.

![GogglesDb CI pipeline](images/goggles_db_ci_pipeline.png)

- [Semaphore 1.0](https://semaphoreci.com/steveoro/goggles_db): dual stage legacy build configuration, w/ full test suite run in one single stage
- [Semaphore 2.0](https://steveoro.semaphoreci.com/projects/goggles_db): multi-staged build separated by testing context
  => auto-updates code coverage at the end
- [CodeClimate.com](https://codeclimate.com/github/steveoro/goggles_db): code-coverage & maintainability build
- [CodeCov.io](https://codecov.io/gh/steveoro/goggles_db/): code-coverage & maintainability build
- [~Coveralls.io~](https://coveralls.io/github/steveoro/goggles_db): ~code-coverage build~ _(NO LONGER SUPPORTED)_
- [FOSSA](https://app.fossa.com/projects/git%2Bgithub.com%2Fsteveoro%2Fgoggles_db/refs/branch/master/e27ec0bc6a0ec8cfaee0a186b596a6bc60206bb4): license scan



### `goggles_api`

API service

![GogglesAPI CI pipeline](images/goggles_api_ci_pipeline.png)

- [Semaphore 2.0](https://steveoro.semaphoreci.com/projects/goggles_api): multi-staged build separated by testing context

  => auto-updates code coverage at the end

  => starts automated Docker build on `latest` when successful

- [CodeClimate.com](https://codeclimate.com/github/steveoro/goggles_api): code-coverage & maintainability build
- [CodeCov.io](https://codecov.io/gh/steveoro/goggles_api/): code-coverage & maintainability build
- [~Coveralls.io~](https://coveralls.io/github/steveoro/goggles_api): ~code-coverage build~ _(NO LONGER SUPPORTED)_
- [Docker.org](https://hub.docker.com/repository/docker/steveoro/goggles-api): container build; version-tagged images updated upon GitHub release publication
- [FOSSA](https://app.fossa.com/projects/git%2Bgithub.com%2Fsteveoro%2Fgoggles_api/refs/branch/master/c4764ef6cd0cdcebf305c1365271baf725616626): license scan


### `goggles_main`

![GogglesMain CI pipeline](images/goggles_main_ci_pipeline.png)

Main front-end UI

- [Semaphore 2.0](https://steveoro.semaphoreci.com/projects/goggles_main): multi-staged build separated by testing context

  => Multiple Cucumber runs to tests different devices & display sizes

  => auto-updates code coverage at the end

  => starts automated Docker build on `latest` when successful

- [CodeClimate.com](https://codeclimate.com/github/steveoro/goggles_main): code-coverage & maintainability build
- [CodeCov.io](https://codecov.io/gh/steveoro/goggles_main/): code-coverage & maintainability build
- [Docker.org](https://hub.docker.com/repository/docker/steveoro/goggles-main): container build; version-tagged images updated upon GitHub release publication
- [FOSSA](https://app.fossa.com/projects/git%2Bgithub.com%2Fsteveoro%2Fgoggles_main/refs/branch/main/2dbf8f13d242d0061a1eda5de55d354272471bbb): license scan


### `goggles_admin`

Admin UI

TODO


### `goggles_chrono`

Chrono app for direct timing upload

TODO


- - -


## CodeClimate test reporter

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
