# HOWTO: Maintenance Mode toggle

Goggles has two types of "Maintenance mode":

- _"static" or "physical" maintenance:_ the app & its services are replaced by a static site and can be safely turned off or worked upon;

- _"dynamic" or "logical" maintenance:_ a setting flag makes both the API & the main front-end cease accepting requests (with the exception of some admin-only calls); all front-end URLs are redirected to the maintenance page.

## "Dynamic" maintenance mode

Toggle maintenance from the Rails console with:

```ruby
> GogglesDb::AppParameter.maintenance = true

# Check maintenance mode:
> GogglesDb::AppParameter.maintenance?
```

Or use the rake task when working on `localhost`:

```bash
> rails mainenenance:on

# Toggle off with:
> rails mainenenance:off
```

When targeting the remote `host`, specify the correct deploy _stage_ and use the analogous Capistrano task.

For instance, in `production`:

```bash
> cap production mainenenance:on

# Toggle off with:
> cap production mainenenance:off
```


---


## "Static" maintenance mode

Toggle on the static maintenance site on the remote `host` using the dedicated Capistrano task `maintenance:site`.

Specify the correct deploy _stage_. For instance, in `production`:

```bash
# Toggle on with:
> cap production mainenenance:site
# Or:
> cap production mainenenance:site[on]

# Toggle off with:
> cap production mainenenance:site[off]
```

The above is the high-level equivalent of:

```bash
# Turning static site on:
$> sudo a2dissite goggles-prod goggles-prod-le-ssl
$> sudo a2ensite maintenance maintenance-le-ssl
$> sudo systemctl restart apache2

# Turning static site off:
$> sudo a2dissite maintenance maintenance-le-ssl
$> sudo a2ensite goggles-prod goggles-prod-le-ssl
$> sudo systemctl restart apache2
```
