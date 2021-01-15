# HOWTO: DevOps: setup a quick mock-up server to test API responses

- [20180905, Steve A.] ves. 1.0


## References:

- [DuckRails Wiki](https://github.com/iridakos/duckrails/wiki/What-is-DuckRails%3F)
- [Setup DuckRails via Docker](https://github.com/iridakos/duckrails/wiki/Setup-DuckRails-via-Docker)


## Quick recap:

Setting up a Docker image is quicker than cloning locally the repo and start the app in some cases.

Assuming we're using Ubuntu 18, use Aptitude to install a Docker server, or refer to the Docker setup page in this WiKi.

Download the latest version of the image:

```bash
  $> sudo docker pull iridakos/duckrails
```

Run the image in a dedicated Bash console:

```bash
  $> sudo docker run -p <your_port>:80 -v <volume_name>:/opt/duckrails/db iridakos/duckrails:latest
```

...Where `your_port` is the local port for the application (i.e. 4000 or something like that); `volume_name` is the constant name that have to be re-used each time in order not to loose any changes (i.e.: "your_project_name").

Typical example:

```bash
  $> sudo docker run -p 4000:80 -v goggles_api.vol:/opt/duckrails/db iridakos/duckrails:latest
```

This will create a new container based on `duckrails:latest`, mounting the local folder `goggles_api.vol` as data serialization for DuckRails' DB, where the mocked-up endpoints are stored.

Check-out the DuckRails Wiki (["How to create mocks"](https://github.com/iridakos/duckrails/wiki/Creating-mocks)) referenced above for info on how to create a mocked-up service endpoint.

_(You'll just need a bunch of routes stored in its data-entry UI, using the typical syntax `/path/to/enpoint/:variable_or_id/additional_path/other_id:`, together with its associated mocked-up response text.)

The resulting endpoint will be accessible on the port published by the `docker run` command ("4000" in the example above).
