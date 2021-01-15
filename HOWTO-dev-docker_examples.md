# HOW-TO: Docker: command examples

## References

- [Docker docs, Dockerfile reference](https://docs.docker.com/engine/reference/builder/)
- [Dockerizing a Rails app](https://iridakos.com/programming/2019/04/07/dockerizing-a-rails-application)
- [Dockerizing a Rails application](https://semaphoreci.com/community/tutorials/dockerizing-a-ruby-on-rails-application)


## Example: run & use MongoDB, without installing anything beside Docker

Check which Docker images are available on your localhost:

```bash
$ docker images
REPOSITORY           TAG                 IMAGE ID            CREATED             SIZE
mongo                4.2.6               3f3daf863757        4 weeks ago         388MB
[...other images...]

```

With `docker pull mongo:4.2.6` you can pull the image from the official repository if you haven't done it before, or leave it up to `run` to pull it for you automatically when not found.

You can run the container in foreground, with `docker run mongo` (and then exit with CTRL-c), or you can run in detached mode with the `-d` parameter.

Let's go with the detached mode for now. The resulting container won't be named unless you name it with a `--name` parameter. We'll add also a `--rm` parameter to erase the newly temporary container that we're going to instantiate and use:

```bash
$ docker run -d --rm --name new_temp_mongo mongo:4.2.6
```

Let's see the running containers with `ps`:

```bash
$ docker ps
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS               NAMES
feee2bca7d38        mongo:4.2.6         "docker-entrypoint.s…"   7 seconds ago       Up 4 seconds        27017/tcp           new_temp_mongo
```

The resulting container is isolated from the rest of the world. The list above says it's been using its own standard 27017 port on its internal network, but we cannot connect to it from the outside.

Nevertheless, we can go _inside it_ by running an interactive command, a bash shell, in the container like this:

```bash
$ docker exec -it new_temp_mongo bash
root@feee2bca7d38:/# ls -l
total 188
drwxr-xr-x  57 root root   4096 May 29 16:13 ./
drwxr-xr-x  57 root root   4096 May 29 16:13 ../
-rwxr-xr-x   1 root root      0 May 29 16:13 .dockerenv*
drwxr-xr-x   2 root root   4096 Apr  3 17:14 bin/
drwxr-xr-x   2 root root   4096 Apr 24  2018 boot/

[...]

root@feee2bca7d38:/# mongo
MongoDB shell version v4.2.6
connecting to: mongodb://127.0.0.1:27017/?compressors=disabled&gssapiServiceName=mongodb
Implicit session: session { "id" : UUID("9826b573-2138-4fd6-af9c-0b828dcd6dce") }
MongoDB server version: 4.2.6

[...]

> show dbs
admin   0.000GB
config  0.000GB
local   0.000GB
>
```

(CTRL-c to exit from `mongo` CLI; then `exit` from shell to terminate the run cycle for `new_temp_mongo`.)

Containers are accessed by default as `root`. If you need to execute a command as a specific user, add the `--user` parameter to the `run` command.

You can make the container accessible _from the outside_ by mapping any of its available ports (or any other required resource, even volumes or whole networks) with their corresponding "outside" counterpart. For instance, this:

```bash
$ docker run -d -p 27017-27019:27017-27019 --rm --name new_temp_mongo mongo:4.2.6
```

...Will make the same "throwaway" container as before, but we'll be able to connect to it from our localhost mongo client (assuming we have installed one).

To stop this detached container, you'll have to `docker stop new_temp_mongo` when you're done. Being temporary (due to `--rm`), it will kill itself after gracefully stopping.

Another thing to take into consideration is the serialization of data.

A running Container comes from an immutable image and is basically "stateless". Something like a database needs obviously an external data volume to store & serialize its modified data.

Thus, extending further the above example, we could use the `-v` switch to mount an external volume path and map it to a corresponding internal path (the DB path used by the Mongo default installation), resulting in something like this:

```bash
$ docker run -d -p 27017:27017 -rm -v /home/my_user/my_projects/my_data_folder:/data/db --name new_temp_mongo mongo:4.2.6
```

You'll get a `new_temp_mongo` accessible _and usable_ MongoDB service installed on your machine, with a dedicated local folder for data backup.

Furthermore, this same example could be converted and adapted for any other database, like Postgresql, MySQL or anything else you may need to check out without actually installing it to your machine.

Cool stuff! :+1:


---


## Example: a convoluted hello world example in Ruby

Without installing neither the correct Ruby version or RVM to handle it, we can have a container output to the console a message from a Ruby 2.6 command-line eval, like this:

```bash
$ docker run --rm ruby:2.6 ruby -e "puts :hello_world_from_inside_container_says_robot.to_s.upcase"
```

It will take some time. Docker will search locally for the correct image and download it if missing. Then it will build the container, run it and finally we'll get the output we wanted:

```bash
Unable to find image 'ruby:2.6' locally
2.6: Pulling from library/ruby
376057ac6fa1: Pull complete
5a63a0a859d8: Pull complete
496548a8c952: Pull complete
2adae3950d4d: Pull complete
0ed5a9824906: Pull complete
8d134d749716: Pull complete
174d855079b8: Pull complete
a749489e9ce3: Pull complete
Digest: sha256:52e79c94047cca437572c635e5216afb1675d243d3411c42dc73d8c11c4340b5
Status: Downloaded newer image for ruby:2.6
HELLO_WORLD_FROM_INSIDE_CONTAINER_SAYS_ROBOT
```

The "throwaway" container just created will stop at the end of the command execution and kill itself, but the factory image will remain.

You'll see the `ruby` image tagged with `2.6` appear in your `docker images` list.
To remove an unused image, simply do a `docker rmi image_name` and you'll be done.


---


## Specific in-depth examples & step-by-step How-Tos:

Given the growth & size that this sub-chapter has reached over time, its content has been split into these dedicated pages:

- [Docker usage for Goggles API & DB](HOWTO-dev-docker_usage_for_GogglesApi.md): .
- [Docker usage for Goggles main app](HOWTO-dev-docker_usage_for_GogglesMain.md): WIP :construction:
- [Docker usage for Goggles admin app](HOWTO-dev-docker_usage_for_GogglesAdmin.md): WIP :construction:
