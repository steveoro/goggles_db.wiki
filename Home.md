_Note: :arrow_right: this WiKi refers to framework versions **v7+** and above_

# Index

- [Birds-eye view of the framework](#) :construction:
- [DB main entities and structure](#) :construction:


Goggles framework Wiki components:
- [DB engine README](https://github.com/steveoro/goggles_db#readme)
- [API app README](https://github.com/steveoro/goggles_api#readme)
- [Main app README](https://github.com/steveoro/goggles_main#readme) :construction:
- [Admin app README](#) :construction:
- [Chrono app README](#) :construction:
- [Import app README](#) :construction:

Legacy apps:
- [Main app README](https://github.com/steveoro/goggles#readme)
- [Admin app README](https://github.com/steveoro/goggles_admin#readme)



## Dev HOW-TOs & tutorials:

_(:link: = external links)_

- [generic Dev environment setup](HOWTO-dev-generic_dev_environment)
- [RVM](HOWTO-dev-RVM)
- [Rbenv](HOWTO-dev-Rbenv), alternative to RVM
- [install & configure Guard & Spring or Zeus](HOWTO-dev-Guard_Zeus_Spring)
- [Git usage and references](HOWTO-dev-git)
- [Git LFS: how to manage large files with Git](HOWTO-dev-git_lfs)
- [Bundle & gemset update](HOWTO-dev-bundle_and_gemset_update), relative to an Engine that includes large files using GIT-LFS


### Webpacker, EM6 & Rails 6

- [GoRails tutorial: how to include Bootstrap 4 into a new Rails 6 project](https://gorails.com/episodes/how-to-use-bootstrap-with-webpack-and-rails) :video: :link:
- Posts about including jQuery in a Rails 6 project:
  - [Blog post: adding jQuery to Rails 6 WebPacker](https://millarian.com/rails/adding-jquery-to-rails6-webpacker/) :link:
  - [StackOverflow post about Bootstrap JS functions not loading in Rails 6/Webpacker](https://stackoverflow.com/questions/58195417/bootstrap-js-functions-not-loading-in-rails-6-webpacker) :link:
  - [Goggle Developers blog - web fundamentals: add touch support to your site](https://developers.google.com/web/fundamentals/design-and-ux/input/touch) :link:


### StimulusJS

- [StimulusJS handbook](https://stimulus.hotwire.dev/handbook/origin) :link:
- [StimulusJS reference](https://stimulus.hotwire.dev/reference/controllers) :link:
- [How to add StimulusJS to a Rails 6 app](https://medium.com/better-programming/how-to-add-stimulus-js-to-a-rails-6-application-4201837785f9) :link: _(may be not well updated or slightly wrong for current versions)_


### Generic Best-practices

- [TDD/BDD work-flow](HOWTO-dev-TDD_BDD_workflow)
- [Generic development best practices](HOWTO-dev-best_practices)
- [Blog post: Tidy Views and Beyond with Decorators](https://thoughtbot.com/blog/tidy-views-and-beyond-with-decorators) :link:


### Debugging & tests

- [Debugging Cucumber/Capybara with Selenium driver](HOWTO-dev-debug_Cucumber_with_Selenium_misc)
- [Cucumber: same feature, multiple runs](HOWTO-dev-Cucumber_multiple_feature_runs)


### Goggles-specific

- [Goggles credentials: management and creation](HOWTO-dev-Goggles_credentials)
- [Build Pipeline setup](HOWTO-devops-build_pipeline_setup): full spec suite check with code coverage & auto-deploy for Continuous Delivery


### Docker
- Part 1: [intro & basic concepts](HOWTO-dev-docker_intro)
- Part 2: [setup & useful commands](HOWTO-dev-docker_setup)
- Part 3: [docker-compose](HOWTO-dev-docker_compose)
- [misc examples](HOWTO-dev-docker_examples)
- [Blog: Docker ARG, ENV and .env - a Complete Guide](https://vsupalov.com/docker-arg-env-variable-guide/) :link:
- [Blog: Access Private Repositories from Your Dockerfile Without Leaving Behind Your SSH Keys](https://vsupalov.com/build-docker-image-clone-private-repo-ssh-key/) :link:
- [Blog: Access Private Repositories from Your Dockerfile Without Leaving Behind Your SSH Keys](https://vsupalov.com/build-docker-image-clone-private-repo-ssh-key/) :link:
- [Blog: Deploying Rails 6 Assets with Docker and Kubernetes](https://blog.cloud66.com/deploying-rails-6-assets-with-docker/) :link:

- [GogglesAPI: Docker usage](HOWTO-dev-docker_usage_for_GogglesApi): GogglesApi as reference implementation _(in-depth guide)_
- [GogglesMain: Docker usage](#): WIP :construction:
- [GogglesAdmin: Docker usage](#): WIP :construction:
- [GogglesChrono: Docker usage](#): WIP :construction:


### Maintenance:

- _Main client web-app_
    - [Maintenance mode toggle](HOWTO-devops-maintenance) *OUTDATED* :construction:

- _API service_
    - :construction:

- _Data-import service_
    - :construction:

- _Admin service_
    - :construction:


## DevOps HOW-TOs:

- [Crontab setup](HOWTO-devops-crontab)
- [SSH keys setup](HOWTO-devops-ssh_keys)
- [SSL certificate setup](HOWTO-devops-SSL_server_setup)
- [Semi-manual or in-depth log analysis](HOWTO-devops-log_analysis)
- [Generic Logging & monitoring](HOWTO-devops-logging_and_monitoring) WIP :construction:
- [Apache2 protected content behind login wall](HOWTO-devops-Apache2_password_protect)
- [Apache2 as a reverse proxy for containers](HOWTO-devops-Apache2_reverse_proxy_for_containers)



## Misc / additional topics:

- [nvm & NodeJS setup](HOWTO-dev-misc-node_setup)
- [yarn setup](HOWTO-dev-misc-yarn_setup)
