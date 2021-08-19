## Images
Build image from Dockerfile, skip cache, with name and tag:
```bash
docker build --no-cache -t [NAME]:[TAG] [PATH TO DOCKERFILE]
```

Pull image from Docker Hub:
```bash
docker pull [REMOTE IMAGE NAME]
```

List all local images:
```bash
docker images
```

Inspect:
```bash
docker inspect [IMAGE NAME|ID]
```

History:
```bash
docker history [IMAGE NAME|ID]
```

Delete:
```bash
docker rmi [IMAGE NAME|ID]
```

## Containers
Create container from image and start it backgrounded with mapped port (necessary for OSX) and mounted directory:
```bash
docker run -d -p [HOST PORT]:[CONTAINER PORT] --mount type=bind,source=[HOST DIR PATH],target=[CONTAINER DIR PATH] [IMAGE NAME|ID]
```

List containers:
```bash
docker ps # running containers
docker ps -a # all containers including stopped
docker ps --format "{{.Names}}" # running containers by name
docker ps -q # running containers by id
```

Bash shell for a running container:
```bash
docker exec -it [CONTAINER NAME|ID] bash
```

Start/stop/tail container:
```bash
docker start [CONTAINER NAME|ID]
docker stop [CONTAINER NAME|ID]
docker logs -f --tail 100 [CONTAINER NAME|ID] # stream logs of container starting 100 from the end
```

Delete:
```bash
docker rm [CONTAINER NAME|ID]
```

Run an image in the background:
```bash
docker run -[i|t] -d centos # run without foreground shell
docker run -it -d centos # run with foreground shell
docker run --entrypoint "/bin/sh" -it alpine/git # Alpine requires this for some reason...
```