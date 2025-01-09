_:arrow_right: this WiKi refers to framework versions **v7+** and above_

_(:link: = external links)_

# Index


## Project overview

- [Framework architecture](HOWTO-prj-framework_architecture) birds-eye view
- [DB structure overview](HOWTO-prj-DB_overview) :construction:
- [Continuous Delivery Build Pipeline setup](HOWTO-devops-build_pipeline_setup): full spec suite run with code coverage & auto-deploy
- [Goggles credentials: management and creation](HOWTO-dev-Goggles_credentials)


### Goggles framework components
- [DB engine](https://github.com/steveoro/goggles_db#readme)
- [API app](https://github.com/steveoro/goggles_api#readme)
- [Main app](https://github.com/steveoro/goggles_main#readme)
- ~Chrono sub-app~ _(moved into `goggles_main`)_
- [Admin app](https://github.com/steveoro/goggles_admin2#readme) :construction:


### Usage as Docker containers
- [GogglesMain Docker usage](HOWTO-dev-docker_usage_for_GogglesMain): GogglesMain as reference implementation _(overall / birds-eye look)_
- [GogglesAPI Docker usage](HOWTO-dev-docker_usage_for_GogglesApi): GogglesApi as reference implementation _(in-depth guide)_
- [GogglesAdmin Docker usage](#): WIP :construction:


---


## Best-practices

- [TDD/BDD work-flow](HOWTO-dev-TDD_BDD_workflow)
- [Generic development best practices](HOWTO-dev-best_practices)
- [More in-depth coding & testing best practices](HOWTO-dev-in_depth_best_practices), with design patterns and tips (it applies well to other languages)
- [Blog post: Tidy Views and Beyond with Decorators](https://thoughtbot.com/blog/tidy-views-and-beyond-with-decorators) :link:


## Dev-specific

- [generic Dev environment setup](HOWTO-dev-generic_dev_environment)
- [RVM](HOWTO-dev-RVM)
- [Rbenv](HOWTO-dev-Rbenv) (alternative to RVM)
- [install & configure Guard & Spring or Zeus](HOWTO-dev-Guard_Zeus_Spring)
- [Git usage and references](HOWTO-dev-git)
- [Git LFS: how to manage large files with Git](HOWTO-dev-git_lfs)
- [Bundle & gemset update](HOWTO-dev-bundle_and_gemset_update), relative to an Engine that includes large files using GIT-LFS


## Debugging & tests

- [Debugging Cucumber/Capybara with Selenium driver](HOWTO-dev-debug_Cucumber_with_Selenium_misc)
- [Cucumber: same feature, multiple runs](HOWTO-dev-Cucumber_multiple_feature_runs)
- [Setup a quick Mock-up API server for testing responses](HOWTO-devops-setup_quick_api_mockup_server)


## DevOps

### Maintenance

- [Maintenance mode](HOWTO-devops-maintenance)
- [Capistrano supporting tasks](HOWTO-devops-capistrano_tasks)
- [Do a "DB rebuild from dump" manually, step-by-step](HOWTO-devops-manual_rebuild_from_dump_steps.)


### Misc

_General WiKi pages about specific topics._

- [set-up/compile RVM Ruby with OpenSSL depending on version](HOWTO-devops-rvm_openssl_issue) for latest Ubuntu versions
- [SSH keys setup](HOWTO-devops-ssh_keys)
- [SSL certificate setup](HOWTO-devops-SSL_server_setup)
- [Logrotate setup](HOWTO-devops-logrotate)
- [Crontab setup](HOWTO-devops-crontab)
- [Monit "generic" setup](HOWTO-devops-monit)
- [Semi-manual or in-depth log analysis](HOWTO-devops-log_analysis)
- [Apache2 protected content behind login wall](HOWTO-devops-Apache2_password_protect)
- [Apache2 as a reverse proxy for containers](HOWTO-devops-Apache2_reverse_proxy_for_containers)
- [Dev-containers intro & setup](HOWTO-devops-dev_containers)


### Cold-Deploy Server set-up

_Step-by-step scripted procedure towards a Cold-deploy Server setup, divided in chapters._

1. [Goal architecture and key gotchas](HOWTO-coldsetup-01_intro_and_gotchas)
2. [Initial baremetal setup](HOWTO-coldsetup-02_baremetal) with dedicated user & Web server installation
3. [Docker & docker-compose installation](HOWTO-coldsetup-03_docker)
4. [DB setup](HOWTO-coldsetup-04_db)
5. [Reverse Proxy setup](HOWTO-coldsetup-05_reverse_proxy) with Basic Auth for staging
6. [Internal Mail Server setup](HOWTO-coldsetup-06_mail_server)
7. [Mail encryption and additional DNS record setup](HOWTO-coldsetup-07_mail_encryption_and_dns_records)
8. [Connecting running containers to the MTA (Postfix)](HOWTO-coldsetup-08_mta_container_link)
9. [Monit setup](HOWTO-coldsetup-09_monit)
10. [Extras: manual intervention examples](HOWTO-coldsetup-10_extras)


---


## Knowledge base

_Store here any additional, relevant & useful article or blog post link._


### Docker
- Part 1: [intro & basic concepts](HOWTO-dev-docker_intro)
- Part 2: [setup & useful commands](HOWTO-dev-docker_setup)
- Part 3: [docker-compose](HOWTO-dev-docker_compose)
- [misc examples](HOWTO-dev-docker_examples)
- [Blog: Docker ARG, ENV and .env - a Complete Guide](https://vsupalov.com/docker-arg-env-variable-guide/) :link:
- [Blog: Access Private Repositories from Your Dockerfile Without Leaving Behind Your SSH Keys](https://vsupalov.com/build-docker-image-clone-private-repo-ssh-key/) :link:
- [Blog: Access Private Repositories from Your Dockerfile Without Leaving Behind Your SSH Keys](https://vsupalov.com/build-docker-image-clone-private-repo-ssh-key/) :link:
- [Blog: Deploying Rails 6 Assets with Docker and Kubernetes](https://blog.cloud66.com/deploying-rails-6-assets-with-docker/) :link:


### Webpacker, EM6 & Rails 6

- [GoRails tutorial: how to include Bootstrap 4 into a new Rails 6 project](https://gorails.com/episodes/how-to-use-bootstrap-with-webpack-and-rails) :video: :link:
- [Upgrading Webpacker](https://github.com/rails/Webpacker#upgrading) :link:

- Posts about including jQuery in a Rails 6 project:
  - [Blog post: adding jQuery to Rails 6 WebPacker](https://millarian.com/rails/adding-jquery-to-rails6-webpacker/) :link:
  - [StackOverflow post about Bootstrap JS functions not loading in Rails 6/Webpacker](https://stackoverflow.com/questions/58195417/bootstrap-js-functions-not-loading-in-rails-6-webpacker) :link:
  - [Goggle Developers blog - web fundamentals: add touch support to your site](https://developers.google.com/web/fundamentals/design-and-ux/input/touch) :link:

- Using Webpacker in a Rails Engine:
  - [Blog post: sharing assets using Engines](https://phrase.com/blog/posts/sharing-assets-between-rails/) :link:
  - [Webpacker v.5 docs about configuring and using Webpacker inside Rails Engines](https://github.com/rails/webpacker/blob/5-x-stable/docs/engines.md) :link:
  - [Blog post: using Webpacker in Rails Engines](http://ben.vandgrift.com/posts/rails-engine-webpacker-1/) :link:
  - [Blog post: bending Webpacker into Rails Engines](https://www.garytaylor.blog/2020/04/23/bending-webpack-into-rails-engines/) :link:


### Misc

- [nvm & NodeJS setup](HOWTO-dev-misc-node_setup)
- [yarn setup](HOWTO-dev-misc-yarn_setup)


### StimulusJS

- [StimulusJS handbook](https://stimulus.hotwire.dev/handbook/origin) :link:
- [StimulusJS reference](https://stimulus.hotwire.dev/reference/controllers) :link:
- [How to add StimulusJS to a Rails 6 app](https://medium.com/better-programming/how-to-add-stimulus-js-to-a-rails-6-application-4201837785f9) :link: _(may be not well updated or slightly wrong for current versions)_
