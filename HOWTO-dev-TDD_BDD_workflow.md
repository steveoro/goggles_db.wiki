# HOW-TO: TDD / BDD work-flow

Use [RSpec](http://rspec.info/documentation/) as main testing framework

Use [Cucumber](https://docs.cucumber.io/) & [Capybara](https://github.com/teamcapybara/capybara) for feature & front-end specs.

Use [Rubocop](https://github.com/rubocop-hq/rubocop) is used to check and to enforce a minimum quality in coding style (it does a basic static analysis of the Ruby code).

Installation for these _gems_ is bundle-driven; so, as long as the project directory is cloned, the bundle is updated, with a possible Rails pre-loader running in the background (either [Zeus](https://github.com/burke/zeus) for Rails <5 or [Spring](https://github.com/rails/spring)), all specs should result executable as well as anything else.

Having a Rails preloader with even a basic [Guard](https://github.com/guard/guard#readme) installation allows you to test & run continuously while writing the specs and its associated code.

The preloader loads all the development & test environment to speed-up the execution of any rails & rake command.

[Guard](https://github.com/guard/guard#readme) simply watches for file modifications under the directories for which is told to watch for and immediately launches the corresponding test whenever that file changes (by being saved).

The specs are run by Guard inside the preloaded environment and chosen according to Regular Expressions matching the file name and its directory structure.

The paths that have to be watched can be specified inside the `Guardfile`, which should be placed in the project root.

Refer to [Guard & Zeus/Spring setup and usage](HOWTO-dev-Guard_Zeus_Spring) for more info.

The typical _development flow_ should be something like:

1. Write the specs describing _the code you wish you had_.
2. See the specs fail in the _Guard_ console (running as soon as you hit "save file").
3. Write the code to make the specs pass.
4. Goto (1) until "profit". :smile:


## Step-by-step best-practice workflow on an already configured machine

0. _(make sure the DB server is up and running, when in doubt)_
1. Open another console and `cd` to the project root.
2. Wait for the bundle to update/check itself (if bundle gets run automatically).
3. When in doubt, type a `rvm list gemsets` to verify that the gemset currently being used is the correct one.
4. Launch `zeus start` or `spring start` (depending on what you're using) and leave that console open. (For _Spring_ you can actually use the same console for running also _Guard_.)
5. Open another console tab in the same directory (typically, `CTRL-SHIFT-T` for a new Tab); type a `cd .` so that [`rvm`](HOWTO-dev-RVM) is forced to set again the Gemset used.
6. Launch `guard` and leave the console open.
7. Open and setup another console in the same project directory, ready to accept any rake task that you may need to execute.
8. Start coding with your favorite editor. :construction_worker:

Refer also to [Dev environment setup details](HOWTO-dev-generic_dev_environment) & [Best practices](HOWTO-dev-best_practices) in order to improve your development effectiveness.
