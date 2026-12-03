# Learn Docker

## Install Docker

### Docker Desktop

[MacOS](https://docs.docker.com/desktop/setup/install/mac-install/)
[Linux](https://docs.docker.com/desktop/setup/install/linux/)
[Windows](https://docs.docker.com/desktop/setup/install/windows-install/)

```sh
docker version
```

### Docker Hub

```sh
docker login
```

## Containers

### Images

```sh
docker pull docker/getting-started
docker images
```

### Run a container

_docker run -d -p hostport:containerport namespace/name:tag_

- -d: Run in detached mode (doesn't block your terminal)
- -p: Publish a container's port to the host (forwarding)
- hostport: The port on your local machine
- containerport: The port inside the container
- namespace/name: The name of the image (usually in the format username/repo)
- tag: The version of the image (often latest)

```sh
docker run -d -p 8965:80 docker/getting-started:latest
docker ps
```

### Stop container

- _docker stop_: This stops the container by issuing a SIGTERM signal to the container. You'll typically want to use docker stop.
- _docker kill_: This stops the container by issuing a SIGKILL signal to the container. This is a more forceful way to stop a container, and should be used as a last resort.

```sh
docker ps
docker op 8cd796458931
```

## Storage

### Volumes

```sh
docker volume create ghost-vol
docker volume ls
docker volume inspect ghost-vol
```

### Run Ghost

```sh
docker pull ghost
docker run -d \
  -e NODE_ENV=development \
  -e url=http://localhost:3001 \
  -e database__connection__filename=/var/lib/ghost/content/data/ghost-dev.db \
  -p 3001:2368 \
  -v ghost-vol:/var/lib/ghost/content \
  ghost
```

### Persist

- A container's file system is read-write, but when you delete a container, and start a new one from the same image, that new container starts from scratch again with a copy of the image. All stateful changes are lost.
- A volume's file system is read-write, but it lives outside a single container. If a container uses a volume, then stateful changes can be persisted to the volume even if the container is deleted.

```sh
docker ps
docker stop CONTAINER_ID
docker rm CONTAINER_ID
docker run -d \
  -e NODE_ENV=development \
  -e url=http://localhost:3001 \
  -e database__connection__filename=/var/lib/ghost/content/data/ghost-dev.db \
  -p 3001:2368 \
  -v ghost-vol:/var/lib/ghost/content \
  ghost
```

### Delete volume

```sh
docker ps -a
docker run -d \
  -e NODE_ENV=development \
  -e url=http://localhost:3001 \
  -e database__connection__filename=/var/lib/ghost/content/data/ghost-dev.db \
  -p 3001:2368 \
  -v ghost-vol:/var/lib/ghost/content \
  ghost
docker volume ls
docker stop <id>
docker rm <id>
docker volume rm ghost-vol
```

### Cleanup

```sh
docker ps -a
docker volume ls
```

## Help

### Execute

```sh
docker --help
docker help
```

### Exec

```sh
docker ps
docker run -d -p 8965:80 docker/getting-started
docker ps
docker exec CONTAINER_ID ls
docker exec f5b90270df5f  touch hacker.log
docker exec f5b90270df5f  ls
```

### Exec Netstat

```sh
docker exec f5b90270df5f netstat -ltnp
```

### Live shell

```sh
docker exec -it CONTAINER_ID /bin/sh
exit
```

## Networks

### Offline

The docker run command has a _--network none_ flag that makes it so that the container can't network with the outside world, which is super useful for isolating containers.

### Break network

```sh
docker ps -a
docker run -d --network none docker/getting-started
docker exec CONTAINER_ID ping google.com -W 2
```

### Load balancers

A load balancer behaves as advertised: it balances a load of network traffic across some number of servers.

### Application Servers

```sh
docker pull caddy
docker run -d -p 8881:80 -v $PWD/index1.html:/usr/share/caddy/index.html caddy
docker run -d -p 8882:80 -v $PWD/index2.html:/usr/share/caddy/index.html caddy
```

### Custom Network

```sh
docker network create caddytest
docker network ls
docker run -d -p 8881:80 -v $PWD/index1.html:/usr/share/caddy/index.html caddy

docker network create caddytest
docker network ls

docker run --name -d -p 8965:80 docker/getting-started
docker run -d --name caddy1 --network caddytest -v $PWD/index1.html:/usr/share/caddy/index.html caddy
docker run -d --name caddy2 --network caddytest -v $PWD/index2.html:/usr/share/caddy/index.html caddy
docker run -it --network caddytest docker/getting-started /bin/sh

#docker run --name caddy1 -d -p 8881:80 -v $PWD/index1.html:/usr/share/caddy/index.html caddy
#docker run --name caddy2 -d -p 8882:80 -v $PWD/index2.html:/usr/share/caddy/index.html caddy
```

### Load ballancer config

```sh
localhost:80

reverse_proxy caddy1:80 caddy2:80 {
    lb_policy       round_robin
}
```

```sh
docker run -d --network caddytest -p 8880:80 -v $PWD/Caddyfile:/etc/caddy/Caddyfile caddy
curl http://localhost:8880/
```

## Dockerfiles

### Dockerfile

```Dockerfile
# This is a comment

# Use a lightweight debian os
# as the base image
FROM debian:stable-slim

# execute the 'echo "hello world"'
# command when the container runs
CMD ["echo", "hello world"]
```

```sh
docker build . -t helloworld:latest
docker run helloworld
docker ps -a
```

### Building a server

```sh
go mod init github.com/mariolazzari/bd-docker
go build
```

### Dockerizing server

```Dockerfile
FROM debian:stable-slim

# COPY source destination
COPY bd-docker /bin/goserver

CMD ["/bin/goserver"]
```

```sh
docker build --platform linux/amd64 -t goserver:latest .
docker run --rm -p 8010:8010 goserver:latest
```

### Enviroment vars

```Dockerfile
FROM debian:stable-slim

ENV PORT=8991

# COPY source destination
COPY bd-docker /bin/goserver

CMD ["/bin/goserver"]
```

```sh
GOOS=linux GOARCH=amd64 go build
docker build . -t goserver:latest
docker run -p 8991:8991 goserver
```

### Dockerizing Python

```Dockerfile
# Build from a slim Debian/Linux image
FROM debian:stable-slim

# Update apt
RUN apt update
RUN apt upgrade -y

# Install build tooling
RUN apt install -y build-essential zlib1g-dev libncurses5-dev libgdbm-dev libnss3-dev libssl-dev libreadline-dev libffi-dev libsqlite3-dev wget libbz2-dev

# Download Python interpreter code and unpack it
RUN wget https://www.python.org/ftp/python/3.10.8/Python-3.10.8.tgz
RUN tar -xf Python-3.10.*.tgz

# Build the Python interpreter
RUN cd Python-3.10.8 && ./configure --enable-optimizations && make && make altinstall

# Copy our code into the image
COPY main.py main.py

# Copy our data dependencies
COPY books/ books/

# Run our Python script
CMD ["python3.10", "main.py"]
```

```sh
docker build -t bookbot -f Dockerfile.py .
docker run bookbot
```

## Debug

### Docker logs

```sh
docker logs [OPTIONS] CONTAINER
docker run -d --name logdate alpine sh -c 'while true; do echo "LOGGING: $(date)"; sleep 1; done'
docker ps
docer logs
# realtime logs
docker logs -f logdate
docker logs --tail 5 CONTAINER
```

### Stats

```sh
docker stats [OPTIONS] CONTAINER
docker run -d --name cpu-stress alexeiled/stress-ng --cpu 2 --timeout 10m
docker run -d --name mem-stress alexeiled/stress-ng --vm 1 --vm-bytes 1G --timeout 10m
docker stats
```

### Top

```sh
docker top CONTAINER
docker top CONTAINER [ps OPTIONS]
# Check the processes in the CPU-intensive container
docker top cpu-stress
# Check the processes in the memory-intensive container
docker top mem-stress
```

### Resource Limits

```sh
docker run -d --cpus="0.25" --name cpu-stress alexeiled/stress-ng --cpu 2 --timeout 10m
docker stats
```

## Publish

### Publishing images

Docker Hub is the official cloud service for storing and sharing Docker images.
We call these kinds of services "registries".
Other popular image registries include:

- AWS ECR
- GCP Artifact Registry
- GitHub Container Registry
- Harbor
- Azure ACR

```sh
GOOS=linux GOARCH=amd64 go build
docker build . -t mariolazzari/goserver
docker run -p 8991:8991 mariolazzari/goserver
docker push mariolazzari/goserver
```

### Delete and Pull

```sh
docker image rm mariolazzari/goserver
docker pull mariolazzari/goserver
docker run -p 8991:8991 mariolazzari/goserver
```

### Tags

```sh
docker build . -t mariolazzari/goserver:0.2.0
docker run -p 8991:8991 mariolazzari/goserver:0.2.0
docker push mariolazzari/goserver:0.2.0
docker pull mariolazzari/goserver:0.2.0
docker run -p 8991:8991 mariolazzari/goserver:0.2.0
```

### Latest

```sh
docker build -t bootdotdev/awesomeimage:5.4.6 -t bootdotdev/awesomeimage:latest .
docker push bootdotdev/awesomeimage --all-tags
```

## Docker compose

### Dockerfile vs. compose.yaml

One of the most important things to understand about Docker Compose is that it does not replace the Dockerfile. A Dockerfile defines how to build a single image. With Compose, you'll still write a Dockerfile for any custom image your setup needs.

Instead of replacing Docker primitives, Compose adds a compose.yaml file on top. That file declares how to run and connect all the pieces of a multi-container setup – containers, networks, volumes – so you can treat the whole stack as one system.

### Services

Docker Compose refers to the various things that run in a given stack as services. For our purposes, that basically means each container that we run will be represented by a service. Here's a basic example:

```yaml
services:
  web:
    image: nginx
    ports:
      - "8080:80"
    volumes:
      - ./index.html:/usr/share/nginx/html/index.html
  cache:
    image: redis
```

This declares two services, web and cache. The web service uses an off-the-shelf nginx image for its container, and the cache service uses Redis. We wouldn't need a Dockerfile for either of those.

web also has a port mapping, 8080:80, which means that localhost:8080 on our local machine will forward to port 80 (HTTP) in the nginx container. And there's a volume mapping, which takes index.html in the same directory as the compose.yaml file (./) and makes it the default index.html that nginx responds with. So when you visit http://localhost:8080, you'll see the contents of ./index.html.

#### docker compose up

Once you have everything defined in compose.yaml, you can launch it by running docker compose up. It'll download or build the container images and run them with whatever config values you set, like ports and volumes.

```sh
docker compose version
docker compose up
# Everything downloads and builds, spins up
# Command stays running; you see all events live
```

### Detached Mode

Running docker compose up in the foreground is great when you want to watch container output live, but it ties up your terminal – and hitting Ctrl+C or accidentally closing the terminal session kills the entire stack.

Good thing docker compose up has a detached mode: add --detach or -d. This is just like how we used docker run -d before.

```sh
docker compose up -d
```

### Default Network

A huge benefit of Docker Compose is that it automatically creates a bridge network linking all the services in an application. This is called the default network.

Services can communicate with each other by name, and we don't need to mess with docker network create. So if we want to take our two caddy servers, for example, and put them behind a load balancer (also using Caddy...), it requires very little config:

```yaml
services:
  caddy1:
    image: caddy
    volumes:
      - ./index1.html:/usr/share/caddy/index.html
  caddy2:
    image: caddy
    volumes:
      - ./index2.html:/usr/share/caddy/index.html
  load-balancer:
    image: caddy
    ports:
      - "8880:80"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile
```

We remove the ports from caddy1 and caddy2, making them accessible only within the app's internal network. Then we add a third service to act as the load balancer and expose it on port 8880.

The only other thing we need is a tiny Caddyfile to tell the load balancer what to do. We can save this locally, then bind-mount it into the container at /etc/caddy/Caddyfile:

```sh
:80

reverse_proxy caddy1:80 caddy2:80 {
  lb_policy round_robin
}
```

### Compose Projects

We've been using different words for the stuff that gets defined in a compose.yaml – like "application" and "stack." That's okay, but Docker Compose's official term for this is a project.

Compose groups all the containers, networks, and volumes from a compose.yaml file into a project, which is named after its directory by default. Our current directory is caddy-compose, so that's also our project name.

#### Checking Project Status

docker compose ps lists the running containers for this project, along with their status and published ports:

```sh
docker compose ps
```

Unlike docker ps, which shows every running container on your machine, docker compose ps filters down to just the services defined in the current compose.yaml.

#### Listing All Projects

If you want to see every active Compose project across your machine – from any directory – use docker compose ls:

```sh
docker compose ls
docker network ls
```

### Logs

Running a project in detached mode is convenient because you don't have to hold a terminal session hostage to it. The downside is that you won't necessarily see what's happening inside the containers. But there's an easy solution:

```sh
docker compose logs
```

#### Last N Lines

Even one service can generate tons of log lines, especially if it's been running for a while. Sometimes you might just want to look at what's happened in a container recently – for example, after an HTTP request fails with a 500 code.

You can tell docker compose logs to give you the last N log items by adding the -n flag (long form --tail):

```sh
docker compose logs -n 20
docker compose logs -n 20 load-balancer
```

#### Timestamps

It can also help when troubleshooting a service to have log entries printed with their timestamps. Use the -t flag (long form --timestamps) for that:

```sh
docker compose logs -n 20 -t load-balancer
# Last 20 entries for load-balancer, timestamped
```

#### Following Logs

Another super handy feature is "follow mode," which attaches your terminal to the log stream and keeps it open so you can watch events as they happen. Just add the -f flag (long form --follow):

```sh
docker compose logs -f
docker compose logs -f load-balancer
```

#### Restarting a Service

In this assignment, we're going to make a small change to the Caddyfile. You might think that running docker compose up -d again after that would incorporate any updates. But if compose.yaml doesn't change, Compose won't see any need to restart the containers!

```sh
docker compose restart load-balancer
```

### Stop vs. Down

Compose gives you two ways to shut down a running project: docker compose stop and docker compose down. They sound similar, but they leave different things behind.

#### docker compose stop

docker compose stop stops all running containers in the current project, without removing them and without touching the default network:

```sh
docker compose stop
```

#### docker compose down

docker compose down goes further: it stops and removes the project's containers, and deletes the auto-created default network:

```sh
docker compose down
```

### Building Images

So far we've kept things simple with off-the-shelf images like Caddy and nginx. All we had to do in compose.yaml was list the image name for each service. Frankly, in the real world, plenty of services are that simple – grab the official caddy image, mount a Caddyfile, and you're done. Compose doesn't fight you on that.

Often, however, you'll need to package your own code into an image (or customize a prebuilt one), which means writing a Dockerfile.

Compose handles this with the build key. In the common scenario where you have a single Dockerfile in the same directory as compose.yaml, you just point build at .:

```yaml
services:
  api:
    build: .
    ports:
      - "8080:8080"
  cache:
    image: redis
```

### Multi-Stage Builds

If a Dockerfile is infrastructure as code, why are we still building goserver on our laptops? Three months from now, I'd rather find the build command in the Dockerfile than have to remember it myself.

With a multi-stage build, one Dockerfile does both jobs. Each FROM starts a stage. The first stage uses the official Go image to compile goserver. The second stage produces the image we ship. It starts from Debian and copies only the executable from the first stage, so the final image doesn't contain the Go compiler or the source code.

### FROM scratch

Our goserver image includes a Debian filesystem. How much smaller would the image be if we shipped just the executable? We'd have less data to push and pull, and no Debian packages in the final image to keep up to date.

We can build goserver as a statically linked executable so it can serve requests without loading any shared libraries from the image.

With Docker's FROM scratch, the final stage inherits no files: no shell, no shared libraries, no Debian utilities. Our existing COPY --from=builder adds the only file we need in the image: /bin/goserver.

### Building Images

So far we've kept things simple with off-the-shelf images like Caddy and nginx. All we had to do in compose.yaml was list the image name for each service. Frankly, in the real world, plenty of services are that simple – grab the official caddy image, mount a Caddyfile, and you're done. Compose doesn't fight you on that.

Often, however, you'll need to package your own code into an image (or customize a prebuilt one), which means writing a Dockerfile.

Compose handles this with the build key. In the common scenario where you have a single Dockerfile in the same directory as compose.yaml, you just point build at .:

```yaml
services:
  api:
    build: .
    ports:
      - "8080:8080"
  cache:
    image: redis
```

When you run docker compose up -d, Compose builds the api image from the local Dockerfile, pulls any prebuilt images like redis from a registry, and starts everything together.

### Environment Variables

One advantage of letting Compose build and run your images is that compose.yaml gives you a clean place to declare runtime environment variables:

```yaml
services:
  api:
    build: .
    environment:
      PORT: "8080"
      LOG_LEVEL: debug
    # A gitignored file for API keys etc.
    env_file: .env
```

If you hardcode configuration in a Dockerfile – as we did earlier – you need to rebuild the image every time a value changes. Passing variables on the command line with docker run -e FOO=BAR also works (technically...), but it gets clunky fast.

Declaring env vars in compose.yaml is another "best of both worlds" setup: config is easy to track and decoupled from container images. When you change a variable and rerun docker compose up -d, Compose recreates the container with the new config without rebuilding the image.

### Rebuilding Services

So far, we've used a couple of different commands to make Docker Compose pick up changes:

- If we edited compose.yaml (like adding an environment variable) → docker compose up -d detects the change and recreates the container.
- If we edited a bind-mounted file (like Caddyfile) → docker compose restart restarts the service so it reads the updated file.

But if we make changes to a Dockerfile or any application code or files that get copied into the image, Compose will not detect that automatically. Once the image exists in the local cache, running plain docker compose up -d or docker compose restart just reuses the old image!

To tell Compose explicitly to rebuild the image before recreating the container, add the --build flag:

```sh
docker compose up -d --build
```

### Named Volumes

When we set up Caddy earlier, we used bind mounts – mapping files that live on the host system directly into paths inside a container:

```yaml
services:
  load-balancer:
    image: caddy
    ports:
      - "8880:80"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile
```

That was the right call for Caddyfile because it would be part of the project repo, saved in version control next to compose.yaml. Every time load-balancer starts, it reads the local config file.

Bind mounts aren't always the best fit, though. When a service manages its own runtime data – like DB records or blog posts – it's usually better to let Docker handle the storage with a named volume.

#### Two-Part Syntax

Configuring a named volume in compose.yaml takes two parts: declaring the volume in a top-level volumes section (parallel to services), and mounting it inside the service that uses it.

```yaml
services:
  db:
    image: postgres
    volumes:
      - pg-data:/var/lib/postgresql/data

volumes:
  pg-data:
```

##### Volumes Persist

Running docker compose stop, or even docker compose down, does not remove named volumes. Containers are meant to be ephemeral, created and destroyed as needed. Application data is not that way. Once a named volume exists, recreating containers with down and up automatically reattaches the same data.

### Cleanup

Docker-managed volumes are ordinarily left alone by docker compose down – and for good reason. When you genuinely want a thorough cleanup that removes volumes too, pass the --volumes flag:

```sh
docker compose down --volumes
```

The --volumes flag (short form -v) tells Compose to delete any named volumes declared in the top-level volumes block of the current compose.yaml, along with any anonymous volumes attached to the project's services.
