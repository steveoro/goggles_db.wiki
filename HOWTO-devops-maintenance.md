# HOWTO: MAINTENANCE Mode toggle

"Maintenance mode" affects a single environment linked to an instance of GogglesDb and can be toggled directly from a Rails console with:

```ruby
> GogglesDb::AppParameter.maintenance = true
```

Maintenance mode toggled this way will simply re-direct any UI or front-end request to a single view displaying an 'end_date' message for the maintenance to end.

Maintenance mode is NOT toggled off by default when the time & date are reached, the message is just there for user information.


## Toggling Maintenance using the rake task:

:construction:

_**WHAT FOLLOWS IS OUTDATED**_

_(See `lib/tasks/local_deploy.rb`, `#build:maintenance`)_


### (Manual) Maintenance mode **ON**:

Toggle maintenance mode using a default +2h `end_date` message:

```bash
$> ROLES=app cap ocean remote:maintenance_on
```

Toggle maintenance mode with a custom `end_date` message:

```bash
$> ROLES=app cap ocean remote:rake
```

_(wait for console prompt)_

```bash
> RAILS_ENV=production build:maintenance end_date="2015-03-26 08:00"
```


* * *


### (Manual) Maintenance mode **OFF**:

Un-toggle maintenance mode:

```bash
$> ROLES=app cap ocean remote:maintenance_off
```

Alternatively:

```bash
$> ROLES=app cap ocean remote:rake
```

_(wait for console prompt)_

```bash
> RAILS_ENV=production build:maintenance mode=0
```
