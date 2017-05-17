ERES3 - Docker images and Docker 101
------------------------------------

ERES3 project contains multiple Dockerfiles, ready to use to rebuild the entire infrastructure and simulate production-like behavior. There is a lot to do docker-wise, so to avoid sudoing all the time, I recommend switching to root account for a while.

Before doing anything, make sure (on Linux) that Docker daemon is running. If not, start it through systemd:

```
systemctl start docker
```

## Toolbox

Below is a list of most needed Docker commands, which will be used below or which can be used to see what's going on and debug your configuration.

### Building/running
* `docker build -t <tag> .` - builds an image for specified directory with Dockerfile (note the dot at the end). Adds a tag to image with `-t` option - it's not necessary, but it will make your life easier later on.
* `docker network create <name> --subnet=...` - create a new Docker network with specified name and subnet.
* `docker run <image>` - run a built image inside a container. `<image>` can be either a hash, or a tag provided in `docker build` command. Run has a lot of useful options, so here are the most needed ones:
  * `-d` - detach from image. Thanks to that we will get our console back immediately and be able to do more stuff. Useful in all images, which start and should go to background. If you want to see live stream from your logs, do **not** use this option.
  * `--net=...` - attach container to already created network.
  * `--ip=...` - give this container a specific IP address in a network.
  * `--name=...` - name this container. Makes your life easier as `-t` option in `docker build`.

### Listing

* `docker images` - list built/downloaded images.
* `docker ps` - list running containers. Add `-a` option to list every container ever created (including stopped ones).
* `docker logs <container>` - print logs from detached container. Useful to look up what is happening on different containers.

### Container management

* `docker start <container>` - start a container. `<container>` can be a hash, or a name provided through `--name` in `docker run`.
* `docker stop <container>` - gracefully ask a container to stop. After 10 seconds kills a container automatically. Corresponds to just calling `kill <pid>` on Linux.
* `docker kill <contrainer>` - kill a container.  Corresponds to `kill -9 <pid>` on Linux.

### Cleaning

* `docker rmi <image>` - remove a built image.
* `docker rm <container>` - remove a stopped container.
* `docker network rm <network>` - remove a network.

## Production environment

The entire production environment is best built from the bottom to top. So, the best order would be `db -> backend -> frontend`.

All these images require a network to be attached to. This way it will be much easier for us to manage the devices, especially by giving them predetermined IP addresses in a network. Below commands will assume, that our ERES3 dev network is in 192.168.103.0/24 subnet and will call `eres3-network`. Create a network by calling:

```
docker network create eres3-network --subnet=192.168.103.0/24
```

Thanks to this network, we do not have to expose any ports from the container to the outside. Docker will create a new network interface for us and all our containers can be accessed through it.

### DB image

DB image is kept in `src/db`. It's main purpose is to provide mysql-cluster with needed configuration files and initialization script for the database.

Navigate to `src/db` and build the image:

```
docker build -t eres3-dbcluster .
```

After a while an image called *eres3-dbcluster* will be built. It is important to keep this name, as further scripts use it to run NDB/SQL nodes.

Because DB structure has most elements, there is a script to build and clean the entire structure called `build-db.sh` and `clean-db.sh`. Launch `build-db.sh` on host to produce a ready-to-use NDB cluster with already preinitialized database. `build-db.sh` will then:
* Create management nodes *man1.ndb* and *man2.ndb*
* Create data nodes *data1.ndb* and *data2.ndb*
* Create an initialization SQL node *datainit*, which will be run with custom `mysql-init.sh` command. The script resides in repository in src/db directory and is copied to Docker image for this exact purpose. If database needs any more steps for initialization, this is the best place to do it.
* After successful initialization, node *datainit* is removed and two SQL nodes *node1.ndb* and *node2.ndb* are created.

Nodes are separated onto following IP ranges:
* Management nodes go to `201-210` range
* Data nodes go to `211-220` range
* SQL nodes go from `221` range onward

### Backend image

Backend image is kept in `src/backend`. Build it like a database image, but with different tag. Example:

```
docker build -t eres3-backend .
```

After building, create the container based on eres3-backend image and attach it to a DB network:

```
docker run -d --net=eres3-network --ip=192.168.103.101 --name=backend1 eres3-backend
```

After this the image will start. If you want to see what's happening inside backend, use `docker logs`:

```
docker logs backend1
```

### Frontend image

Same as backend image, frontend can be built and run with a set of standard commands after navigating to `src/frontend`:

```
docker build -t eres3-frontend .
docker run -d --net=eres3-network --ip=192.168.103.2 --name=frontend1 eres3-frontend
```